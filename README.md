# PostureScreen

Aplicación web, pensada para el celular, que usa la cámara para estimar la alineación de hombros, columna y pelvis en tiempo real. Es una herramienta de tamizaje: **no da un diagnóstico médico**.

**[Ver demo](https://posturescreen.vercel.app/)**

> **EN:** Mobile-first web app that uses the camera and MediaPipe Pose to estimate shoulder, spine and pelvis alignment in real time. It is a screening tool, not a medical diagnosis.

## Cómo funciona

1. MediaPipe detecta los puntos del cuerpo en el navegador, desde la cámara o desde una foto de la galería.
2. La app promedia las últimas 10 posiciones de cada punto para reducir el temblor de la medición.
3. Si la persona está girada respecto a la cámara, descarta la medición y le pide ponerse de frente.
4. Calcula tres ángulos y los clasifica con un semáforo.

| Medida | Qué compara | Normal | Atención | Revisar |
|---|---|---|---|---|
| Hombros (STA) | Línea entre hombros y la horizontal | hasta 3° | más de 3° | más de 5° |
| Pelvis (TPA) | Línea entre caderas y la horizontal | hasta 3° | más de 3° | más de 5° |
| Columna | Eje del tronco y la vertical | hasta 6° | más de 6° | más de 10° |

La medida de columna aparece en la app como "Cobb", pero es una aproximación a partir de hombros y caderas. No equivale al ángulo de Cobb que se mide en una radiografía.

## Tecnologías

React 19 · Vite · MediaPipe Tasks Vision · Firebase (autenticación y Firestore)

## Cómo ejecutarlo

```bash
npm install
npm run dev
```

El navegador pedirá permiso para usar la cámara.

## Estructura

```
src/
├── components/               # inicio de sesión, captura, resultados e historial
├── hooks/usePoseAnalysis.js  # cálculo de ángulos y clasificación
└── firebase.js               # configuración de Firebase
```

---
**Juan Camilo Castro López** · [Portafolio](https://portafolio-juan-castro.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/juancastrolopez/)
