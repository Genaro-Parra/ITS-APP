# 📋 Asistencia — App móvil de gestión de asistencia académica

App móvil para que **docentes** tomen asistencia desde el celular y **estudiantes** consulten su asistencia por materia. Consume la API REST del **Sistema GITS**.

Desarrollada como trabajo final de la materia *Aplicaciones Móviles* (Tecnicatura Superior en Desarrollo de Software Full Stack — ITS N°13, Cipolletti).

![React Native](https://img.shields.io/badge/React_Native-0.88-61DAFB?logo=react&logoColor=black)
![Expo](https://img.shields.io/badge/Expo_SDK-58-000020?logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white)

<!-- Capturas: reemplazá por las tuyas (por ejemplo, en docs/screenshots/) -->
<p align="center">
  <img src="<img width="1358" height="667" alt="image" src="https://github.com/user-attachments/assets/2bdd260b-6ee9-4161-ab8c-78fded77beea" />
" width="200" alt="Login" />
  <img src="<img width="1366" height="677" alt="image" src="https://github.com/user-attachments/assets/5e7d83aa-9ddc-4cda-a913-651c1316c3d9" />
" width="200" alt="Materias del docente" />
  <img src="<img width="1359" height="666" alt="image" src="https://github.com/user-attachments/assets/fe2f1c5e-c4c3-413c-ad29-2ffce73efc99" />
" width="200" alt="Planilla de asistencia" />
  <img src="<img width="1361" height="681" alt="image" src="https://github.com/user-attachments/assets/107e830d-96ea-45c7-b280-b1ee9035950b" />
" width="200" alt="Asistencia del estudiante" />
</p>

---

## ✨ Funcionalidades

### 👩‍🏫 Docente
- Ver las materias asignadas y los estudiantes inscriptos en cada una.
- **Abrir una clase** eligiendo la fecha y el tema del día. Si ya existe una clase ese día, se abre la existente.
- **Tomar asistencia** con cuatro estados: Presente, Ausente, Tarde y Justificada. El docente no puede guardar hasta marcar a todos los estudiantes.
- Cerrar la clase y **reabrirla para corregir**, indicando un motivo.
- Consultar el **historial de clases** de cada materia.

### 🎓 Estudiante
- Ver las materias en las que está inscripto.
- Consultar su **asistencia por materia**, con el detalle clase por clase y el porcentaje.

### 🔐 Sesión
- Login con las credenciales del Sistema GITS.
- Token guardado de forma segura con `expo-secure-store` y **restauración de la sesión** al abrir la app.
- **Cambio de contraseña obligatorio** en el primer ingreso.
- Cierre de sesión automático si el token vence (401).
- Control de rol: solo pueden entrar docentes y estudiantes.

---

## 🛠️ Stack

| | |
|---|---|
| **Framework** | React Native 0.88 + Expo SDK 58 |
| **Navegación** | Expo Router (rutas basadas en archivos) |
| **Lenguaje** | TypeScript |
| **Estado de sesión** | React Context (`SessionProvider`) |
| **Almacenamiento seguro** | `expo-secure-store` |
| **API** | REST con JWT (Bearer token) — Sistema GITS |

---

## 🏗️ Arquitectura

El código está organizado **por feature**. Las pantallas no hacen `fetch` directamente: siempre pasan por un hook y un service.

```
src/
├── app/                  # Pantallas (Expo Router)
│   ├── login.tsx
│   ├── change-password.tsx
│   ├── teacher/          # Flujo docente
│   └── student/          # Flujo estudiante
├── features/             # Lógica por dominio: services, hooks y tipos
│   ├── auth/
│   ├── courses/
│   ├── attendance/
│   └── student/
├── components/           # UI reutilizable (ui/, attendance/, courses/, students/)
├── lib/
│   ├── api/api.client.ts # Cliente HTTP único
│   └── storage/          # Wrapper de almacenamiento seguro
├── hooks/                # useApiQuery: carga, error y reintento
└── constants/            # Tema, estados de asistencia, turnos
```

**Decisiones de diseño:**
- **Cliente HTTP centralizado.** Un solo lugar maneja la URL base, los headers, el token, el timeout (15 s), el desempaquetado de la respuesta `{ success, data }` y los mensajes de error legibles: sin conexión, timeout, 429, 5xx.
- **Pantalla → hook → service.** Las pantallas solo renderizan. Los hooks (`useAttendanceSheet`, `useClassSessions`, etc.) manejan el estado y los services hablan con la API.
- **Estados de UI consistentes.** Un mismo componente `FeedbackState` muestra carga, error con reintento y listas vacías en toda la app.
- **Una sola fuente de verdad** para la etiqueta y el color de cada estado de asistencia (`constants/attendance.ts`).

---

## 🚀 Cómo correrlo

**Requisitos:** Node.js LTS y la app **Expo Go** en el celular (o un emulador Android/iOS).

```bash
git clone https://github.com/Genaro-Parra/ITS-APP.git
cd ITS-APP
npm install
cp .env.example .env      # opcional: por defecto usa la API del Sistema GITS
npx expo start
```

Escaneá el código QR con Expo Go, o presioná `a` para Android o `w` para web.

### Variables de entorno

| Variable | Descripción | Default |
|---|---|---|
| `EXPO_PUBLIC_API_URL` | URL base de la API | `https://api-gits.innovaweb.com.ar` |

### Scripts

| Comando | Qué hace |
|---|---|
| `npm start` | Inicia el servidor de desarrollo de Expo |
| `npm run android` / `ios` / `web` | Abre la app en esa plataforma |
| `npm run typecheck` | Chequeo de tipos con TypeScript |

---

## 👤 Autor

**Genaro Parra** — Desarrollador Full Stack
[LinkedIn](https://www.linkedin.com/in/genaro-parra-7b11542b0/) · [GitHub](https://github.com/Genaro-Parra)
