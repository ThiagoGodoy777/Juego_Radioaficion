# Radioafición Arcade

Juego educativo de estilo arcade retro para repasar conceptos de radioafición y comunicaciones de datos. Desarrollado como material de estudio para el trabajo final de la materia **Información y Comunicaciones**.

Funciona completamente offline en un único archivo HTML, sin dependencias externas ni instalación.

## Minijuegos incluidos

El proyecto reúne siete desafíos con retroalimentación inmediata y explicación paso a paso en cada respuesta:

1. **Historia de la Radio:** Preguntas sobre los principales hitos y referentes (Maxwell, Hertz, Tesla, Marconi, De Forest, Fessenden, Armstrong) y los inicios de la radioafición.
2. **Bandas de Frecuencia:** Identificación de bandas (VLF, LF, MF, HF, VHF, UHF, SHF, EHF), sus rangos de frecuencia y características de propagación (rebote ionosférico y línea de vista).
3. **Modos de Transmisión:** Clasificación de escenarios reales en *simplex*, *half-duplex* y *full-duplex* (radiodifusión FM, equipos *handy*/walkie-talkie, telefonía, repetidoras PTT, Ethernet).
4. **Código Morse:** Dos dinámicas combinadas: decodificación auditiva y visual (con tono CW y LED indicador) y un pulsador interactivo por botón o barra espaciadora para transmitir letras y señales básicas.
5. **Modelo OSI:** Asociación y ordenamiento de las siete capas, protocolos, dispositivos y unidades de datos (PDU: bits, tramas, paquetes, segmentos).
6. **Señales ($f = 1/T$ y $\lambda = c/f$):** Ejercicios de cálculo generados dinámicamente para convertir entre frecuencia, período y longitud de onda ($c = 3 \times 10^8\text{ m/s}$), con desarrollo resuelto.
7. **Capacidad de Canal (Nyquist y Shannon):** Cálculos de tasa máxima de bits en canales ideales ($C = 2B \log_2 M$) y ruidosos ($C = B \log_2(1 + S/N)$), incluyendo conversión de decibeles (dB) a relación lineal.

## Características técnicas

* **Archivo único:** Todo el código (HTML, CSS y JavaScript) está contenido en `RADIOAFICION_COMPLETO.html`.
* **Audio sintetizado:** Efectos retro y tono CW generados mediante la Web Audio API, sin archivos de audio externos, con control para silenciar.
* **Progreso local:** Sistema de 3 vidas, contador de puntaje y registro de récords guardado en `localStorage`.
* **Interfaz adaptable:** Estética CRT retro con tipografía monoespaciada y diseño responsive.

## Cómo jugar

1. Abrí el archivo `RADIOAFICION_COMPLETO.html` en cualquier navegador moderno.
2. Seleccioná uno de los siete minijuegos desde el menú principal.
3. Respondé los desafíos, sumá puntos y cuidá tus 3 vidas.
4. Revisá la explicación al final de cada pregunta para reforzar el tema.

## Autor

* **Thiago Godoy**
* Legajo: 46353
* Comisión: 2
* Año: 2026
