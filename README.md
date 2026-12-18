# Hola, soy Edgar Albelda 👋

**Desarrollador iOS · Swift 6.4 · SwiftUI · App Intents**

Desarrollo apps nativas para el ecosistema Apple, con especial atención a la arquitectura, la concurrencia moderna y los problemas reales. Llevo más de 10 años trabajando en el sector del agua y el riego, y eso marca el tipo de herramientas que me gusta construir: apps prácticas que resuelven problemas del día a día de una organización.

📍 Valencia, España · 🌍 Disponible para trabajo en remoto y proyectos freelance

---

## 🧑‍💻 Sobre mí

- 📱 Desarrollador iOS nativo centrado en **Swift 6.4** y **SwiftUI**; aprendiendo y construyendo desde 2020
- 🛠 Trabajo siempre con las últimas herramientas: **Xcode 27.3**
- 🎓 Graduado en el **Swift Developer Program 2025** de Apple Coding Academy
- 🏗 Cuido la arquitectura: diseño orientado a protocolos, concurrencia estricta y código testeable
- 🖥 También programo **Swift en servidor con Vapor**, así que puedo construir tanto la app como su backend
- 💧 Conocimiento del sector del agua y el riego (más de 10 años de experiencia)
- 🌍 Mejorando mi inglés técnico y conversacional

---

## 🧰 Tecnologías

| Área | Tecnologías |
|---|---|
| **Lenguajes** | Swift 6.4, SQL |
| **Interfaz** | SwiftUI, Observation, Swift Charts, Liquid Glass |
| **Concurrencia** | Concurrencia estricta de Swift 6, async/await, actores |
| **Integración con el sistema** | App Intents, Siri, Foundation Models, Vision |
| **Datos y backend** | SwiftData (esquemas versionados y migraciones), iCloud, importación CSV/JSON, APIs REST, Supabase (Row-Level Security), Vapor, Leaf |
| **Calidad** | Swift Testing, UI tests con XCTest, TDD, Swift Package Manager, arquitectura modular, Instruments |
| **Herramientas** | Xcode 27.3, Git y GitHub |

---

## 📂 Proyectos destacados

### 🌱 FertiPlan: planificación de abonado y fertirrigación
App nativa para iPhone (adaptable a iPad) que sustituye la hoja de cálculo con la que un ingeniero agrónomo planificaba el abonado y la fertirrigación de sus cultivos. Reproduce todos los cálculos, corrige los errores de la hoja y muestra los resultados en un panel visual tipo SCADA ligero. Funciona sin conexión.

- **Motor de cálculo** aislado en un Swift Package local (`FertiPlanCore`), con 13 fórmulas documentadas, gestión de unidades y validaciones: un dato que falta se muestra como *«no disponible»* con su motivo, nunca como un cero
- Fincas, sectores de riego, caudales y calendarios de riego; planes anuales con reparto mensual por campaña
- Gráficos interactivos con **Swift Charts**: reparto mensual y acumulado, comparación entre campañas y entre sectores
- **Importación CSV/JSON** con validación fila a fila y plantilla para compartir
- **SwiftData** con esquemas versionados y plan de migración; repositorios detrás de protocolos (SwiftData y en memoria)
- **Más de 350 tests** con Swift Testing (dominio, motor y view models) y UI tests con XCTest, más un hook de pre-commit que bloquea los commits con tests en rojo
- Accesibilidad (VoiceOver, texto grande, contraste de los gráficos) y rendimiento medido con Instruments (cálculos en menos de 0,3 ms)
- Desarrollada por fases a partir de una especificación escrita, una guía de arquitectura y un registro de decisiones

`Swift 6.4` `iOS 27` `SwiftUI` `Observation` `SwiftData` `Swift Charts` `Swift Testing` `Swift Package`

### 🛠 MANTIS: gestión de mantenimiento industrial por voz
App iOS que permite al responsable de mantenimiento registrar y consultar incidencias **por voz a través de Siri**, sin sacar el móvil del bolsillo. Se conecta mediante su API a una plataforma de mantenimiento industrial ya existente.

- Integración con App Intents y Siri
- Concurrencia estricta de Swift 6, SwiftUI y diseño Liquid Glass (iOS 26)
- Backend en Supabase con Row-Level Security
- Arquitectura multi-target con un Swift Package local
- Desarrollada con TDD y Swift Testing

`Swift 6` `SwiftUI` `App Intents` `Supabase` `Swift Testing`

### 💧 Monitorización de contadores de riego
App multiplataforma (iPhone, iPad y Mac) para una comunidad de regantes:
- Consulta las lecturas diarias de los contadores a través de una API
- Detecta consumos anómalos comparándolos con el histórico
- Exporta las alertas a CSV y sincroniza los datos con iCloud

`SwiftUI` `API REST` `iCloud` `Multiplataforma`

---

## 📈 En qué estoy trabajando

- 🚀 Preparando mis primeras apps para publicarlas en la App Store
- 🌐 Construyendo mi web personal **íntegramente en Swift** con Vapor y Leaf
- 🧠 Explorando la IA en el dispositivo con el framework Foundation Models de Apple

---

## 📫 Contacto

[![LinkedIn](https://img.shields.io/badge/LinkedIn-edgaralbelda-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/edgaralbelda/)

- 📧 Correo: *próximamente*
- 🌐 Web: *próximamente*

⭐️ *Abierto a proyectos freelance y colaboraciones. ¡No dudes en escribirme!*
