# Montar archivos grandes en el Emulador de Android mediante SD Virtual (Linux)

Cuando necesitas probar bases de datos o archivos pesados en el emulador de Android sin duplicarlos en el APK ni saturar el almacenamiento interno, puedes crear una imagen de tarjeta SD virtual (`.img`) en Linux.

---

## Comparativa de Formatos

| Característica | FAT32 (`mksdcard`) | exFAT (`mkfs.exfat`) |
| :--- | :--- | :--- |
| **Tamaño máximo por archivo** | **4 GB** (límite estricto) | **Sin límite práctico** (16 EB) |
| **Compatibilidad Android** | Todas las versiones | Android 13+ (y dispositivos modernos) |
| **Herramienta de creación** | `mksdcard` (incluida en Android SDK) | `truncate` + `mkfs.exfat` (`exfatprogs`) |
| **Cuándo usarlo** | Archivos menores a 4 GB | Archivos mayores a 4 GB (ej. 5.7 GB) |

---

## Opción 1: Imagen en FAT32 (Archivos menores a 4 GB)

1. **Crear la imagen SD** usando la herramienta oficial del SDK de Android:
   ```bash
   ~/Android/Sdk/emulator/mksdcard -l DB_TEST 2048M ~/sdcard_fat32.img
   ```

2. **Montar la imagen y copiar el archivo:**
   ```bash
   mkdir -p /tmp/sd_temp
   sudo mount -o loop ~/sdcard_fat32.img /tmp/sd_temp
   sudo cp /ruta/en/linux/tu_archivo.db /tmp/sd_temp/
   sudo umount /tmp/sd_temp
   ```

3. **Iniciar el emulador adjuntando la SD:**
   ```bash
   ~/Android/Sdk/emulator/emulator -avd NOMBRE_DEL_AVD -sdcard ~/sdcard_fat32.img
   ```

---

## Opción 2: Imagen en exFAT (Archivos mayores a 4 GB)

> **Requisito previo:** Instalar herramientas exFAT en Linux si no están disponibles:
> * Ubuntu/Debian: `sudo apt install exfatprogs`
> * Fedora: `sudo dnf install exfatprogs`
> * Arch: `sudo pacman -S exfatprogs`

1. **Crear una imagen vacía** con el tamaño deseado (ej. 6.5 GB):
   ```bash
   truncate -s 6500M ~/sdcard_exfat.img
   ```

2. **Formatear la imagen como `exFAT`:**
   ```bash
   mkfs.exfat -L DB_TEST ~/sdcard_exfat.img
   ```

3. **Montar la imagen y copiar el archivo pesado:**
   ```bash
   mkdir -p /tmp/sd_temp
   sudo mount -o loop ~/sdcard_exfat.img /tmp/sd_temp
   sudo cp /ruta/en/linux/archivo_grande.db /tmp/sd_temp/
   sudo umount /tmp/sd_temp
   ```

4. **Iniciar el emulador adjuntando la SD:**
   ```bash
   ~/Android/Sdk/emulator/emulator -avd NOMBRE_DEL_AVD -sdcard ~/sdcard_exfat.img
   ```

---

## Notas Útiles

* **Listar tus AVDs disponibles:**
  ```bash
  ~/Android/Sdk/emulator/emulator -list-avds
  ```
* **Configurar la SD de forma permanente en Android Studio:**
  `Device Manager` > `Edit (lápiz)` > `Show Advanced Settings` > `Memory and Storage` > `SD Card` > `External file` (seleccionar el archivo `.img`).
* **Ver la ruta asignada dentro de Android:**
  ```bash
  adb shell ls /storage
  ```
  El archivo estará disponible en `/storage/XXXX-XXXX/tu_archivo.db`.
