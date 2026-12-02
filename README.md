# AME · Auto Media Empire v3

![Estado](https://img.shields.io/badge/estado-terminado-8250df) ![Plataforma](https://img.shields.io/badge/Ubuntu%20server-Python-informational) ![Código](https://img.shields.io/badge/código-privado-lightgrey)

> Una fábrica de YouTube Shorts que funciona sola: elige el tema, escribe el guion, pone la voz, monta el vídeo con subtítulos y lo programa en YouTube.

## El problema

Mantener varios canales de Shorts a mano (buscar temas, escribir, grabar, editar, subtitular y subir) lleva horas por vídeo.
Quería comprobar si un pipeline automático podía sostener **varios canales a la vez y en dos idiomas** con una calidad aceptable y un coste casi nulo.

## Demo

> 📸 *Pendiente*: captura de los canales y un Short de ejemplo. Los vídeos temporales no se conservan en el servidor.

## Cómo funciona

```mermaid
flowchart LR
    T["Selector de temas<br/>(evita repetir el historial)"] --> G["Guion<br/>Claude Agent SDK / Groq"]
    G --> H{"Validación<br/>del gancho"}
    H -->|score bajo| G
    H --> V["Voz<br/>Coqui XTTS<br/>(respaldo: Edge TTS)"]
    V --> F["Footage por frase<br/>Pexels · Pixabay"]
    F --> MX["Montaje<br/>música + SFX + tramos"]
    MX --> S["Subtítulos<br/>Whisper, palabra a palabra"]
    S --> TH["Miniatura"]
    TH --> UP["Subida a YouTube<br/>con publishAt programado"]
    UP --> HI[("history.jsonl<br/>por canal")]
    SCH["Planificador semanal<br/>ventanas horarias · máx/día ·<br/>separación mínima"] --> T
    PH["Salud de proveedores<br/>+ reglas de respaldo"] -.-> G & V & F
```

- **Cada canal es un perfil**: idioma, tono, prompts de sistema, plantilla visual, horario de publicación y productos (formatos).
- **Cadena de respaldo por proveedor**: si un modelo o API falla, el pipeline sigue con la siguiente opción y lo deja registrado.
- **Guardarraíles**: un canal sin token OAuth válido se salta solo, hay límites de subidas por día y una ventana horaria, y la publicación real está detrás de un interruptor explícito.
- Integrado con mi orquestador [NED](https://github.com/javidimu/ned-showcase), que lo vigila y lo controla por Telegram.

## Stack

| Capa | Tecnologías |
|---|---|
| Pipeline | Python 3.12, systemd, planificador propio |
| Texto | Claude Agent SDK, Groq |
| Voz | Coqui XTTS (local, GPU), Edge TTS como respaldo |
| Vídeo | ffmpeg, MoviePy, Whisper (subtítulos) |
| Material | APIs de Pexels y Pixabay, biblioteca de música y SFX |
| Publicación | YouTube Data API v3 (OAuth, `publishAt`) |

## Resultados (medidos)

- **448 Shorts subidos a YouTube** en **5 canales (3 en español, 2 en inglés)** entre el **31 de julio y el 6 de septiembre de 2026**. Lo dice el historial del pipeline: cada vídeo tiene su `video_id`.
- Ejecución completa auditada (tema → vídeo programado en YouTube): **~13 minutos**, Short de **60,7 s** en 7 tramos.
- Coste del guion en esa ejecución: **0,0037 $** (122 palabras, 4 s). Validación del gancho: **85/100**.
- Guion típico: **~110 palabras** (mediana de todas las subidas).
- **~16.800 líneas** de Python.

## Qué aprendí

- **Las cadenas de respaldo valen más que el mejor modelo.** Un proveedor que desaparece (un modelo retirado devolvía 404) no puede tumbar el pipeline.
- Hay que distinguir **"privado" de "programado"**: una subida con `publishAt` se hace pública sola. Las acciones irreversibles necesitan un interruptor explícito.
- Hay que verificar fuera del propio log: después de subir, consultar la API de YouTube para confirmar que el vídeo existe y tiene la fecha correcta.
- Los tokens OAuth caducan y se rompen. La renovación tiene que ser un proceso vigilado, no algo que se da por hecho.

## Estado actual

🟣 **Terminado.** El pipeline cumplió su objetivo (448 Shorts publicados) y está parado. Sus piezas (planificador, puente y renovación de tokens) se están reconstruyendo dentro de NED.

## ¿Por qué no está el código?

Es un proyecto propio, en desarrollo o con posibilidades comerciales, así que el repositorio de código es privado.
Este repo es solo un **escaparate**: qué hace, cómo está construido y qué resultados ha dado.

Estoy abierto a **colaborar, licenciarlo o hacer una demo en directo**.

## Contacto

Si te interesa este proyecto o algo parecido, escríbeme:

- ✉️ **frjadimu06@gmail.com**
- 💼 [LinkedIn · Francisco Javier Díaz Muñoz](https://www.linkedin.com/in/francisco-javier-d%C3%ADaz-mu%C3%B1oz-183b7a363/)

---

<sub>Parte de mi portfolio → [github.com/javidimu](https://github.com/javidimu)</sub>
