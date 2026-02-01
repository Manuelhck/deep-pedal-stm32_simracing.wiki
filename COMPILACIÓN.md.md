# 💻 Compilación del Firmware

## Requisitos previos
- STM32CubeIDE 1.10+ ([descargar](https://www.st.com/en/development-tools/stm32cubeide.html))
- Conocimientos básicos de programación embedded

## Pasos para compilar
1. **Clonar repositorio**
   ```bash
   git clone https://github.com/Manuelhck/deep-pedal-stm32_simracing.git
   cd deep-pedal-stm32_simracing
    Abrir en STM32CubeIDE

        File → Import → Existing Projects into Workspace

        Seleccionar carpeta firmware/

        Click "Finish"

    Compilar

        Project → Build All (Ctrl+B)

        Verificar: Build Finished sin errores

    Flashear

        Conectar ST-Link a tu STM32

        Run → Debug (F11)

        O usar: make flash si configuras Makefile

⚙️ Configuraciones importantes

    MCU: STM32F103C6Tx

    Clock: 72MHz (USB requiere 48MHz preciso)

    USB: Device (HID)

    ADC: Single channel mode (evita acoplamiento)