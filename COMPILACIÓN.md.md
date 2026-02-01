# 💻 Compilación del Firmware

## Requisitos previos
- STM32CubeIDE 1.10+ ([descargar](https://www.st.com/en/development-tools/stm32cubeide.html))
- Conocimientos básicos de programación embedded

## Pasos para compilar
1. **Clonar repositorio**
   ```bash
   git clone https://github.com/Manuelhck/deep-pedal-stm32_simracing.git
   cd deep-pedal-stm32_simracing
<ol start="2"><li><p class="ds-markdown-paragraph"><strong><span>Abrir en STM32CubeIDE</span></strong></p><ul><li><p class="ds-markdown-paragraph"><span>File → Import → Existing Projects into Workspace</span></p></li><li><p class="ds-markdown-paragraph"><span>Seleccionar carpeta </span><code>firmware/</code></p></li><li><p class="ds-markdown-paragraph"><span>Click "Finish"</span></p></li></ul></li><li><p class="ds-markdown-paragraph"><strong><span>Compilar</span></strong></p><ul><li><p class="ds-markdown-paragraph"><span>Project → Build All (Ctrl+B)</span></p></li><li><p class="ds-markdown-paragraph"><span>Verificar: </span><code>Build Finished</code><span> sin errores</span></p></li></ul></li><li><p class="ds-markdown-paragraph"><strong><span>Flashear</span></strong></p><ul><li><p class="ds-markdown-paragraph"><span>Conectar ST-Link a tu STM32</span></p></li><li><p class="ds-markdown-paragraph"><span>Run → Debug (F11)</span></p></li><li><p class="ds-markdown-paragraph"><span>O usar: </span><code>make flash</code><span> si configuras Makefile</span></p></li></ul></li></ol><h2><span>⚙️ Configuraciones importantes</span></h2><ul><li><p class="ds-markdown-paragraph"><strong><span>MCU:</span></strong><span> STM32F103C6Tx</span></p></li><li><p class="ds-markdown-paragraph"><strong><span>Clock:</span></strong><span> 72MHz (USB requiere 48MHz preciso)</span></p></li><li><p class="ds-markdown-paragraph"><strong><span>USB:</span></strong><span> Device (HID)</span></p></li><li><p class="ds-markdown-paragraph"><strong><span>ADC:</span></strong><span> Single channel mode (evita acoplamiento)</span></p></li></ul><div class="md-code-block md-code-block-dark"><div class="md-code-block-banner-wrap"><div class="md-code-block-banner md-code-block-banner-lite"><div class="_121d384"><div class="d2a24f03"><span class="d813de27">text</span></div></div></div></div></div><pre>
#### **🎮 USO.md**
```markdown
# 🎮 Uso y Calibración

## 🔄 Proceso de calibración
1. **Conectar** la pedalera por USB
2. **LED parpadea rápido** (100ms) = Modo calibración
3. **Mover TODOS los pedales** completamente 3-4 veces
4. **Esperar 10 segundos** (calibración automática)
5. **LED parpadea lento** (1000ms) = Listo para usar

## 🎯 Configurar en simuladores
### Assetto Corsa Competizione
1. Options → Controls
2. En cada pedal: "Assign" → Mover el pedal físico
3. Verificar que 0% = suelto, 100% = pisado

### iRacing / F1 23
1. Settings → Controls → Calibrate
2. Seguir instrucciones en pantalla
3. Ajustar deadzone si es necesario (2% ya incluido)

## ⚡ Consejos de uso
- **Primer uso:** Calibrar completamente
- **Re-calibrar:** Reiniciar pedalera
- **Problemas:** Ver [Troubleshooting](🐛-Troubleshooting)</pre><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _33882ae"></svg><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _28d7e84"></svg><h3><strong><span>4. CÓMO CREAR LAS PÁGINAS</span></strong></h3><div class="md-code-block md-code-block-dark"><div class="md-code-block-banner-wrap"><div class="md-code-block-banner md-code-block-banner-lite"><div class="_121d384"><div class="d2a24f03"><span class="d813de27">bash</span></div></div></div></div></div><pre><span class="token comment"># Opción A: Desde GitHub web</span>
<span class="token comment"># 1. Ve a: https://github.com/Manuelhck/deep-pedal-stm32_simracing/wiki</span>
<span class="token comment"># 2. Click "New Page"</span>
<span class="token comment"># 3. Escribe contenido en Markdown</span>
<span class="token comment"># 4. Save</span>

<span class="token comment"># Opción B: Clonar wiki localmente</span>
<span class="token function">git</span> clone https://github.com/Manuelhck/deep-pedal-stm32_simracing.wiki.git
<span class="token builtin class-name">cd</span> deep-pedal-stm32_simracing.wiki
<span class="token comment"># Editar archivos .md</span>
<span class="token function">git</span> <span class="token function">add</span> <span class="token builtin class-name">.</span>
<span class="token function">git</span> commit <span class="token parameter variable">-m</span> <span class="token string">"Añadir páginas wiki"</span>
<span class="token function">git</span> push</pre><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _33882ae"></svg><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _28d7e84"></svg><h3><strong><span>5. EXTRAS PROFESIONALES</span></strong></h3><p class="ds-markdown-paragraph"><strong><span>Añade diagramas:</span></strong></p><div class="md-code-block md-code-block-dark"><div class="md-code-block-banner-wrap"><div class="md-code-block-banner md-code-block-banner-lite"><div class="_121d384"><div class="d2a24f03"><span class="d813de27">markdown</span></div></div></div></div></div><pre><span class="token url"><span class="token operator">!</span>[<span class="token content">Diagrama de conexiones</span>](<span class="token url">https://raw.githubusercontent.com/Manuelhck/deep-pedal-stm32_simracing/main/hardware/diagrama.png</span>)</span></pre><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _33882ae"></svg><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _28d7e84"></svg><p class="ds-markdown-paragraph"><strong><span>Tabla de pines detallada:</span></strong></p><div class="md-code-block md-code-block-dark"><div class="md-code-block-banner-wrap"><div class="md-code-block-banner md-code-block-banner-lite"><div class="_121d384"><div class="d2a24f03"><span class="d813de27">markdown</span></div></div></div></div></div><pre><span class="token table"><span class="token table-header-row"><span class="token punctuation">|</span><span class="token table-header important"> Pin STM32 </span><span class="token punctuation">|</span><span class="token table-header important"> Función </span><span class="token punctuation">|</span><span class="token table-header important"> Conexión </span><span class="token punctuation">|</span>
</span><span class="token table-line"><span class="token punctuation">|</span><span class="token punctuation">-----------</span><span class="token punctuation">|</span><span class="token punctuation">---------</span><span class="token punctuation">|</span><span class="token punctuation">----------</span><span class="token punctuation">|</span>
</span><span class="token table-data-rows"><span class="token punctuation">|</span><span class="token table-data"> PA1 </span><span class="token punctuation">|</span><span class="token table-data"> ADC1 Channel 1 </span><span class="token punctuation">|</span><span class="token table-data"> Potenciómetro GAS </span><span class="token punctuation">|</span>
<span class="token punctuation">|</span><span class="token table-data"> PA4 </span><span class="token punctuation">|</span><span class="token table-data"> ADC1 Channel 4 </span><span class="token punctuation">|</span><span class="token table-data"> Potenciómetro FRENO </span><span class="token punctuation">|</span>
<span class="token punctuation">|</span><span class="token table-data"> PA5 </span><span class="token punctuation">|</span><span class="token table-data"> ADC1 Channel 5 </span><span class="token punctuation">|</span><span class="token table-data"> Potenciómetro EMBRAGUE </span><span class="token punctuation">|</span>
<span class="token punctuation">|</span><span class="token table-data"> PC13 </span><span class="token punctuation">|</span><span class="token table-data"> LED indicador </span><span class="token punctuation">|</span><span class="token table-data"> LED azul (activo bajo) </span><span class="token punctuation">|</span>
<span class="token punctuation">|</span><span class="token table-data"> USB DM </span><span class="token punctuation">|</span><span class="token table-data"> USB Data- </span><span class="token punctuation">|</span><span class="token table-data"> USB connector </span><span class="token punctuation">|</span>
<span class="token punctuation">|</span><span class="token table-data"> USB DP </span><span class="token punctuation">|</span><span class="token table-data"> USB Data+ </span><span class="token punctuation">|</span><span class="token table-data"> USB connector </span><span class="token punctuation">|</span></span></span></pre><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _33882ae"></svg><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _28d7e84"></svg><h3><strong><span>6. LA PÁGINA MÁS IMPORTANTE: TROUBLESHOOTING</span></strong></h3><div class="md-code-block md-code-block-dark"><div class="md-code-block-banner-wrap"><div class="md-code-block-banner md-code-block-banner-lite"><div class="_121d384"><div class="d2a24f03"><span class="d813de27">markdown</span></div></div></div></div></div><pre><span class="token title important"><span class="token punctuation">#</span> 🐛 Troubleshooting - Solución de problemas</span>

<span class="token title important"><span class="token punctuation">##</span> ❌ No se detecta en Windows</span>
<span class="token list punctuation">1.</span> Ejecutar <span class="token code-snippet code keyword">`joy.cpl`</span> en Windows
<span class="token list punctuation">2.</span> Si no aparece, probar otro cable USB
<span class="token list punctuation">3.</span> Instalar <span class="token url">[<span class="token content">STM32 Virtual COM drivers</span>](<span class="token url">https://www.st.com/en/development-tools/stsw-stm32102.html</span>)</span>

<span class="token title important"><span class="token punctuation">##</span> 🔄 Pedales invertidos</span>
Esto es NORMAL por configuración hardware. Solución en código:
```c
// En main.c, línea ~60
pedals[i].inv = 1;  // 1 = invertido (correcto)</pre><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _33882ae"></svg><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _28d7e84"></svg><h2><span>⚡ Interferencia entre pedales</span></h2><p class="ds-markdown-paragraph"><strong><span>PROBLEMA RESUELTO en v1.0:</span></strong></p><ul><li><p class="ds-markdown-paragraph"><span>Causa: Alta impedancia + ADC scan mode</span></p></li><li><p class="ds-markdown-paragraph"><span>Solución: Modo single channel con delays</span></p></li><li><p class="ds-markdown-paragraph"><span>Ver código: </span><code>leer_adc_canal()</code><span> en main.c</span></p></li></ul><h2><span>💾 Calibración incorrecta</span></h2><ol start="1"><li><p class="ds-markdown-paragraph"><span>Durante los 10 segundos de calibración, mover </span><strong><span>completamente</span></strong><span> cada pedal</span></p></li><li><p class="ds-markdown-paragraph"><span>Verificar que min &lt; 100 y max &gt; 4000 (valores ADC)</span></p></li><li><p class="ds-markdown-paragraph"><span>Si persiste, revisar conexiones de 3.3V y GND</span></p></li></ol><div class="md-code-block md-code-block-dark"><div class="md-code-block-banner-wrap"><div class="md-code-block-banner md-code-block-banner-lite"><div class="_121d384"><div class="d2a24f03"><span class="d813de27">text</span></div></div></div></div></div><pre>
## 🚀 **PLAN DE ACCIÓN:**

1. **Activa Wiki** en Settings del repo
2. **Crea Home.md** con presentación
3. **Añade Instalación.md** con diagramas
4. **Completa las otras páginas** poco a poco

## 🎨 **DISEÑO SUGERIDO:**

Usa **emojis** para hacerlo visual:
- 🔧 **Instalación**
- 💻 **Compilación**  
- 🎮 **Uso**
- 🐛 **Troubleshooting**
- 🔍 **Teardown Técnico**
- 🤝 **Contribuir**

## 🤖 **YO TE PUEDO AYUDAR A:**

1. Escribir el contenido de cada página
2. Crear diagramas ASCII o sugerir imágenes
3. Formatear en Markdown perfecto
4. Organizar la estructura

---

**¿Quieres que empecemos con la página de INSTALACIÓN primero?** Es la más útil para alguien que quiera replicar tu proyecto.

**O prefieres crear el HOME primero para tener una portada bonita?**

¡Vamos a hacer de Deep Pedal el proyecto **mejor documentado** de simracing DIY! 📚🚀</pre><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _33882ae"></svg><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _28d7e84"></svg><div class="ds-theme" style="--ds-rgb-hover: 68 68 77; --ds-rgb-input: 85 85 98; --ds-rgb-input-focus: 58 58 70; --ds-rgb-label-1: 248 250 255; --ds-rgb-label-2: #BBB; --ds-rgb-primary: 78 107 245; --ds-bordered-secondary-button-color: var(--dsr-text-1); --ds-input-prefix-color: var(--dsr-text-1); --ds-modal-content-color: #3A3A46; --ds-text-primary-button-color: #6780FE; --ds-tabs-active-color: #6780FE;"></div><div class="ds-flex _0a3d93b" style="align-items: center; gap: 10px;"><div class="ds-flex _965abe9" style="align-items: center; gap: 10px;"><div class="db183363 ds-icon-button ds-icon-button--m ds-icon-button--sizing-container" tabindex="0" role="button" aria-disabled="false"><div class="ds-icon-button__hover-bg"></div><div class="ds-icon"><svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"></svg></div></div></div></div><div class="db183363 ds-icon-button ds-icon-button--m ds-icon-button--sizing-container" tabindex="0" role="button" aria-disabled="false"><div class="ds-focus-ring"></div></div><div class="db183363 ds-icon-button ds-icon-button--m ds-icon-button--sizing-container" role="button" aria-disabled="false" tabindex="0"><div class="ds-icon-button__hover-bg"></div><div class="ds-icon"><svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"></svg></div></div><div class="db183363 ds-icon-button ds-icon-button--m ds-icon-button--sizing-container" role="button" aria-disabled="false" tabindex="0"><div class="ds-focus-ring"></div></div><div class="db183363 ds-icon-button ds-icon-button--m ds-icon-button--sizing-container" tabindex="0" role="button" aria-disabled="false"><div class="ds-icon-button__hover-bg"></div><div class="ds-icon"><svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"></svg></div></div><div class="db183363 ds-icon-button ds-icon-button--m ds-icon-button--sizing-container" tabindex="0" role="button" aria-disabled="false"><div class="ds-focus-ring"></div></div><div class="db183363 ds-icon-button ds-icon-button--m ds-icon-button--sizing-container" tabindex="0" role="button" aria-disabled="false"><div class="ds-icon-button__hover-bg"></div><div class="ds-icon"><svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"></svg></div></div><div class="db183363 ds-icon-button ds-icon-button--m ds-icon-button--sizing-container" tabindex="0" role="button" aria-disabled="false"><div class="ds-focus-ring"></div></div><div class="db183363 ds-icon-button ds-icon-button--m ds-icon-button--sizing-container" tabindex="0" role="button" aria-disabled="false"><div class="ds-icon-button__hover-bg"></div><div class="ds-icon"><svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"></svg></div></div><div style="--assistant-last-margin-bottom: 32px;" class="_4f9bf79 _43c05b5"><div class="ds-flex _0a3d93b" style="align-items: center; gap: 10px;"><div class="ds-flex _965abe9" style="align-items: center; gap: 10px;"><div class="db183363 ds-icon-button ds-icon-button--m ds-icon-button--sizing-container" tabindex="0" role="button" aria-disabled="false"><div class="ds-focus-ring"></div></div></div><div style="flex: 1 1 0%;"></div></div></div><div class="_9663006"><div style="--panel-width: 0px;" class="d29f3d7d ds-message _63c77b1"><div class="fbb737a4">hazme un diagrama de conexiones mas claro</div></div><div class="_11d6b3a"><div class="_425ea0b"><div class="ds-flex _78e0558 _0bbda35" style="align-items: flex-end; gap: 0px;"><div class="db183363 ds-icon-button ds-icon-button--m ds-icon-button--sizing-container" tabindex="0" role="button" aria-disabled="false"><div class="ds-icon-button__hover-bg"></div><div class="ds-icon"><svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"></svg></div></div></div></div></div></div><div class="db183363 ds-icon-button ds-icon-button--m ds-icon-button--sizing-container" tabindex="0" role="button" aria-disabled="false"><div class="ds-focus-ring"></div></div><div class="d4910adc ds-icon-button ds-icon-button--m ds-icon-button--sizing-container" style="margin-left: 10px;" tabindex="0" role="button" aria-disabled="false"><div class="ds-icon-button__hover-bg"></div><div class="ds-icon"><svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"></svg></div></div><div class="_9663006"><div class="_11d6b3a"><div class="_425ea0b"><div class="ds-flex _78e0558 _0bbda35" style="align-items: flex-end; gap: 0px;"><div class="d4910adc ds-icon-button ds-icon-button--m ds-icon-button--sizing-container" style="margin-left: 10px;" tabindex="0" role="button" aria-disabled="false"><div class="ds-focus-ring"></div></div></div></div></div></div><div style="--assistant-last-margin-bottom: 32px;" class="_4f9bf79 d7dc56a8 _43c05b5"><div style="--panel-width: 0px;" class="ds-message _63c77b1"><div class="ds-markdown" style="--ds-md-zoom: 1.143;"><h1><span>🔌 </span><strong><span>DIAGRAMA DE CONEXIONES CLARO PARA DEEP PEDAL</span></strong></h1><p class="ds-markdown-paragraph"><span>Aquí tienes </span><strong><span>3 versiones</span></strong><span> del diagrama, desde el más simple al más detallado:</span></p><h2><span>🎨 </span><strong><span>VERSIÓN 1: DIAGRAMA VISUAL SENCILLO</span></strong></h2><div class="md-code-block md-code-block-dark"><div class="md-code-block-banner-wrap"><div class="md-code-block-banner md-code-block-banner-lite"><div class="_121d384"><div class="d2a24f03"><span class="d813de27">text</span></div></div></div></div></div></div></div></div><pre>        ╔═══════════════════════════════════════╗
        ║        STM32F103C6 (Blue Pill)        ║
        ║                                       ║
        ║  ┌──────────────────────────────┐    ║
        ║  │         CONEXIONES ADC       │    ║
        ║  │                              │    ║
POT. GAS ────┤ PA1 ──[ADC CH1]─ GAS       │    ║
        ║  │                              │    ║
POT. FRENO ──┤ PA4 ──[ADC CH4]─ FRENO     │    ║
        ║  │                              │    ║
POT. EMB. ───┤ PA5 ──[ADC CH5]─ EMBRAGUE  │    ║
        ║  │                              │    ║
    3.3V ────┤ 3V3 ──────────── ALIMENT.  │    ║
        ║  │                              │    ║
    GND ─────┤ GND ──────────── TIERRA    │    ║
        ║  └──────────────────────────────┘    ║
        ║                                       ║
        ║  ┌──────────────────────────────┐    ║
        ║  │          CONEXIÓN USB        │    ║
        ║  │                              │    ║
        ║  │ USB-D+ ──────► PA12          │    ║
        ║  │ USB-D- ──────► PA11          │    ║
        ║  │ 5V     ──────► 5V (opcional) │    ║
        ║  │ GND    ──────► GND           │    ║
        ║  └──────────────────────────────┘    ║
        ║                                       ║
        ║  ┌──────────────────────────────┐    ║
        ║  │           LED ESTADO         │    ║
        ║  │                              │    ║
LED AZUL ───┤ PC13 ─────────────── LED    │    ║
        ║  │ (a GND con resistor 220Ω)    │    ║
        ║  └──────────────────────────────┘    ║
        ╚═══════════════════════════════════════╝</pre><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _33882ae"></svg><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _28d7e84"></svg><h2><span>📊 </span><strong><span>VERSIÓN 2: TABLA DE CONEXIONES DETALLADA</span></strong></h2><h3><strong><span>Conexiones Principales:</span></strong></h3><div class="ds-scroll-area _1210dd7 c03cafe9"><div class="ds-scroll-area__gutters" style="position: sticky; top: 0px; left: 0px; right: 0px; height: 0px; --container-height: 1020px;"><div class="ds-scroll-area__horizontal-gutter" style="left: 0px; right: 0px; display: block; top: calc(var(--container-height) - 14px); height: 10px;"></div><div class="ds-scroll-area__vertical-gutter" style="right: 0px; top: 8px; bottom: calc(0px - var(--container-height) + 8px); width: 10px;"></div></div>
Componente | Pin STM32 | Función | Color Sugerido
-- | -- | -- | --
POTENCIÓMETRO GAS |   |   |  
→ Terminal Central | PA1 | ADC Channel 1 | Amarillo
→ Terminal VCC | 3.3V | Alimentación | Rojo
→ Terminal GND | GND | Tierra | Negro
POTENCIÓMETRO FRENO |   |   |  
→ Terminal Central | PA4 | ADC Channel 4 | Verde
→ Terminal VCC | 3.3V | Alimentación | Rojo
→ Terminal GND | GND | Tierra | Negro
POTENCIÓMETRO EMBRAGUE |   |   |  
→ Terminal Central | PA5 | ADC Channel 5 | Azul
→ Terminal VCC | 3.3V | Alimentación | Rojo
→ Terminal GND | GND | Tierra | Negro
USB |   |   |  
→ D+ | PA12 | USB Data+ | Blanco
→ D- | PA11 | USB Data- | Verde
→ 5V | 5V | Alimentación (opc) | Rojo
→ GND | GND | Tierra USB | Negro
LED INDICADOR |   |   |  
→ Ánodo (+) | 3.3V | VCC LED | Rojo
→ Cátodo (-) | PC13 | Control LED | Naranja
→ Resistor | GND | 220Ω en serie | -

</div><h2><span>📸 </span><strong><span>DIAGRAMA PARA WIKI/MARKDOWN:</span></strong></h2><div class="md-code-block md-code-block-dark"><div class="md-code-block-banner-wrap"><div class="md-code-block-banner md-code-block-banner-lite"><div class="_121d384"><div class="d2a24f03"><span class="d813de27">markdown</span></div></div></div></div></div><pre>```mermaid
graph TD
    subgraph "POTENCIÓMETROS"
        GAS[Gas 10kΩ] --&gt; PA1
        FRENO[Freno 10kΩ] --&gt; PA4  
        EMB[Embrague 10kΩ] --&gt; PA5
        
<span class="token code keyword">        GAS --&gt; 3V3
        FRENO --&gt; 3V3
        EMB --&gt; 3V3
        
        GAS --&gt; GND
        FRENO --&gt; GND
        EMB --&gt; GND
    end</span>
    
<span class="token code keyword">    subgraph "STM32F103C6"
        PA1[PA1 - ADC1_CH1] --&gt; MCU
        PA4[PA4 - ADC1_CH4] --&gt; MCU
        PA5[PA5 - ADC1_CH5] --&gt; MCU
        PC13[PC13 - LED] --&gt; MCU
        3V3[3.3V Output] --&gt; MCU
        GND[Ground] --&gt; MCU
    end</span>
    
<span class="token code keyword">    subgraph "USB"
        USB[Conector USB] --&gt; PA11[PA11 - D-]
        USB --&gt; PA12[PA12 - D+]
        USB --&gt; 5V[5V Input]
        USB --&gt; GND
    end</span>
    
<span class="token code keyword">    LED[LED Azul] --&gt; PC13
    LED --&gt; 3V3_via[via 220Ω]</span>
    
<span class="token code keyword">    3V3 --&gt; 3V3_via</span></pre><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _33882ae"></svg><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 12 12" fill="none" class="_9bc997d _28d7e84"></svg><div style="--panel-width: 0px;" class="ds-message _63c77b1"><div class="ds-markdown" style="--ds-md-zoom: 1.143;"><h2><span>🖼️ </span><strong><span>PARA SUBIR A GITHUB:</span></strong></h2><ol start="1"><li><p class="ds-markdown-paragraph"><strong><span>Crea archivo</span></strong><span> </span><code>hardware/diagrama-conexiones.md</code></p></li><li><p class="ds-markdown-paragraph"><strong><span>Copia</span></strong><span> el diagrama que más te guste</span></p></li><li><p class="ds-markdown-paragraph"><strong><span>Añade fotos reales</span></strong><span> de tu montaje</span></p></li><li><p class="ds-markdown-paragraph"><strong><span>Sube</span></strong><span> a GitHub</span></p></li></ol><h2><span>🚀 </span><strong><span>¿QUÉ VERSIÓN PREFIERES?</span></strong></h2><ol start="1"><li><p class="ds-markdown-paragraph"><strong><span>Visual simple</span></strong><span> (diagrama ASCII)</span></p></li><li><p class="ds-markdown-paragraph"><strong><span>Tabla detallada</span></strong><span> (para copiar/pegar)</span></p></li><li><p class="ds-markdown-paragraph"><strong><span>Esquema eléctrico</span></strong><span> (técnico)</span></p></li><li><p class="ds-markdown-paragraph"><strong><span>Paso a paso</span></strong><span> (para principiantes)</span></p></li><li><p class="ds-markdown-paragraph"><strong><span>Mermaid</span></strong><span> (para GitHub/wiki)</span></p></li></ol><p class="ds-markdown-paragraph"><strong><span>¿Quieres que te haga una versión específica para la Wiki?</span></strong><span> O quizás un </span><strong><span>diagrama en formato imagen</span></strong><span> que puedas descargar y compartir.</span></p></div></div><div class="ds-theme" style="--ds-rgb-hover: 68 68 77; --ds-rgb-input: 85 85 98; --ds-rgb-input-focus: 58 58 70; --ds-rgb-label-1: 248 250 255; --ds-rgb-label-2: #BBB; --ds-rgb-primary: 78 107 245; --ds-bordered-secondary-button-color: var(--dsr-text-1); --ds-input-prefix-color: var(--dsr-text-1); --ds-modal-content-color: #3A3A46; --ds-text-primary-button-color: #6780FE; --ds-tabs-active-color: #6780FE;"></div><div class="ds-flex _0a3d93b" style="align-items: center; gap: 10px;"><div class="ds-flex _965abe9 _54866f7" style="align-items: center; gap: 10px;"><div class="db183363 ds-icon-button ds-icon-button--m ds-icon-button--sizing-container" tabindex="0" role="button" aria-disabled="false"><div class="ds-icon-button__hover-bg"></div><div class="ds-icon"><svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"></svg></div></div></div></div><div class="db183363 ds-icon-button ds-icon-button--m ds-icon-button--sizing-container" tabindex="0" role="button" aria-disabled="false"><div class="ds-focus-ring"></div></div><div class="db183363 ds-icon-button ds-icon-button--m ds-icon-button--sizing-container" tabindex="0" role="button" aria-disabled="false"><div class="ds-icon-button__hover-bg"></div><div class="ds-icon"><svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"></svg></div></div><div class="db183363 ds-icon-button ds-icon-button--m ds-icon-button--sizing-container" tabindex="0" role="button" aria-disabled="false"><div class="ds-focus-ring"></div></div><div class="db183363 ds-icon-button ds-icon-button--m ds-icon-button--sizing-container" tabindex="0" role="button" aria-disabled="false"><div class="ds-icon-button__hover-bg"></div><div class="ds-icon"><svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"></svg></div></div><div class="db183363 ds-icon-button ds-icon-button--m ds-icon-button--sizing-container" tabindex="0" role="button" aria-disabled="false"><div class="ds-focus-ring"></div></div><div class="db183363 ds-icon-button ds-icon-button--m ds-icon-button--sizing-container" tabindex="0" role="button" aria-disabled="false"><div class="ds-icon-button__hover-bg"></div><div class="ds-icon"><svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"></svg></div></div><div class="db183363 ds-icon-button ds-icon-button--m ds-icon-button--sizing-container" tabindex="0" role="button" aria-disabled="false"><div class="ds-focus-ring"></div></div><div class="db183363 ds-icon-button ds-icon-button--m ds-icon-button--sizing-container" tabindex="0" role="button" aria-disabled="false"><div class="ds-icon-button__hover-bg"></div><div class="ds-icon"><svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"></svg></div></div><div class="dad65929"><div style="--assistant-last-margin-bottom: 32px;" class="_4f9bf79 d7dc56a8 _43c05b5"><div class="ds-flex _0a3d93b" style="align-items: center; gap: 10px;"><div class="ds-flex _965abe9 _54866f7" style="align-items: center; gap: 10px;"><div class="db183363 ds-icon-button ds-icon-button--m ds-icon-button--sizing-container" tabindex="0" role="button" aria-disabled="false"><div class="ds-focus-ring"></div></div></div><div style="flex: 1 1 0%;"></div></div></div></div><div class="d72636e2"></div><div class="aaff8b8f"></div><div class="_020ab5b"><div class="_24fad49"><div class="ds-scroll-area__gutters" style="position: absolute; inset: 0px; --container-height: 62px;"><div class="ds-scroll-area__horizontal-gutter" style="left: 8px; right: 8px; display: block; bottom: 0px; height: 10px;"></div><div class="ds-scroll-area__vertical-gutter" style="right: 0px; top: 20px; bottom: 0px; width: 8px;"></div></div></div></div>