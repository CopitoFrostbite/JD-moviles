# JournalDay – Diario personal móvil

Aplicación Android enfocada en **bienestar y productividad personal**, donde el usuario puede registrar su día a día, adjuntar imágenes, clasificar entradas por estado de ánimo y configurar recordatorios.

Este repositorio está pensado para mostrar un proyecto sólido de desarrollo móvil en un portafolio profesional, con arquitectura por capas, persistencia local, sincronización con API y uso de buenas prácticas modernas en Android.

---

## 🚀 Propuesta de valor

**JournalDay** permite centralizar en una sola app:
- Registro de entradas tipo diario con título, contenido, mood y fecha.
- Gestión de borradores, edición y borrado lógico.
- Adjuntos de imágenes en las entradas.
- Recordatorios personales programables.
- Perfil de usuario con autenticación y actualización de datos.
- Sincronización entre almacenamiento local (Room) y backend remoto (Retrofit).

En términos de producto, está diseñada para usuarios que quieren documentar hábitos, emociones y tareas sin perder información cuando no hay conexión.

---

## ✨ Funcionalidades principales

- **Autenticación de usuario** (registro, login, actualización de perfil y contraseña).
- **Diario personal**:
  - Crear y editar entradas.
  - Guardar borradores.
  - Marcar entradas eliminadas (soft delete).
  - Ordenar por nombre, fecha, estado de edición, borrador y estado de ánimo.
- **Imágenes por entrada**:
  - Asociación de imágenes con journals.
  - Visualización detallada de adjuntos.
- **Recordatorios**:
  - Alta, edición y eliminación de recordatorios.
  - Integración con alarmas/receivers del sistema.
- **Modo offline-first**:
  - Persistencia local en SQLite con Room.
  - Sincronización condicional cuando hay conectividad.

---

## 🧱 Arquitectura y enfoque técnico

El proyecto está estructurado con una arquitectura por capas:

- **UI Layer**: Activities, Fragments, adapters y navegación.
- **ViewModel Layer**: coordinación de estado/UI con `LiveData` y corrutinas.
- **Data Layer**:
  - `Repository` como punto único de acceso a datos.
  - `Room` (DAO + entidades) para persistencia local.
  - `Retrofit` para comunicación con API REST.
- **Inyección de dependencias** con **Hilt/Dagger**.

Este enfoque mejora mantenibilidad, escalabilidad y testabilidad del código.

---

## 🛠️ Stack tecnológico

- **Kotlin**
- **Android SDK** (minSdk 26, targetSdk 34)
- **MVVM + Repository Pattern**
- **Room** (base de datos local)
- **Retrofit + OkHttp + Gson** (consumo API)
- **Hilt / Dagger** (inyección de dependencias)
- **Coroutines + LiveData**
- **Navigation Component**
- **WorkManager / AlarmReceiver**
- **Firebase Analytics + Crashlytics**
- **Glide** (manejo de imágenes)

---

## 📁 Estructura del proyecto

```text
app/src/main/java/com/example/app1
├── data
│   ├── local        # Room: DAOs y database
│   ├── model        # Entidades y modelos de dominio
│   ├── remote       # Servicio Retrofit
│   └── repository   # Reglas de acceso y sincronización de datos
├── di               # Módulo de inyección (Hilt)
├── ui               # Fragments, activities y adapters
├── utils            # Utilidades (estado de red, UI state, prefs)
└── viewmodel        # ViewModels por feature
```

---

## ▶️ Cómo ejecutar el proyecto

### Prerrequisitos
- Android Studio (última versión estable recomendada).
- JDK 8+.
- SDK Android 34.
- Emulador o dispositivo físico con Android 8.0+.

### Pasos
1. Clona el repositorio.
2. Abre el proyecto en Android Studio.
3. Sincroniza Gradle.
4. Ejecuta la app en un emulador/dispositivo.

También puedes validar desde terminal:

```bash
./gradlew test
```

---

## 🌐 API y sincronización

La app consume un backend REST para usuarios, journals e imágenes. 
La base URL configurada actualmente es:

```text
https://apimoviles-yha6.onrender.com/api/
```

El flujo de datos prioriza el almacenamiento local y sincroniza con nube cuando detecta conexión, reduciendo fricción para el usuario en escenarios offline.

---

## 🧩 Retos técnicos resueltos

- Diseño de flujo **offline/online** con resolución básica de estados (`isDraft`, `isEdited`, `isDeleted`).
- Manejo de sincronización de entidades relacionadas (entradas + imágenes).
- Separación clara de responsabilidades entre UI, lógica de negocio y persistencia.
- Integración de analítica y crash reporting para mejorar observabilidad.

---

## 📌 Mejoras futuras (roadmap)

- Tests unitarios/instrumentados con mayor cobertura por módulo.
- Estrategia de sincronización con políticas de conflictos más robustas.
- CI/CD para builds automáticos y quality gates.
- Migración gradual de pantallas XML a Jetpack Compose.
- Métricas de uso y dashboards de producto.

---

## 👨‍💻 Autoría y contexto de portafolio

Proyecto desarrollado como muestra de competencias en:
- Desarrollo Android nativo con Kotlin.
- Arquitectura de aplicaciones móviles escalables.
- Integración de servicios backend y persistencia local.
- Diseño de funcionalidades centradas en experiencia de usuario.

Si estás evaluando este repositorio con fines de contratación, este proyecto demuestra capacidad para construir una app real con múltiples módulos funcionales y decisiones técnicas orientadas a producción.
