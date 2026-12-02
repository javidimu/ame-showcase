# AME: pipeline automatizado de producción y publicación de vídeo corto (v3)

![Estado](https://img.shields.io/badge/estado-terminado-8250df) ![Plataforma](https://img.shields.io/badge/Ubuntu%20server-Python-informational) ![Código](https://img.shields.io/badge/código-privado-lightgrey)

Sistema que produce y publica YouTube Shorts sin intervención manual. Selecciona el tema, redacta el guion, genera la locución, monta el vídeo con subtítulos y programa la publicación.

## Problema

Mantener varios canales de vídeo corto de forma manual requiere horas por pieza: búsqueda de temas, redacción, grabación, edición, subtitulado y subida.

El objetivo era comprobar si un pipeline automatizado podía sostener **varios canales simultáneos en dos idiomas**, con una calidad aceptable y un coste por vídeo cercano a cero.

## Funcionamiento

```mermaid
flowchart LR
    T["Selección de tema<br/>(sin repetir el historial)"] --> G["Guion<br/>Claude Agent SDK / Groq"]
    G --> H{"Validación<br/>del gancho"}
    H -->|puntuación baja| G
    H --> V["Locución<br/>Coqui XTTS<br/>(respaldo: Edge TTS)"]
    V --> F["Material por frase<br/>Pexels · Pixabay"]
    F --> MX["Montaje<br/>música + efectos + tramos"]
    MX --> S["Subtítulos<br/>Whisper, palabra a palabra"]
    S --> TH["Miniatura"]
    TH --> UP["Subida a YouTube<br/>con publishAt programado"]
    UP --> HI[("history.jsonl<br/>por canal")]
    SCH["Planificador semanal<br/>ventanas horarias · máximo diario ·<br/>separación mínima"] --> T
    PH["Estado de proveedores<br/>+ reglas de respaldo"] -.-> G & V & F
```

- **Cada canal se define como un perfil**: idioma, tono, prompts de sistema, plantilla visual, horario de publicación y formatos.
- **Cadena de respaldo por proveedor**: si un modelo o una API falla, el pipeline continúa con la siguiente opción y registra el cambio.
- **Controles de seguridad**: los canales sin credencial OAuth válida se omiten automáticamente. Hay un límite diario de subidas y una ventana horaria, y la publicación real requiere activar un interruptor explícito.
- Integrado con [NED](https://github.com/javidimu/ned-showcase), que lo supervisa y permite controlarlo por Telegram.

## Stack

| Capa | Tecnologías |
|---|---|
| Pipeline | Python 3.12, systemd, planificador propio |
| Texto | Claude Agent SDK, Groq |
| Voz | Coqui XTTS (local, GPU), Edge TTS como respaldo |
| Vídeo | ffmpeg, MoviePy, Whisper (subtítulos) |
| Material | APIs de Pexels y Pixabay, biblioteca de música y efectos |
| Publicación | YouTube Data API v3 (OAuth, `publishAt`) |

## Resultados medidos

- **448 Shorts publicados en YouTube** en **5 canales (3 en español y 2 en inglés)** entre el **31 de julio y el 6 de septiembre de 2026**. El historial del pipeline registra cada subida con su `video_id`.
- Ejecución completa auditada, del tema al vídeo programado en YouTube: **unos 13 minutos** para un Short de **60,7 s** en 7 tramos.
- En esa ejecución, el guion costó **0,0037 $** (122 palabras, 4 s de generación) y la validación del gancho dio **85/100**.
- Longitud típica del guion: **unas 110 palabras** (mediana de todas las subidas).
- Unas **16.800 líneas** de Python.

## Conclusiones técnicas

- **Una cadena de respaldo robusta aporta más que el mejor modelo disponible.** La retirada de un proveedor, como un modelo que pasó a devolver 404, no debe detener el pipeline.
- Es necesario distinguir entre **vídeo privado y vídeo programado**: una subida con `publishAt` se hace pública automáticamente. Las acciones irreversibles requieren una activación explícita.
- La verificación debe hacerse fuera del propio registro: tras cada subida, se consulta la API de YouTube para confirmar que el vídeo existe y tiene la fecha prevista.
- Las credenciales OAuth caducan. Su renovación debe ser un proceso supervisado.

## Estado

**Terminado.** El pipeline cumplió su objetivo con 448 Shorts publicados y está detenido. Sus componentes (planificador, puente de control y renovación de credenciales) se están reimplementando dentro de NED.

## ¿Por qué no está el código?

El código fuente de este proyecto es privado. Este repositorio documenta su funcionamiento, su arquitectura y los resultados obtenidos.

Bajo petición, puedo hacer una demostración técnica o estudiar colaboraciones y licencias.

## Contacto

- Correo: [frjadimu06@gmail.com](mailto:frjadimu06@gmail.com)
- LinkedIn: [Francisco Javier Díaz Muñoz](https://www.linkedin.com/in/francisco-javier-d%C3%ADaz-mu%C3%B1oz-183b7a363/)

---

<sub>Portfolio: [github.com/javidimu](https://github.com/javidimu)</sub>
