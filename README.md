[Read this page in English](README.en.md)

# NexoCert · Learning Lab

Una web para preparar la certificación Microsoft AI-103 con lecciones, preguntas y tarjetas de repaso.

**[Abrir NexoCert](https://svn11x.github.io/nexocert/)**

![La página de NexoCert con su menú de estudio y la ruta del examen AI-103.](docs/images/capture-home.es.svg)

## La idea en un minuto

Quieres rendir el examen AI-103, sobre crear aplicaciones de IA en Azure. Tienes muchos enlaces sueltos y no sabes qué ya estudiaste.

Con NexoCert sigues un orden:

1. **📚 Aprende.** Lee lecciones con casos y prácticas.
2. **🃏 Repasa.** Las tarjetas vuelven cuando toca verlas otra vez.
3. **📝 Practica.** Responde preguntas y simulacros, y prueba laboratorios.
4. **📈 Sigue.** Revisa tu avance y lo que conviene estudiar ahora.

El contenido es original, está en desarrollo y todavía no lo revisó una persona independiente. Aprobar un simulacro no asegura aprobar el examen. NexoCert no está afiliado a Microsoft.

## Palabras que vas a encontrar

| Palabra | Qué significa |
| --- | --- |
| Certificación | Un examen de una empresa que acredita que sabes usar su tecnología. |
| Azure | El servicio de Microsoft para usar computadores a través de internet. |
| Simulacro | Una prueba de práctica parecida al examen. |
| Laboratorio | Un ejercicio interactivo. Aquí no usa servicios reales de Azure. |
| Respaldo | Una copia de tu avance guardada en un archivo. |

## Inicio rápido

Para estudiar basta con [abrir la página](https://svn11x.github.io/nexocert/). No pide cuenta. Para probar cambios en tu equipo necesitas [Git](https://git-scm.com/downloads) y [Node.js](https://nodejs.org/) 22.12 o posterior, el programa que ejecuta el proyecto. Escribe esto en una terminal, la ventana donde se dan órdenes con texto:

```bash
git clone https://github.com/SVN11X/nexocert
cd nexocert
npm install -g pnpm@11.25.0
pnpm install --frozen-lockfile
pnpm dev
```

La última línea muestra una dirección local. Ábrela en el navegador.

## Un paso más: qué pasa por dentro

![El contenido viene con la página, tú estudias en ella y tu avance se guarda en tu navegador.](docs/images/how-it-works.es.svg)

El contenido viene dentro de la web, así que no hay un servidor propio detrás. Tu avance se guarda en el navegador que usas. No se sincroniza entre equipos. Para cambiar de equipo, abre **Datos y configuración** y exporta tu respaldo. Si borras los datos del navegador, puedes perder el avance.

## Para profundizar

| Si quieres | Lee |
| --- | --- |
| Ver las cifras del contenido, los comandos y la publicación | [Referencia](docs/reference.md) |
| Saber qué temas del examen se cubren | [Cobertura](docs/AI103_COVERAGE.md) |
| Saber de dónde sale el contenido | [Fuentes](docs/SOURCES.md) |
| Conocer qué se probó y qué no | [Pruebas](docs/TESTING.md) |
| Añadir otro examen | [Añadir exámenes](docs/ADDING_EXAMS.md) |
| Entender el código | [Arquitectura](docs/ARCHITECTURE.md) |

## Contribuir

Lee la [guía para contribuir](CONTRIBUTING.md) antes de proponer un cambio.

## Licencia

El código y el contenido original usan la licencia [MIT](LICENSE), que permite usarlos y modificarlos.
