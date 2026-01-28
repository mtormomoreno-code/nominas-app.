# 🚀 GUÍA: SUBIR APP A GITHUB PAGES

## 📋 ARCHIVOS PREPARADOS

He preparado todo lo necesario:
- ✅ `index.html` → Tu app optimizada para iOS
- ✅ `README.md` → Documentación del proyecto
- ✅ `.gitignore` → Archivos a ignorar por Git

---

## 🎯 OPCIÓN 1: SUBIDA MANUAL (MÁS FÁCIL)

### PASO 1: Crear repositorio en GitHub

1. Ve a https://github.com
2. Click en el botón **"New"** (verde, arriba a la izquierda)
3. Nombre del repositorio: `nominas-app`
4. Descripción: "Sistema de gestión de nóminas para restaurantes"
5. Selecciona **"Public"**
6. ✅ Marca **"Add a README file"** 
7. Click en **"Create repository"**

### PASO 2: Subir archivos

1. En tu nuevo repositorio, click en **"Add file"** → **"Upload files"**
2. Arrastra estos archivos que te he preparado:
   - `index.html`
   - `README.md` (reemplaza el que creó GitHub)
   - `.gitignore`
3. Escribe en "Commit message": "Initial commit - App de nóminas"
4. Click en **"Commit changes"**

### PASO 3: Activar GitHub Pages

1. En tu repositorio, ve a **"Settings"** (arriba a la derecha)
2. En el menú lateral izquierdo, click en **"Pages"**
3. En "Branch", selecciona **"main"** (o "master")
4. Click en **"Save"**
5. **Espera 1-2 minutos**
6. Refresca la página
7. Verás un mensaje: **"Your site is live at https://[tu-usuario].github.io/nominas-app"**

### PASO 4: Probar

1. Abre la URL en Safari (iPhone)
2. Debería funcionar perfectamente
3. Guárdala en pantalla de inicio

---

## 🎯 OPCIÓN 2: DESDE TERMINAL (SI TIENES GIT)

```bash
# 1. Ir al directorio con los archivos
cd nominas-app-github

# 2. Inicializar repositorio
git init

# 3. Añadir archivos
git add .

# 4. Hacer commit
git commit -m "Initial commit - App de nóminas iOS compatible"

# 5. Añadir repositorio remoto (reemplaza TU_USUARIO)
git remote add origin https://github.com/TU_USUARIO/nominas-app.git

# 6. Subir a GitHub
git push -u origin main

# 7. Ve a GitHub Settings → Pages y activa GitHub Pages
```

---

## 📱 CÓMO INSTALAR EN iPHONE

Una vez la app esté en GitHub Pages:

1. **Abrir en Safari** (iPhone)
   - Navega a: `https://[tu-usuario].github.io/nominas-app`

2. **Añadir a pantalla de inicio**
   - Toca el botón **Compartir** (cuadrado con flecha ↑)
   - Scroll hacia abajo
   - Selecciona **"Añadir a pantalla de inicio"**
   - Escribe el nombre: **"Nóminas"**
   - Toca **"Añadir"**

3. **Usar como app**
   - Ahora aparece en tu pantalla de inicio
   - Tócala para abrir
   - Funciona como app nativa

---

## ✅ VERIFICACIÓN

### La URL funciona cuando:
- ✅ Puedes abrirla en cualquier navegador
- ✅ Los botones responden
- ✅ Puedes añadir/editar/eliminar empleados
- ✅ Se genera PDF correctamente

### Si NO funciona:
1. Espera 2-3 minutos más (GitHub Pages tarda en activarse)
2. Limpia caché del navegador
3. Prueba en modo incógnito
4. Verifica que GitHub Pages está activado en Settings

---

## 🔄 ACTUALIZAR LA APP EN EL FUTURO

Si necesitas hacer cambios:

1. Ve a tu repositorio en GitHub
2. Click en `index.html`
3. Click en el icono del lápiz (✏️ Edit)
4. Haz los cambios
5. Scroll abajo y click en **"Commit changes"**
6. **Espera 1-2 minutos** y los cambios se reflejarán en la URL

---

## 📊 VENTAJAS DE GITHUB PAGES

✅ **Gratis para siempre**
✅ **URL permanente**
✅ **SSL/HTTPS automático** (seguro)
✅ **Sin límites de tráfico** (para uso normal)
✅ **Fácil de actualizar**
✅ **Funciona en cualquier dispositivo**

---

## 🚨 IMPORTANTE

**LIMITACIÓN DE LOCALSTORAGE:**
- Los datos se guardan en el navegador
- Si cambias de dispositivo → no verás los datos
- Si borras caché → pierdes los datos
- **SOLUCIÓN:** Usa el botón "Cerrar Mes" para generar PDF de backup

**PRÓXIMO UPGRADE (FASE 2):**
- Almacenamiento en Google Drive
- Datos sincronizados entre dispositivos
- Backup automático en la nube

---

## 💬 SIGUIENTES PASOS

1. **YO:** Te preparo los archivos (✅ HECHO)
2. **TÚ:** Subes a GitHub siguiendo esta guía (15 min)
3. **RESULTADO:** URL funcionando en iPhone
4. **DESPUÉS:** Te ayudo a instalarla en la pantalla de inicio

---

¿Necesitas ayuda con algún paso? ¡Avísame! 🚀
