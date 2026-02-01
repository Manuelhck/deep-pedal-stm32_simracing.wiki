# 🔧 Instalación - Montaje Hardware

## 📦 Componentes necesarios
| Componente | Cantidad | Notas |
|------------|----------|-------|
| STM32F103C6 (Blue Pill) | 1 | Clon chino funciona perfecto |
| Potenciómetros lineales 10kΩ | 3 | Carrera larga (60-100mm) |
| Cable USB Mini/Micro | 1 | Para datos y alimentación |
| Cables dupont | 10+ | Macho-hembra recomendado |
| Base mecánica | 1 | Madera, metal o impresión 3D |

## 🔌 Diagrama de conexiones

GAS:     CENTRO → Cable AMARILLO → PA1
         VCC    → Cable ROJO     → 3.3V
         GND    → Cable NEGRO    → GND

FRENO:   CENTRO → Cable VERDE    → PA4  
         VCC    → Cable ROJO     → 3.3V
         GND    → Cable NEGRO    → GND

EMBRAGUE:CENTRO → Cable AZUL     → PA5
         VCC    → Cable ROJO     → 3.3V
         GND    → Cable NEGRO    → GND


## 🛠️ Pasos de montaje
1. **Soldar cables** a los potenciómetros
2. **Conectar** a los pines PA1, PA4, PA5 del STM32
3. **Alimentar** con 3.3V y GND comunes
4. **Fijar mecánicamente** los pedales
5. **Conectar USB** al PC
