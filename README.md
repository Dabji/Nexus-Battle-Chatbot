<div align="center">

<img src="docs/media/logo.webp" alt="The Nexus Battles VI" width="420" />

# 🤖 Nexus Battles VI — Chatbot

**Un asistente propio, sin modelos de lenguaje: rápido, barato y capaz de decir «no lo sé».**

<img src="https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.13" />
<img src="https://img.shields.io/badge/FastAPI-0.142-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI 0.142" />
<img src="https://img.shields.io/badge/scikit--learn-1.9-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn 1.9" />
<img src="https://img.shields.io/badge/PostgreSQL-datos-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL datos" />
<img src="https://img.shields.io/badge/Pruebas-27%20archivos-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="Pruebas 27 archivos" />
<img src="https://img.shields.io/badge/Licencia-MIT-F2C14E?style=for-the-badge" alt="Licencia MIT" />

<img src="docs/media/demo.gif" alt="Un jugador abre la ayuda y pregunta cómo funciona el turno" width="800" />

[🎯 Qué hace](#-qué-hace) · [🧱 Arquitectura](#-arquitectura) · [🧠 El modelo](#-cómo-entiende-una-pregunta) · [📊 Resultados](#-qué-tan-bueno-es) · [🔧 Cómo se hizo](#-cómo-se-hizo) · [🚀 Pruébalo](#-pruébalo-en-tu-equipo) · [🇺🇸 English](#-english)

</div>

---

## 🎯 Qué hace

El asistente responde dudas sobre reglas, modos de juego, subastas y cuenta, en español y en inglés. **No usa un LLM**: es un clasificador entrenado por nosotros, con respuestas escritas por personas. No puede inventar.

| | |
|---|---|
| 💡 **Respuestas** | 70 temas, 35 en español y 35 en inglés |
| ✍️ **Tolera errores** | Entiende preguntas mal escritas |
| 🤷 **Sabe callar** | Si no está seguro, sugiere preguntas o abre un caso de soporte |
| 🎒 **Tus datos** | Con sesión consulta tu inventario, misiones, subastas y avisos |
| 🧭 **Acciones guiadas** | Te lleva a la pantalla correcta; nunca compra ni puja por ti |
| 🔐 **Privacidad** | Conversaciones cifradas y secretos tachados antes de guardar |
| 📈 **Administración** | Base de conocimiento, métricas y versiones del modelo |

<sub>Las pantallas son de [Nexus-Battle-Web](https://github.com/Dabji/Nexus-Battle-Web), grabadas con datos de prueba.</sub>

## 🧱 Arquitectura

Es el único servicio en **Python**. Mantiene la misma arquitectura hexagonal que los demás, e *import-linter* la comprueba en cada PR.

```mermaid
flowchart LR
  web["🎮 Web"] -->|"HTTP + token"| entrada
  subgraph srv["🤖 Chatbot"]
    direction LR
    entrada["Adaptadores<br/>de entrada"] --> casos["Casos de uso"] --> dominio["Dominio<br/>tema, confianza, versión"]
    casos --> salida["Adaptadores<br/>de salida"]
  end
  salida --> base[("PostgreSQL")]
  salida -->|"con el token del jugador"| otros["🎒 Player-Inventory · 🗺️ Missions<br/>🔨 Auction · 💰 Wallet · 🔔 Notifications"]
```

- Consulta tus datos **con tu propio token**: no tiene permisos especiales y solo ve lo que verías tú.
- Una versión nueva del modelo nace como candidata y solo se activa si **supera a la vigente**.
- Contraseñas y datos de pago se tachan **antes** de guardar la conversación.

## 🧠 Cómo entiende una pregunta

```mermaid
flowchart LR
  a["«komo funsiona<br/>el turno»"] --> b["Trozos de<br/>2 a 5 letras<br/>(TF-IDF)"] --> c["Regresión<br/>logística"] --> d{"¿Confianza<br/>≥ 0,10?"}
  d -->|"sí"| e["Respuesta escrita<br/>por una persona"]
  d -->|"no"| f["Preguntas sugeridas<br/>o soporte"]
```

Trabajar con **trozos de letras** en vez de palabras es lo que tolera las faltas de ortografía: «funciona» y «funsiona» comparten varios trozos.

## 📊 Qué tan bueno es

Lo medimos con **10.000 preguntas mal escritas** a propósito, 384 de ellas sin sentido:

| | Resultado |
|---|---|
| Tema correcto en preguntas con sentido | **8.559 de 9.616** (89 %) |
| Disparates ante los que calló | **384 de 384** |

> [!IMPORTANT]
> **En esa misma prueba el asistente no respondió ninguna.** Acertaba el tema, pero su confianza nunca llegaba al umbral de 0,55 que habíamos elegido a ojo. Bajarlo a 0,10, con los datos delante, le permite contestar unas 4.300, con 98 de cada 100 en el tema correcto, y seguir callando ante los disparates.

Los datos están en el [registro de la prueba](docs/pruebas/registro-10000.md) y en los [parámetros de entrenamiento](docs/parametros-entrenamiento-v1.md).

## 🔧 Cómo se hizo

Nació en el tercer sprint, a cargo de **Team Alfa**. El documento del juego pedía un modelo propio y entrenable, y la decisión de producto fue no depender de un LLM de terceros.

**Lo que se complicó**

- **Acertar y quedarse callado.** El modelo era mejor de lo que parecía. El problema era el umbral, no el entrenamiento, y solo se vio al medir por separado «acertó el tema» y «respondió».
- **La versión que no se promueve.** Con la base de conocimiento inicial, el modelo candidato acierta cerca del 73 % en validación y la regla exige el 80 %. No se activa solo, y así debe ser.
- **Preguntas que no son de reglas.** «¿Cómo funciona un torneo?» y «¿cómo va mi torneo?» se parecen mucho. Ahora solo consulta tus datos cuando está seguro de que preguntas por ellos.

## 🚀 Pruébalo en tu equipo

Necesitas [**uv**](https://docs.astral.sh/uv/), que instala Python 3.13 por ti. Guarda en memoria, así que no hace falta Docker:

```bash
git clone https://github.com/Dabji/Nexus-Battle-Chatbot.git
cd Nexus-Battle-Chatbot
uv sync --frozen
uv run python -m chatbot.main
```

En otra terminal, carga la base de conocimiento y pregúntale:

```bash
curl -X POST http://localhost:3011/api/v1/chatbot/admin/knowledge/import \
  -H 'content-type: application/json' --data-binary @docs/diccionario/semilla-v1.json

curl -X POST http://localhost:3011/api/v1/chatbot/messages \
  -H 'content-type: application/json' -d '{"text":"como funciona el turno"}'
```

| | |
|---|---|
| Documentación de la API | <http://localhost:3011/api/docs> |
| Estado del servicio | <http://localhost:3011/api/health/ready> |

Sin cargar la base de conocimiento no responde nada: está vacía a propósito. Las rutas de administración solo quedan abiertas en modo de desarrollo.

<details>
<summary><b>🧪 Pruebas</b></summary>

```bash
uv run pytest -m "not db"   # sin Docker
uv run pytest -m db         # PostgreSQL real; requiere Docker
uv run ruff check .
uv run mypy
uv run lint-imports         # reglas de arquitectura
```

</details>

<details>
<summary><b>📁 Estructura</b></summary>

```text
src/chatbot/
├── domain/          Temas, confianza y métricas, sin dependencias
├── application/     Casos de uso y puertos
├── adapters/        HTTP, PostgreSQL, scikit-learn y otros servicios
└── infrastructure/  Configuración, migraciones, salud y arranque
docs/diccionario/    Base de conocimiento publicada
docs/pruebas/        Evaluación de 10.000 preguntas
```

</details>

## 📖 Documentación

- [Guía técnica](docs/guia-tecnica.md): contratos, configuración y detalle de cada historia
- [Arquitectura](docs/architecture.md) · [Parámetros de entrenamiento](docs/parametros-entrenamiento-v1.md) · [Evaluación](docs/pruebas/registro-10000.md)
- [🎓 Aprende con este repositorio](LEARN.md) · [Cómo contribuir](CONTRIBUTING.md) · [Seguridad](SECURITY.md) · [Cambios](CHANGELOG.md)

## 🧩 Parte de Nexus Battles VI

| | Repositorio | Qué hace | Datos / tecnología |
|---|---|---|---|
| 🎮 | [Web](https://github.com/Dabji/Nexus-Battle-Web) | La aplicación: todo lo que ve el jugador | React |
| 🔐 | [Account](https://github.com/Dabji/Nexus-Battle-Account) | Registro, sesión, roles y sanciones | PostgreSQL |
| 🎒 | [Player-Inventory](https://github.com/Dabji/Nexus-Battle-Player-Inventory) | Héroes, equipamiento, cofres e inventario | MongoDB |
| 📚 | [Catalog](https://github.com/Dabji/Nexus-Battle-Catalog) | Productos, habilidades y su administración | MongoDB |
| 🛒 | [Commerce](https://github.com/Dabji/Nexus-Battle-Commerce) | Carrito, pedidos y pago simulado | PostgreSQL |
| ⚔️ | [Combat](https://github.com/Dabji/Nexus-Battle-Combat) | Batallas por turnos, chat e IA de combate | MongoDB |
| 🗺️ | [Missions](https://github.com/Dabji/Nexus-Battle-Missions) | Misiones, dificultades y recompensas | PostgreSQL |
| 🏆 | [Tournament](https://github.com/Dabji/Nexus-Battle-Tournament) | Torneos de doble eliminación | PostgreSQL |
| 🔨 | [Auction](https://github.com/Dabji/Nexus-Battle-Auction) | Subastas, pujas y puja automática | PostgreSQL |
| 💰 | [Wallet](https://github.com/Dabji/Nexus-Battle-Wallet) | Créditos, reservas y apuestas | PostgreSQL |
| 💬 | [Community](https://github.com/Dabji/Nexus-Battle-Community) | Comentarios, reseñas y moderación | PostgreSQL |
| 🔔 | [Notifications](https://github.com/Dabji/Nexus-Battle-Notifications) | Avisos en la campana y correos | MongoDB |
| 🤖 | **Chatbot** ← estás aquí | Asistente propio en Python, sin LLM | PostgreSQL |
| ☁️ | [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure) | AWS con Terraform, ADR y despliegue | Terraform |
| 📋 | [Management](https://github.com/Dabji/Nexus-Battle-Management) | Backlog, historias de usuario y Scrum | GitHub Projects |

## 👥 Quiénes lo construyeron

<table>
<tr>
<td align="center" width="140"><a href="https://github.com/StonksUp"><img src="https://github.com/StonksUp.png?size=120" width="64" alt="StonksUp" /><br /><sub><b>StonksUp</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/Dabji"><img src="https://github.com/Dabji.png?size=120" width="64" alt="Dabji" /><br /><sub><b>Dabji</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/josemora090525"><img src="https://github.com/josemora090525.png?size=120" width="64" alt="josemora090525" /><br /><sub><b>josemora090525</b></sub></a><br /><sub>Team Alfa</sub></td>
</tr>
</table>

<sub>Según el historial de este repositorio. El equipo completo, de 18 personas, está en [Nexus-Battle-Web](https://github.com/Dabji/Nexus-Battle-Web#-equipo).</sub>

## 📄 Licencia

Código bajo [licencia MIT](LICENSE). Proyecto académico de la Universidad Pontificia Bolivariana (UPB). El arte y la marca que aparecen en las capturas se rigen por el [inventario de recursos de Web](https://github.com/Dabji/Nexus-Battle-Web/blob/main/docs/assets/inventario-activos.md).

---

<div align="center">

## 🇺🇸 English

</div>

**Chatbot** answers questions about Nexus Battles VI in Spanish and English, with **no LLM**: a small classifier trained by the team picks an answer written by a person. It cannot make things up.

- **Character n-grams + logistic regression** tolerate spelling mistakes.
- **Measured, not assumed:** on 10,000 badly written questions it found the right topic in 8,559 of 9,616, and stayed silent on all 384 nonsense ones.
- **The threshold lesson:** in that run it answered nothing, because 0.55 was too strict. Lowering it to 0.10 made it useful.
- **No special privileges:** it reads your data with your own token.
- **Hexagonal Python**, enforced with import-linter.

**Run it:** `uv sync --frozen && uv run python -m chatbot.main`, then import `docs/diccionario/semilla-v1.json`. API docs at <http://localhost:3011/api/docs>.

<details>
<summary><b>All 15 repositories</b></summary>

| | Repository | What it does | Data / tech |
|---|---|---|---|
| 🎮 | [Web](https://github.com/Dabji/Nexus-Battle-Web) | The app: everything the player sees | React |
| 🔐 | [Account](https://github.com/Dabji/Nexus-Battle-Account) | Sign-up, sessions, roles and sanctions | PostgreSQL |
| 🎒 | [Player-Inventory](https://github.com/Dabji/Nexus-Battle-Player-Inventory) | Heroes, gear, chests and inventory | MongoDB |
| 📚 | [Catalog](https://github.com/Dabji/Nexus-Battle-Catalog) | Products, skills and their back office | MongoDB |
| 🛒 | [Commerce](https://github.com/Dabji/Nexus-Battle-Commerce) | Cart, orders and simulated checkout | PostgreSQL |
| ⚔️ | [Combat](https://github.com/Dabji/Nexus-Battle-Combat) | Turn-based battles, chat and combat AI | MongoDB |
| 🗺️ | [Missions](https://github.com/Dabji/Nexus-Battle-Missions) | Missions, difficulties and rewards | PostgreSQL |
| 🏆 | [Tournament](https://github.com/Dabji/Nexus-Battle-Tournament) | Double-elimination tournaments | PostgreSQL |
| 🔨 | [Auction](https://github.com/Dabji/Nexus-Battle-Auction) | Auctions, bids and auto-bid | PostgreSQL |
| 💰 | [Wallet](https://github.com/Dabji/Nexus-Battle-Wallet) | Credits, holds and stakes | PostgreSQL |
| 💬 | [Community](https://github.com/Dabji/Nexus-Battle-Community) | Comments, reviews and moderation | PostgreSQL |
| 🔔 | [Notifications](https://github.com/Dabji/Nexus-Battle-Notifications) | In-app alerts and emails | MongoDB |
| 🤖 | **Chatbot** ← you are here | In-house Python assistant, no LLM | PostgreSQL |
| ☁️ | [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure) | AWS with Terraform, ADRs and deployment | Terraform |
| 📋 | [Management](https://github.com/Dabji/Nexus-Battle-Management) | Backlog, user stories and Scrum | GitHub Projects |

</details>

Code under the [MIT License](LICENSE). Academic project of the Universidad Pontificia Bolivariana (UPB).
