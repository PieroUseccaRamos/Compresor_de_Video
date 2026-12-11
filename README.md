# VIDEO COMPRESSOR PRO

Aplicación de escritorio y web local (Electron + FFmpeg) para **reducir drásticamente el peso de tus videos** conservando su calidad visual, lista para usar tanto en **guardado local** como para **Google Drive**.

---

## ✨ Características principales

* **Modo Local o Google Drive desde el comienzo:** Elige al iniciar si quieres guardar el video comprimido en una carpeta local (`*_Comprimido.mp4`) o prepararlo optimizado para Google Drive (`*_GoogleDrive.mp4`).
* **Optimizado para Google Drive (`-movflags +faststart` + `yuv420p`):** Reproducción instantánea en el reproductor web de Google Drive sin esperas ni errores de vista previa.
* **Perfiles inteligentes y Tamaño Objetivo:** Elige entre perfiles listos (*Recomendado 1080p*, *Ultra-Ligero 720p*, *Calidad Original*, *HEVC H.265*) o fija un **tamaño máximo en MB / GB** para calcular el bitrate automáticamente.
* **Soporte para archivos grandes (20–50+ GB):** FFmpeg lee y escribe directamente desde disco por flujo continuo, sin cargar el video completo en RAM.
* **Listo al instante tras `npm install`:** Incluye `ffmpeg-static` y `ffprobe-static` para **Windows, macOS y Linux** (no necesitas instalar FFmpeg manualmente, aunque también detecta `bin/` o el `PATH` del sistema si lo prefieres).
* **Modo Claro y Oscuro automático:** Interfaz adaptativa al tema del sistema operativo con soporte completo de teclado y accesibilidad.

---

## 📋 Requisitos

* **Node.js 18 LTS o superior** ([nodejs.org](https://nodejs.org/))
* Sistema operativo: Windows 10/11, macOS o Linux.

---

## 🚀 Instalación y uso rápido (para cualquiera que clone este repositorio)

```bash
git clone https://github.com/PieroUseccaRamos/Compresor_de_Video.git
cd Compresor_de_Video
npm install
npm start
```

### En Windows (con un clic)
* **Aplicación de escritorio (recomendado):** ejecuta `scripts\START.bat`
* **Modo navegador web conectado a FFmpeg local:** ejecuta `scripts\START-WEB.bat` y abre `http://127.0.0.1:4180`

### En macOS / Linux
* Ejecuta `chmod +x scripts/START.sh && ./scripts/START.sh` o directamente `npm start`
* Para usar el modo navegador web: `npm run web` y abre `http://127.0.0.1:4180`

---

## 📦 Generar instalador distribuible

* **Windows (.exe NSIS):** `npm run dist` (o ejecuta `scripts\BUILD-EXE.bat`) → salida en `dist/`
* **macOS (.dmg):** `npm run dist:mac`
* **Linux (.AppImage):** `npm run dist:linux`

*(Nota: si colocas tus propios ejecutables `ffmpeg.exe` y `ffprobe.exe` en `bin/`, el programa los usará con prioridad; de lo contrario usará automáticamente los incluidos vía `ffmpeg-static` y `ffprobe-static`).*

---

## 📄 Licencia

MIT — consulta el archivo [LICENSE](LICENSE).
