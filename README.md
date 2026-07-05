# Calculadora de IMC — Vitalidad IMC

Aplicación web de una sola página (SPA) para calcular el Índice de Masa Corporal (IMC), con recomendaciones profesionales personalizadas según el resultado. Construida en **un solo archivo HTML** con CSS y JavaScript embebidos — sin frameworks, sin dependencias, sin necesidad de instalación.

## Archivos entregables

```
imc-calculator/
└── index.html   ← Toda la aplicación (HTML + CSS + JavaScript)
```

## Cómo usarla en tu computador

No requiere ningún paso de instalación:

1. Descarga `index.html`.
2. Haz doble clic sobre el archivo — se abrirá directamente en tu navegador.

## Cómo publicarla gratis en GitHub Pages

### Paso 1 — Crea un repositorio en GitHub

1. Ve a [github.com](https://github.com) e inicia sesión.
2. Clic en el ícono **"+"** (arriba a la derecha) → **"New repository"**.
3. Ponle un nombre, por ejemplo `calculadora-imc`.
4. Déjalo en **público**.
5. Clic en **"Create repository"**.

### Paso 2 — Sube el archivo

1. En la página de tu repositorio recién creado, busca el enlace **"uploading an existing file"** (o usa el botón **"Add file" → "Upload files"**).
2. Arrastra el archivo `index.html` a la ventana.
3. Baja y haz clic en **"Commit changes"**.

### Paso 3 — Activa GitHub Pages

1. En tu repositorio, ve a la pestaña **"Settings"**.
2. En el menú lateral, busca **"Pages"**.
3. En **"Source"**, elige la rama **`main`** y la carpeta **`/ (root)`**.
4. Clic en **"Save"**.
5. Espera 1-2 minutos. Tu sitio quedará publicado en:
   ```
   https://tu-usuario.github.io/calculadora-imc/
   ```

### Paso 4 — Comparte el enlace

Ese enlace ya es funcional y se puede abrir desde cualquier computador, tablet o celular.

## Funcionalidades incluidas

- Formulario con validaciones (campos vacíos, valores negativos, edad mínima, peso/estatura mayores a cero).
- Cálculo automático del IMC con 2 decimales.
- Tarjeta de resultado animada con: nombre, edad, peso, estatura, IMC y categoría.
- Barra visual (gauge) que ubica el resultado dentro del rango de categorías.
- Mensaje personalizado con el nombre del usuario, distinto para cada categoría (bajo peso, peso ideal, sobrepeso, obesidad).
- Mínimo 5 recomendaciones profesionales por categoría, con ícono para cada una.
- Aviso médico permanente.
- Botones: "Calcular nuevamente", "Imprimir resultado" y "Descargar en PDF" (usa el diálogo nativo de impresión del navegador — al imprimir, elige "Guardar como PDF" como destino).
- Diseño responsive (computador, tablet, celular) con efecto glassmorphism y animaciones suaves.
- Accesibilidad básica: foco visible, `prefers-reduced-motion` respetado.

## Créditos

Desarrollado por **Simón Touzard Restrepo** — v1.
