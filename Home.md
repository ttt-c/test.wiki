# 📝 Ani-ES Wiki

Bienvenido a la **wiki oficial de ani-es**. Aquí encontrarás guías, documentación y consejos para usar y configurar el proyecto.

---

## 🔹 Índice

- [Guías](#guías)  
- [FAQ](#faq)  
- [Contribuir](#contribuir)  
- [Licencia](#licencia)  

---

## 🔹 Guías

### Cómo descargar y añadir `mpv` al PATH en Windows

<details>
<summary>Ver guía paso a paso</summary>

1. **Descarga `mpv`**  
   Ve a la página oficial de [`mpv`](https://mpv.io/installation/) y descarga la versión para Windows.

2. **Extrae el archivo**  
   Descomprime el contenido en una carpeta de tu elección, por ejemplo:
   `C:\mpv\`

3. **Añade `mpv` al PATH**  
- Presiona `Win + X` → **Sistema** → **Configuración avanzada del sistema** → **Variables de entorno**.  
- En **Variables del sistema**, selecciona `Path` → **Editar** → **Nuevo** y añade la ruta donde está `mpv.exe`.  
- Haz clic en **Aceptar** en todas las ventanas.

4. **Verifica la instalación**  
  Abre CMD y ejecuta:
  `mpv --version`