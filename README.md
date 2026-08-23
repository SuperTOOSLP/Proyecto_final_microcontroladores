# Control PID de motores con Arduino Uno

Firmware en C para un **Arduino Uno (ATmega328P)** que mide un sensor analogico, convierte la lectura en un angulo estimado y regula dos motores mediante un controlador PID. La comunicacion con el equipo de control se realiza por UART.

## Funcionamiento

Al iniciar, el firmware configura:

- **Timer 0** para mantener un contador de milisegundos aproximado.
- **Timer 1** en Fast PWM de 8 bits para los dos motores.
- **UART0** a 9600 baudios, formato 8N1.
- **ADC** con referencia AVCC y prescaler 128.

El sistema comienza apagado. En el bucle principal:

1. Recibe comandos por UART.
2. Cada aproximadamente 50 ms, si el sistema esta activo, lee el ADC.
3. Convierte la lectura en un angulo estimado.
4. Calcula la salida PID.
5. Aplica una correccion diferencial a los dos motores.
6. Transmite el angulo calculado por UART.

La salida PID se aplica de esta forma:

```text
PWM_izquier = limitar(PWM_base + salida_PID, 0, 255)
PWM_derecho = limitar(PWM_base - salida_PID, 0, 255)
```

## Conexion de pines

| Funcion | Pin del ATmega328P | Pin Arduino Uno | Configuracion |
| --- | --- | --- | --- |
| Sensor analogico | PC0 / ADC0 | A0 | Entrada ADC |
| Motor izquierdo | PB1 / OC1A | D9 | Salida PWM |
| Motor derecho | PB2 / OC1B | D10 | Salida PWM |
| LED auxiliar | PB5 | D13 | Salida digital, actualmente sin uso |
| UART RX | PD0 / RXD | D0 | Recepcion serie |
| UART TX | PD1 / TXD | D1 | Transmision serie |

> El codigo selecciona `ADC0` mediante `ADMUX`. El comentario existente en `adc.c` menciona ADC1, pero no coincide con el registro configurado.

Los pines D9 y D10 entregan PWM, pero el firmware no controla el sentido de giro. Para usar motores reales se necesita una etapa de potencia o un driver adecuado entre el Arduino y los motores.

## Comunicacion serie

Configuracion:

- Velocidad: **9600 baudios**
- Datos: **8 bits**
- Parada: **1 bit**
- Paridad: **ninguna**

Comandos aceptados:

| Caracter | Accion |
| --- | --- |
| `1` | Activa el control PID |
| `0` | Desactiva el sistema y fija ambos PWM a cero |

Mientras el sistema esta activo, se envia una linea con el angulo estimado aproximadamente cada 50 ms. Al arrancar tambien se envia:

```text
Iniciar
```

## Control PID

Los valores iniciales definidos en `src/main.c` son:

| Parametro | Valor |
| --- | ---: |
| `kp` | 1.0 |
| `ki` | 0.8 |
| `kd` | 0.3 |
| Setpoint | 0 |
| PWM base | 80 |
| Limite integral | -120 a 120 |
| Limite de salida PWM | 0 a 255 |

La conversion actual del ADC a angulo es:

```text
angulo = 0.225 * lectura_ADC + 119.25
```

La lectura ADC utilizada es de 10 bits. La funcion de limitacion de la integral evita que esta crezca indefinidamente y la limitacion de salida mantiene los valores dentro del rango valido del PWM.

## Estructura del proyecto

```text
include/
  acotar.h   Limites de integral y salida
  adc.h      Configuracion y lectura del ADC
  angulo.h   Conversion ADC a angulo
  millis.h   Temporizacion basada en Timer 0
  pwm.h      Control PWM de los motores
  uart.h     Comunicacion serie
src/
  acotar.c
  adc.c
  angulo.c
  main.c     Inicializacion y bucle principal
  millis.c
  pwm.c
  uart.c
test/
  README     Carpeta preparada para pruebas de PlatformIO
platformio.ini
```

## Requisitos

- Visual Studio Code
- Extension PlatformIO IDE
- Arduino Uno conectado por USB
- Driver USB del adaptador o placa, si el sistema operativo lo necesita

La plataforma configurada es `atmelavr`, la placa es `uno` y el proyecto no utiliza el framework Arduino. PlatformIO declara FreeRTOS como dependencia, aunque actualmente no hay tareas ni APIs de FreeRTOS utilizadas por el firmware.

## Compilar y cargar

Desde la raiz del proyecto:

```bash
pio run
pio run --target upload
```

Para abrir un monitor serie:

```bash
pio device monitor --baud 9600
```

El puerto de carga puede especificarse cuando sea necesario:

```bash
pio run --target upload --upload-port COM3
pio device monitor --port COM3 --baud 9600
```

Sustituye `COM3` por el puerto asignado a la placa.

## Prueba rapida

1. Conecta el Arduino Uno y el driver de motores.
2. Abre el monitor serie a 9600 baudios.
3. Envia `1` para activar el control.
4. Comprueba que aparecen valores de angulo en lineas separadas.
5. Envia `0` para detener inmediatamente ambos motores.

La carpeta `test/` esta preparada para las pruebas unitarias de PlatformIO, pero actualmente solo contiene la documentacion generada por la plantilla y no incluye casos de prueba ejecutables.

## Modulos principales

- `main.c`: coordina el sistema, procesa comandos y ejecuta el PID.
- `adc.c`: configura ADC0 y relanza conversiones mediante la ISR del ADC.
- `angulo.c`: aplica la calibracion lineal del sensor.
- `pwm.c`: configura Timer 1 y escribe los registros `OCR1A` y `OCR1B`.
- `millis.c`: mantiene el contador temporal usando el desbordamiento de Timer 0.
- `uart.c`: implementa la UART y la impresion de cadenas.
- `acotar.c`: limita la integral y las salidas a rangos validos.

## Consideraciones actuales

- No hay reinicio del estado integral ni de `error_anterior` al cambiar entre apagado y activo.
- La lectura ADC se comparte entre el bucle principal y la ISR; cualquier ampliacion deberia revisar la sincronizacion.
- El valor de `set_point` esta fijado en cero y los parametros PID estan definidos directamente en `main.c`.
- No hay deteccion de desconexion del sensor, fallo del driver ni parada por sobrecorriente.
