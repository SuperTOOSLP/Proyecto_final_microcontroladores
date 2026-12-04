# ⚖️ Balancín Aerodinámico de Doble Rotor: Control PID Multitarea en FreeRTOS (ATmega328P)

[![Licencia: MIT](https://img.shields.io/badge/Licencia-MIT-blue.svg)](LICENSE)
[![Plataforma: Atmel AVR](<https://img.shields.io/badge/Plataforma-ATmega328P%20%2F%20Arduino%20Uno-00979D.svg>)](https://www.microchip.com/)
[![RTOS: FreeRTOS](https://img.shields.io/badge/RTOS-Arduino__FreeRTOS-red.svg)](https://www.freertos.org/)
[![Toolchain: PlatformIO](https://img.shields.io/badge/Build-PlatformIO-orange.svg)](https://platformio.org/)

Firmware en **C Puro con FreeRTOS** para el control en lazo cerrado de un balancín aerodinámico accionados por dos motores DC con hélices (*Twin-Rotor System*). Implementa arquitectura multitarea síncrona con protección por Mutex y comunicación entre tareas mediante Colas (Queues).

---

## 👥 Autores / Integrantes

* **Juan Manuel Gonzalez Banguero**
* **Luis José Pinto Gonzalez**
* **Andres David Nazarith Gomez**
* **Johan Alexander Cuellar**

---

## 📄 Informe Técnico y Modelo Matemático Completo

El informe experimental y la deducción matemática detallada del sistema se encuentran disponibles en la carpeta `docs/`:

👉 **[PDF: Informe Modelo Matemático Balancín](docs/Informe_Modelo_Matematico_Balancin.pdf)**

---

## 📌 Resumen del Sistema

El sistema consta de una estructura rígida en pivote central con 1 Grado de Libertad (1-DOF) en su ángulo de inclinación $\beta(t)$. La estabilización se logra mediante la aceleración diferencial de dos motores de corriente continua. El microcontrolador ejecuta tres tareas concurrentes gestionadas por el planificador de **FreeRTOS**:

1. **`task_adc_reader` (Prioridad 2):** Muestrea periódicamente el sensor analógico del pivote (ADC0) cada $10\,\text{ms}$ y envía las lecturas a una cola segura (`cola_adc`).
2. **`task_control_pid` (Prioridad 3):** Desencadena la ley de control PID discreto cada $25-50\,\text{ms}$, calcula la acción integral trapezoidal acotada y genera las señales PWM mediante el Timer 1.
3. **`task_uart_command` (Prioridad 1):** Procesa comandos de habilitación y apagado recibidos por la interfaz UART a $9600\,\text{baudios}$ con protección mediante Mutex (`uart_mutex`).

---

## 📐 Modelado Dinámico (Euler-Lagrange)

La dinámica no lineal del balanceo derivada del Lagrangiano $L = T - U$ es:

$$
J_{\text{total}}\ddot{\beta}(t) + b_{\text{total}}\dot{\beta}(t) + M_b gl\sin\beta(t) = T_{\text{in}}(t)
$$

### Parámetros Físicos del Prototipo

|       Símbolo       | Descripción                               | Valor Medido |                   Unidad                   |
| :------------------: | :----------------------------------------- | :----------: | :----------------------------------------: |
| $J_{\text{total}}$ | Inercia equivalente total del sistema      | $0.003101$ |        $\text{kg}\cdot\text{m}^2$        |
| $b_{\text{total}}$ | Coeficiente de fricción viscosa en pivote |  $0.1734$  | $\text{N}\cdot\text{m}\cdot\text{s/rad}$ |
|       $M_b$       | Masa de la barra estructural               |  $0.020$  |               $\text{kg}$               |
|        $l$        | Distancia radial del pivote al motor       |  $0.2188$  |                $\text{m}$                |

### Función de Transferencia de la Planta

Linealizando alrededor de $\beta \approx 0 \implies \sin\beta \approx \beta$:

$$
G(s) = \frac{\beta(s)}{T_{\text{in}}(s)} = \frac{1}{J_{\text{total}}s^2 + b_{\text{total}}s + M_b gl} = \frac{1}{0.003101 s^2 + 0.1734 s + 0.0429}
$$

---

## 🏗️ Arquitectura Multitarea (FreeRTOS Kernel)

```mermaid
graph TB
    subgraph HARDWARE ["🔌 HARDWARE Y PERIFÉRICOS DE ENTRADA / SALIDA"]
        direction LR
        ADC["📡 Sensor Inclinación (ADC0 / Pin A0)"]
        MOT_L["🚁 Motor Izquierdo (PWM D9 / OC1A)"]
        MOT_R["🚁 Motor Derecho (PWM D10 / OC1B)"]
        UART["💻 Telemetría Serie UART (D0 RX / D1 TX @ 9600 bps)"]
    end

    subgraph KERNEL ["⚡ KERNEL FREERTOS (ATmega328P - 16 MHz)"]
        direction TB

        subgraph TAREAS ["📌 Tareas Concurrentes (FreeRTOS Tasks)"]
            direction LR
            T_ADC["📡 task_adc_reader<br/>(Prioridad 2 - 10ms)"]
            T_PID["🎛️ task_control_pid<br/>(Prioridad 3 - 25ms)"]
            T_UART["🎮 task_uart_command<br/>(Prioridad 1 - 50ms)"]
        end

        subgraph RECURSOS ["🔄 Comunicación Síncrona Inter-Tareas (IPC)"]
            direction LR
            QUEUE["📦 Cola: cola_adc<br/>(Buffer 1 muestra)"]
            MUTEX["🔒 Semáforo: uart_mutex<br/>(Exclusión mutua TX)"]
            FLAG["🚩 Bandera: system_active<br/>(1: ON / 0: OFF)"]
        end
    end

    ADC -->|"Lectura Tasa 10ms"| T_ADC
    T_ADC -->|"xQueueSend()"| QUEUE
    QUEUE -->|"xQueueReceive()"| T_PID

    UART -->|"Comandos '1' / '0'"| T_UART
    T_UART -->|"Conmutación Estado"| FLAG
    FLAG -.->|"Habilita / Desactiva PWM"| T_PID

    T_PID -->|"Escritura Duty Cycle OC1A"| MOT_L
    T_PID -->|"Escritura Duty Cycle OC1B"| MOT_R

    T_PID -->|"xSemaphoreTake()"| MUTEX
    MUTEX -->|"Envío Trama 'Ang:X'"| UART
```

---

## 🔌 Conexión de Pines (ATmega328P / Arduino Uno)

| Función                         | Pin ATmega328P | Pin Arduino Uno | Configuración Periférico                |
| :------------------------------- | :------------: | :-------------: | :---------------------------------------- |
| **Sensor de Inclinación** |    `PC0`    |     `A0`     | Entrada ADC (Prescaler 128, AVCC)         |
| **Motor Izquierdo**        |    `PB1`    |     `D9`     | Salida PWM (`OC1A` - Timer 1 Fast PWM)  |
| **Motor Derecho**          |    `PB2`    |     `D10`     | Salida PWM (`OC1B` - Timer 1 Fast PWM)  |
| **UART RX**                |    `PD0`    |     `D0`     | Recepción Serie ($9600\,\text{bps}$)   |
| **UART TX**                |    `PD1`    |     `D1`     | Transmisión Serie ($9600\,\text{bps}$) |

---

## 🎛️ Algoritmo de Control PID y Distribución

La salida PID se calcula en tiempo discreto ($dt = 50\,\text{ms}$) dentro de `task_control_pid`:

$$
u(t) = K_p e(t) + K_i \int_0^t e(\tau)d\tau + K_d \frac{de(t)}{dt}
$$

Las señales de control aplicadas a los motores mediante el **Allocation Control** son:

$$
\text{PWM}_{\text{izquierdo}} = \text{acotar}(\text{PWM}_{\text{base}} + u(t), 0, 255)
$$

$$
\text{PWM}_{\text{derecho}} = \text{acotar}(\text{PWM}_{\text{base}} - u(t), 0, 255)
$$

### Parámetros PID Configurables (`src/main.c`)

* $K_p = 0.4$, $K_i = 0.2$, $K_d = 0.1$
* $\text{PWM}_{\text{base}} = 80$
* Límite de Integrador: $[-120, 120]$

---

## 💻 Estructura del Repositorio

```
Proyecto_final_microcontroladores/
├── README.md                           # Documentación principal del proyecto
├── platformio.ini                      # Configuración de compilación para Atmel AVR y FreeRTOS
├── Wokwi.toml                          # Configuración de simulación en Wokwi
├── diagram.json                        # Esquemático de simulación interactiva
├── docs/
│   └── Informe_Modelo_Matematico_Balancin.pdf # Documento PDF del modelo matemático y pruebas
├── include/
│   ├── FreeRTOSConfig.h                # Configuración de ticks y heaps del Kernel FreeRTOS
│   ├── acotar.h                        # Funciones de saturación y anti-windup
│   ├── adc.h                           # Controlador del convertidor analógico-digital
│   ├── angulo.h                        # Calibración lineal de lectura ADC a grados
│   ├── pwm.h                           # Controlador Timer 1 para salidas PWM
│   └── uart.h                          # Controlador de comunicación serie UART
└── src/
    ├── main.c                          # Declaración de tareas FreeRTOS, colas y PID principal
    ├── acotar.c                        # Implementación de saturación
    ├── adc.c                           # Driver analógico
    ├── angulo.c                        # Conversión lineal
    ├── pwm.c                           # Driver de Timer 1
    └── uart.c                          # Driver UART con semáforo Mutex
```

---

## 🛰️ Comandos de Comunicación Serie (UART 9600 bps)

|     Comando     | Acción del Firmware                                                 |
| :-------------: | :------------------------------------------------------------------- |
| **`1`** | Activa el sistema multitarea de control PID (`system_active = 1`). |
| **`0`** | Desactiva el sistema y fuerza la salida PWM de ambos motores a`0`. |

---

## 🛠️ Compilación y Carga (PlatformIO)

### 1. Compilar el Proyecto

```bash
pio run
```

### 2. Cargar al Arduino Uno

```bash
pio run --target upload
```

### 3. Monitor Serial

```bash
pio device monitor --baud 9600
```

---

## 📄 Licencia

Este proyecto se distribuye bajo la Licencia MIT.
