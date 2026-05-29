# Instrucciones para subir a GitHub

Sigue estos pasos para publicar la presentación en GitHub y verla en línea con GitHub Pages.

---

## Opción A — Desde la web de GitHub (más fácil)

### Paso 1: Crear el repositorio

1. Ve a [github.com](https://github.com) e inicia sesión
2. Haz clic en **"New"** (botón verde, esquina superior izquierda)
3. Llena los datos:
   - **Repository name:** `industrias-fernandez-onboarding`
   - **Description:** `Presentación de onboarding estratégico · Industrias Fernández D. · JD Vision`
   - Selecciona **Public** (necesario para GitHub Pages gratuito)
   - NO marques "Add a README file" (ya tienes uno)
4. Haz clic en **"Create repository"**

### Paso 2: Subir los archivos

1. En la página del repositorio recién creado, haz clic en **"uploading an existing file"**
2. Arrastra y suelta estos archivos desde la carpeta `PRESENTACION SEMANA 1`:
   - `index.html`
   - `1.png`
   - `2.png`
   - `3.png`
   - `README.md`
   - `.gitignore`
3. En el campo "Commit changes" escribe:
   `Presentación onboarding Industrias Fernández D. - Semana 1`
4. Haz clic en **"Commit changes"**

### Paso 3: Activar GitHub Pages

1. Ve a **Settings** (pestaña en la parte superior del repositorio)
2. En el menú lateral izquierdo busca **"Pages"**
3. En *Source* selecciona: **Deploy from a branch**
4. En *Branch* selecciona: **main** y carpeta **/ (root)**
5. Haz clic en **Save**
6. Espera 1–2 minutos y recarga la página
7. Verás el enlace: `https://[tu-usuario].github.io/industrias-fernandez-onboarding/`

---

## Opción B — Desde la Terminal (si tienes Git instalado)

```bash
# 1. Navegar a la carpeta
cd ~/Desktop/PRESENTACION\ SEMANA\ 1

# 2. Inicializar el repositorio
git init
git add index.html 1.png 2.png 3.png README.md .gitignore

# 3. Primer commit
git commit -m "Presentación onboarding Industrias Fernández D. - Semana 1"

# 4. Conectar con GitHub (reemplaza [usuario] y [repo])
git remote add origin https://github.com/[usuario]/[repo].git
git branch -M main
git push -u origin main
```

Luego activa GitHub Pages desde Settings → Pages (igual que Opción A, Paso 3).

---

## Resultado final

Una vez publicado, la presentación estará disponible en:

```
https://[tu-usuario].github.io/industrias-fernandez-onboarding/
```

Ese enlace lo puedes compartir directamente con Claudia Fernández para que la vea en cualquier dispositivo sin necesidad de descargar nada.

---

## Notas importantes

- Los archivos PDF (Brief, Avatares, Informe, KitMarca) **NO se suben** al repositorio porque son documentos confidenciales. El `.gitignore` los excluye automáticamente.
- El archivo `index.html` **ya incluye** toda la información de los PDFs — no es necesario subirlos.
- Si el repositorio es **público**, cualquiera con el enlace podrá verlo. Si quieres privacidad, usa repositorio privado (requiere GitHub Pro para GitHub Pages).
