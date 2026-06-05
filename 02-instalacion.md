<div align="center">

<!-- NAVEGACIÓN -->
[🏠 Inicio](./README.md) · [← Capítulo 01](./01-que-es-flutter.md) · **Capítulo 02** · [Siguiente → Primera App](./03-primera-app.md)

---

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=34&duration=3000&pause=1000&color=54C5F8&center=true&vCenter=true&width=900&lines=Instalaci%C3%B3n+y+configuraci%C3%B3n;del+entorno+Flutter;Cap%C3%ADtulo+02" alt="Typing SVG"/>

<br/>

<img src="https://img.shields.io/badge/Capítulo-02%20de%2028-54C5F8?style=for-the-badge&logo=flutter&logoColor=white"/>
<img src="https://img.shields.io/badge/Nivel-Principiante-4CAF50?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Lectura-18%20min-0175C2?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Plataformas-Windows%20%7C%20macOS%20%7C%20Linux-FF6B35?style=for-the-badge"/>

</div>

---

## 🗺️ En este capítulo aprenderás

> - ✅ Comprobar si tu máquina cumple los **requisitos del sistema**
> - 📥 Instalar el **Flutter SDK** en Windows, macOS y Linux
> - ⚙️ Configurar las **variables de entorno** correctamente
> - 🩺 Interpretar y resolver la salida de **`flutter doctor`**
> - 🖥️ Configurar tu IDE: **VS Code** y **Android Studio**
> - 📱 Crear tu primer **dispositivo virtual** (emulador Android)
> - 🍎 Configurar el **simulador iOS** (solo macOS)
> - 🔄 Gestionar múltiples versiones con **FVM**
> - 🚨 Resolver los **errores más comunes** de instalación

---

## 💻 Requisitos del sistema

<div align="center">
<img src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExaXp2bTgya3E3dGg1djgxbGZxdnJ6bHE0OW82d2hiMHVqdHV5ZW9mZSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/3oKIPnAiaMCws8nOsE/giphy.gif" width="400"/>
</div>

Antes de descargar nada, verifica que tu máquina cumple estos requisitos:

| Componente | Windows | macOS | Linux |
|-----------|---------|-------|-------|
| **SO** | Windows 10/11 (64-bit) | macOS 10.15+ (Catalina) | Ubuntu 20.04+ / Debian / Fedora (64-bit) |
| **CPU** | x86_64 | Intel o Apple Silicon | x86_64 |
| **RAM** | 8 GB mín · **16 GB recomendado** | 8 GB mín · **16 GB recomendado** | 8 GB recomendado |
| **Disco** | **10 GB+** libres | **10 GB+** libres | **10 GB+** libres |
| **Git** | Git for Windows 2.x | Incluido con Xcode CLI | `apt install git` |
| **Extras** | PowerShell 5+, Visual Studio 2022 (desktop) | Xcode 15+ | curl, unzip, libglu1-mesa |

> ⚠️ **Nota sobre el disco:** El SDK de Flutter pesa ~2.8 GB, pero una instalación completa con Android SDK, imágenes de emulador e IDE supera fácilmente los **10 GB**. Ten espacio de sobra.

> 💡 **¿Tienes solo 8 GB de RAM?** Puedes trabajar bien con Flutter, pero **no uses el emulador Android y el IDE al mismo tiempo**. Conecta un dispositivo físico para evitar ralentizaciones.

---

## 🪟 Instalación en Windows

<img align="right" src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExcHVhZ2c1b3Rkd3QwZWxneWo4b2VkZnR4eXRmMm1jb2czdnQzdGxhNSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/qgQUggAC3Pfv687qPC/giphy.gif" width="260"/>

### Paso 1 — Instalar Git para Windows

Flutter necesita Git para gestionar su SDK internamente.

1. Descarga Git desde [git-scm.com](https://git-scm.com/download/win)
2. Durante la instalación, selecciona: **"Git from the command line and also from 3rd-party software"**
3. Verifica en PowerShell:

```powershell
git --version
# git version 2.x.x ✅
```

### Paso 2 — Descargar el SDK de Flutter

1. Ve a [flutter.dev/docs/get-started/install/windows](https://docs.flutter.dev/get-started/install/windows)
2. Descarga el archivo `.zip` del canal **stable**
3. Extrae en una ruta **sin espacios y sin privilegios especiales**:

```
✅ Correcto:    C:\src\flutter
✅ Correcto:    C:\Users\TuNombre\flutter
❌ Incorrecto:  C:\Program Files\flutter    (requiere elevación)
❌ Incorrecto:  C:\Archivos de programa\flutter  (tiene espacios)
```

### Paso 3 — Añadir Flutter al PATH

**Opción A — GUI (recomendada para principiantes):**

```
1. Busca "Variables de entorno" en el menú inicio
2. Editar variables de entorno del sistema → Variables de entorno
3. En "Variables de usuario" → Path → Editar → Nuevo
4. Escribe: C:\src\flutter\bin
5. Acepta todo y reinicia PowerShell
```

**Opción B — PowerShell:**

```powershell
# Añade permanentemente al perfil de usuario
[Environment]::SetEnvironmentVariable(
    "Path",
    "$([Environment]::GetEnvironmentVariable('Path', 'User'));C:\src\flutter\bin",
    "User"
)
```

### Paso 4 — Verificar instalación

Abre una **nueva** ventana de PowerShell y ejecuta:

```powershell
flutter --version
# Flutter 3.38.x • channel stable • ...
# Dart 3.9.x • DevTools 2.x.x
```

<br clear="right"/>

---

## 🍎 Instalación en macOS

<img align="right" src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExZXFsYm5yNmxiNXI4NTN4d2N4eXJ2cjZmbnFyazZhZ29oN3JhNnFobiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/xT9IgzoKnwFNmISR8I/giphy.gif" width="260"/>

macOS es la plataforma más completa para Flutter: permite compilar para **iOS, Android, web y desktop** desde la misma máquina.

### Paso 1 — Instalar Homebrew (si no lo tienes)

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### Paso 2 — Instalar Flutter con Homebrew ⭐ Recomendado

```bash
brew install --cask flutter

# Verificar
flutter --version
```

### Paso 2 (alternativa) — Instalación manual

```bash
# Descarga y extrae en tu carpeta de desarrollo
cd ~/development
curl -O https://storage.googleapis.com/flutter_infra_release/releases/stable/macos/flutter_macos_arm64_3.38.x-stable.tar.xz
tar xf flutter_macos_arm64_3.38.x-stable.tar.xz
```

Añade al PATH en `~/.zshrc` (o `~/.bash_profile`):

```bash
echo 'export PATH="$HOME/development/flutter/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

### Paso 3 — Instalar Xcode (para iOS y macOS)

```bash
# Instala Xcode desde la Mac App Store, luego:
sudo xcode-select --switch /Applications/Xcode.app/Contents/Developer
sudo xcodebuild -runFirstLaunch

# Acepta la licencia
sudo xcodebuild -license accept
```

### Paso 4 — CocoaPods (gestión de dependencias iOS)

```bash
sudo gem install cocoapods
# O con Homebrew:
brew install cocoapods
```

> 🆕 **Swift Package Manager (2025–2026):** Flutter ahora soporta SPM como alternativa a CocoaPods para plugins iOS. Si empiezas un proyecto nuevo, consulta la guía oficial de [Flutter + Swift Package Manager](https://docs.flutter.dev/packages-and-plugins/swift-package-manager/for-app-developers).

### Paso 5 — Configurar simulador iOS

```bash
# Abre el simulador
open -a Simulator

# O desde Xcode:
# Xcode → Window → Devices and Simulators → Simulators
```

<br clear="right"/>

---

## 🐧 Instalación en Linux (Ubuntu/Debian)

### Paso 1 — Dependencias del sistema

```bash
sudo apt-get update
sudo apt-get install -y \
    curl \
    git \
    unzip \
    xz-utils \
    zip \
    libglu1-mesa \
    clang \
    cmake \
    ninja-build \
    pkg-config \
    libgtk-3-dev
```

### Paso 2 — Descargar e instalar el SDK

```bash
# Crea el directorio de desarrollo
mkdir -p ~/development
cd ~/development

# Descarga la última versión estable
wget https://storage.googleapis.com/flutter_infra_release/releases/stable/linux/flutter_linux_3.38.x-stable.tar.xz

# Extrae
tar xf flutter_linux_3.38.x-stable.tar.xz
```

### Paso 3 — Añadir al PATH

```bash
echo 'export PATH="$HOME/development/flutter/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

# Si usas zsh:
echo 'export PATH="$HOME/development/flutter/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

### Paso 4 — Verificar

```bash
flutter --version
which flutter
# /home/usuario/development/flutter/bin/flutter ✅
```

> 💡 **Linux + Android:** Necesitarás instalar Android Studio por separado para compilar apps Android. En Linux no hay soporte iOS nativo.

---

## 🩺 `flutter doctor` — Tu mejor amigo

<div align="center">
<img src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExMXllMm5pYzZwbmF0bWtwb2diMXM1ZzBmazRxYmJkMXlybGFmNWI2ZCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/3o6ZtpxSZbQRRnwCKQ/giphy.gif" width="420"/>
</div>

`flutter doctor` es el comando que **diagnostica tu instalación completa** y te dice exactamente qué falta y cómo arreglarlo. Ejecútalo siempre que tengas dudas.

```bash
flutter doctor -v
```

### 📋 Ejemplo de salida ideal (todo verde ✅)

```
Doctor summary (to see all details, run flutter doctor -v):
[✅] Flutter (Channel stable, 3.38.x, on macOS 15.x)
[✅] Android toolchain - develop for Android devices (Android SDK 35.0.x)
[✅] Xcode - develop for iOS and macOS (Xcode 16.x)
[✅] Chrome - develop for the web
[✅] Android Studio (version 2025.x)
[✅] VS Code (version 1.9x)
[✅] Connected device (2 available)
[✅] Network resources
```

### 🔴 Salida con errores — cómo interpretarla

| Símbolo | Significado | Acción |
|---------|-------------|--------|
| ✅ | Todo correcto | Ninguna |
| ⚠️ | Advertencia — funciona pero podría mejorar | Opcional |
| ❌ | Error — algo falta o está mal configurado | **Obligatorio resolver** |
| ℹ️ | Información adicional | Informativo |

```bash
# Para ver detalles completos de cada problema:
flutter doctor -v

# Para ver solo los problemas:
flutter doctor | grep -E "✗|✘|❌|!"
```

### 🔧 Errores más comunes y sus soluciones

<details>
<summary><b>❌ Android toolchain — No Android SDK found</b></summary>

```bash
# Instala Android Studio y acepta las licencias
flutter doctor --android-licenses
# Responde 'y' a todo

# Si ya tienes el SDK pero no lo encuentra:
flutter config --android-sdk /ruta/a/tu/android/sdk
```
</details>

<details>
<summary><b>❌ Xcode — Xcode installation is incomplete</b></summary>

```bash
# Reinstala las herramientas de línea de comandos
sudo xcode-select --reset
sudo xcode-select --install
sudo xcodebuild -runFirstLaunch
sudo xcodebuild -license accept
```
</details>

<details>
<summary><b>❌ CocoaPods — CocoaPods not installed</b></summary>

```bash
sudo gem install cocoapods
# Si falla con Ruby:
brew install cocoapods
pod setup
```
</details>

<details>
<summary><b>❌ Flutter — flutter command not found</b></summary>

```bash
# Verifica que el PATH está bien configurado
echo $PATH | grep flutter

# Si no aparece, añádelo de nuevo y recarga:
source ~/.zshrc   # macOS/Linux con zsh
source ~/.bashrc  # Linux con bash
# En Windows: cierra y abre una nueva PowerShell
```
</details>

<details>
<summary><b>⚠️ Android Studio — No valid Android SDK platforms found</b></summary>

```
Android Studio → SDK Manager → SDK Platforms
→ Instala Android 14 (API 34) o Android 15 (API 35)
→ En SDK Tools: instala "Android SDK Build-Tools"
```
</details>

---

## 🖥️ Configuración del IDE

Tienes dos grandes opciones. Aquí las comparamos para que elijas:

<div align="center">

| | **VS Code** | **Android Studio** |
|--|:-----------:|:-----------------:|
| **Peso** | ~100 MB | ~1.5 GB |
| **Velocidad** | ⚡ Muy rápido | 🐢 Más pesado |
| **Hot Reload UI** | ✅ | ✅ |
| **Emulador integrado** | ✅ (requiere config) | ✅ Nativo |
| **Profiler** | ⚠️ Básico vía DevTools | ✅ Completo |
| **Layout Inspector** | ❌ | ✅ |
| **Gemini AI** | ✅ Extensión | ✅ Nativo |
| **Recomendado para** | Desarrollo diario rápido | Debugging & profiling |

</div>

> 💡 **Recomendación:** Muchos developers usan **VS Code para escribir código** y abren **Android Studio ocasionalmente** para profiling o depuración avanzada.

---

### 🔵 Configuración de VS Code

<img align="right" src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExaGpnNHpiajBpejR6MzNtcXcydHJkaWNiZmZsa3dyamxzc3J3bTgzdSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/3oKIPsx2VAYAgEHC12/giphy.gif" width="250"/>

#### 1. Instala las extensiones imprescindibles

Abre VS Code → Extensions (`Ctrl/Cmd+Shift+X`) e instala:

```
🔵 Flutter         → flutter.flutter
   (instala Dart automáticamente como dependencia)

🎯 Dart            → dart-code.dart-code
📦 Pubspec Assist  → jeroen-meijer.pubspec-assist
🔍 Error Lens      → usernamehw.errorlens
🌈 Rainbow Brackets → 2gua.rainbow-brackets
```

#### 2. Configuración recomendada (`settings.json`)

```jsonc
{
  // Flutter & Dart
  "dart.flutterSdkPath": "/home/usuario/development/flutter",
  "dart.lineLength": 100,
  "dart.closingLabels": true,
  "dart.showTodos": true,
  "dart.previewFlutterUiGuides": true,
  "dart.previewFlutterUiGuidesCustomTracking": true,
  
  // Formateo automático al guardar
  "editor.formatOnSave": true,
  "[dart]": {
    "editor.formatOnSave": true,
    "editor.rulers": [100],
    "editor.tabSize": 2
  },
  
  // Autocompletado más fluido
  "editor.suggestSelection": "first",
  "editor.quickSuggestions": {
    "other": true,
    "comments": false,
    "strings": true
  }
}
```

#### 3. Atajos esenciales en VS Code para Flutter

| Atajo | Acción |
|-------|--------|
| `F5` | Ejecutar en modo debug |
| `Ctrl/Cmd+F5` | Ejecutar sin debug |
| `Ctrl/Cmd+Shift+P` → *Flutter: Hot Reload* | Hot Reload manual |
| `Ctrl/Cmd+Shift+P` → *Flutter: New Project* | Crear proyecto |
| `Ctrl/Cmd+Shift+P` → *Flutter: Run Flutter Doctor* | Ejecutar doctor |
| `Ctrl/Cmd+.` | Quick fix / sugerencias de código |

<br clear="right"/>

---

### 🟢 Configuración de Android Studio

#### 1. Instala los plugins Flutter y Dart

```
Preferences / Settings → Plugins → Marketplace
→ Busca "Flutter" → Install
   (Dart se instala automáticamente)
→ Reinicia Android Studio
```

#### 2. Configura la SDK de Flutter

```
Preferences / Settings → Languages & Frameworks → Flutter
→ Flutter SDK path: /ruta/a/tu/flutter
→ Apply → OK
```

#### 3. Habilita el Widget Preview (nuevo en 2025)

```
Settings → Experimental → Enable Widget Previewer ✅
```

---

## 📱 Crear un emulador Android (AVD)

<div align="center">
<img src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExdGhhbHl4eTNycnh4dnB1dGd1NWUwNmF3MXFhb2lhNTZzazZtd2o3ZiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/xT9IgG50Lg7rusRgqU/giphy.gif" width="380"/>
</div>

### Desde Android Studio

```
Tools → Device Manager → Create Virtual Device

1. Selecciona hardware:
   → Pixel 9 Pro (recomendado para desarrollo)
   
2. Selecciona imagen del sistema:
   → API 35 (Android 15) — canal Release
   → Descarga si no está instalada
   
3. Configuración AVD:
   → Nombre: Pixel_9_API_35
   → RAM: 2048 MB mínimo (4096 MB recomendado)
   → Almacenamiento interno: 8 GB
   
4. Finish → ▶️ para arrancar
```

### Desde línea de comandos

```bash
# Lista los emuladores disponibles
flutter emulators

# Arranca uno específico
flutter emulators --launch Pixel_9_API_35

# Lista los dispositivos conectados (incluyendo emuladores)
flutter devices
```

### ⚡ Habilitar aceleración de hardware

Para que el emulador vaya fluido, necesitas aceleración:

```
🪟 Windows:  HAXM (Intel) o WHPX (Windows Hypervisor Platform)
             → Panel de control → Características de Windows → Plataforma del hipervisor de Windows ✅

🍎 macOS:    Nativa (Hypervisor.framework) — no requiere configuración
🐧 Linux:    KVM → sudo apt install qemu-kvm libvirt-daemon-system
             → sudo usermod -aG kvm $USER (cierra sesión y vuelve a entrar)
```

---

## 🍎 Simulador iOS (solo macOS)

```bash
# Lista los simuladores disponibles
xcrun simctl list devices

# Arranca el simulador por defecto
open -a Simulator

# Arranca un simulador específico
xcrun simctl boot "iPhone 16 Pro"
open -a Simulator

# Desde Flutter, ejecuta en el simulador
flutter run -d "iPhone 16 Pro"
```

> 🆕 **iOS 18+:** Asegúrate de tener Xcode 16+ para poder compilar apps dirigidas a iOS 18 y superiores. Flutter 3.38 requiere mínimo iOS 12.2.

---

## 🔄 FVM — Flutter Version Manager

<img align="right" src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExamVybzB2cnYzNjhzaHN1aXg0eTVrd21qYjNleHBoN3E5N3c3eG5yayZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/26tn33aiTi1jkl6H6/giphy.gif" width="240"/>

**FVM** (Flutter Version Manager) es la herramienta profesional para gestionar **múltiples versiones del SDK de Flutter** por proyecto. Funciona exactamente como `nvm` para Node.js.

### ¿Cuándo necesitas FVM?

- Tienes **varios proyectos** con distintas versiones de Flutter
- Trabajas en equipo y necesitas que todos usen **la misma versión exacta**
- Quieres probar una versión **beta o canary** sin romper tus proyectos actuales

### Instalación de FVM

```bash
# Con Dart (incluido en Flutter)
dart pub global activate fvm

# Añade al PATH (macOS/Linux)
echo 'export PATH="$HOME/.pub-cache/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc

# Verifica
fvm --version
```

### Comandos esenciales de FVM

```bash
# Ver versiones disponibles
fvm releases

# Instalar una versión específica
fvm install 3.38.0
fvm install stable     # última estable
fvm install beta       # canal beta

# Establecer versión global por defecto
fvm global 3.38.0

# Establecer versión para el proyecto actual (en la raíz del proyecto)
fvm use 3.38.0
fvm use stable

# Ver versiones instaladas
fvm list

# Ejecutar Flutter con la versión del proyecto
fvm flutter run
fvm flutter pub get
fvm flutter doctor
```

### Integración con VS Code

FVM configura automáticamente `.vscode/settings.json`:

```json
{
  "dart.flutterSdkPath": ".fvm/flutter_sdk",
  "dart.flutterSdkPaths": ["~/.fvm/versions"],
  "search.exclude": {
    "**/.fvm": true
  },
  "files.watcherExclude": {
    "**/.fvm": true
  }
}
```

Añade `.fvm/flutter_sdk` a tu `.gitignore`:

```bash
echo ".fvm/flutter_sdk" >> .gitignore
# El archivo .fvm/fvm_config.json SÍ debe estar en git
```

<br clear="right"/>

---

## ✅ Checklist de instalación completa

Usa esta lista para verificar que todo está listo antes de empezar a desarrollar:

```
INSTALACIÓN BASE
□ flutter --version  →  muestra versión 3.x.x ✅
□ dart --version     →  muestra versión 3.x.x ✅
□ git --version      →  muestra versión 2.x.x ✅
□ flutter doctor     →  sin errores ❌ (advertencias ⚠️ son opcionales)

ANDROID
□ Android Studio instalado
□ Android SDK descargado (API 34 o 35)
□ Licencias aceptadas (flutter doctor --android-licenses)
□ Emulador creado y arrancado
□ flutter devices  →  muestra el emulador ✅

iOS (solo macOS)
□ Xcode instalado (versión 15+)
□ xcodebuild -license accept ejecutado
□ CocoaPods instalado
□ Simulador abierto y visible en flutter devices

IDE
□ Extensión Flutter instalada en VS Code o Android Studio
□ Flutter SDK path configurado correctamente
□ Formateo automático al guardar activado

PRIMER TEST
□ flutter create mi_primera_app
□ cd mi_primera_app && flutter run  →  app arranca ✅
```

---

## 🚀 ¡Primer `flutter run`!

Si has llegado hasta aquí con todo verde, prueba esto:

```bash
# Crea una app de prueba
flutter create hola_flutter
cd hola_flutter

# Verifica los dispositivos disponibles
flutter devices

# Ejecuta la app (elige un dispositivo)
flutter run

# O especifica el dispositivo directamente
flutter run -d emulator-5554      # Android emulador
flutter run -d "iPhone 16 Pro"    # iOS simulador
flutter run -d chrome             # Web (Chrome)
flutter run -d macos              # Desktop macOS
flutter run -d windows            # Desktop Windows
flutter run -d linux              # Desktop Linux
```

Deberías ver la app contador por defecto de Flutter arrancando en el dispositivo elegido. ¡Enhorabuena! 🎉

```
Flutter run key commands.
r Hot reload. 🔥
R Hot restart.
h List all available interactive commands.
d Detach (terminate "flutter run" but leave app running).
c Clear the screen.
q Quit (terminate the app on the device).
```

---

## 🚨 Solución de problemas frecuentes

<details>
<summary><b>🔴 "Unable to locate Android SDK" después de instalar Android Studio</b></summary>

```bash
# Verifica dónde está el SDK
# En Android Studio: Settings → SDK Manager → Android SDK Location

# Configura Flutter para encontrarlo
flutter config --android-sdk ~/Library/Android/sdk    # macOS
flutter config --android-sdk $HOME/Android/Sdk        # Linux
flutter config --android-sdk C:\Users\TU\AppData\Local\Android\Sdk  # Windows
```
</details>

<details>
<summary><b>🔴 Emulador lentísimo o que no arranca</b></summary>

```
1. Verifica que la virtualización está habilitada en BIOS
2. En Windows: habilita "Plataforma del hipervisor de Windows" en características
3. Asigna más RAM al AVD (mínimo 2048 MB)
4. Alternativa: usa un dispositivo físico con USB debugging activado
```
</details>

<details>
<summary><b>🔴 "CocoaPods not installed" en macOS después de instalar</b></summary>

```bash
# Problema común con Ruby del sistema en macOS
# Solución: instala Ruby vía rbenv y luego CocoaPods

brew install rbenv ruby-build
rbenv install 3.2.0
rbenv global 3.2.0
gem install cocoapods

# O más simple:
brew install cocoapods
```
</details>

<details>
<summary><b>🔴 "Waiting for another flutter command to release the startup lock"</b></summary>

```bash
# Hay un proceso de Flutter colgado
# macOS/Linux:
killall -9 dart

# Windows (PowerShell):
taskkill /IM dart.exe /F

# O elimina el archivo de bloqueo:
rm ~/development/flutter/bin/cache/lockfile
```
</details>

<details>
<summary><b>🟡 "flutter: command not found" tras reiniciar la terminal</b></summary>

```bash
# El PATH no se guarda correctamente
# Verifica en qué archivo de configuración de shell estás:
echo $SHELL   # /bin/zsh  o  /bin/bash

# Para zsh (macOS por defecto desde Catalina):
nano ~/.zshrc
# Añade: export PATH="$HOME/development/flutter/bin:$PATH"
source ~/.zshrc

# Para bash:
nano ~/.bashrc
# Añade la misma línea
source ~/.bashrc
```
</details>

---

## 🔗 Referencias oficiales

| Recurso | URL |
|---------|-----|
| 📖 Instalación oficial | [docs.flutter.dev/get-started/install](https://docs.flutter.dev/get-started/install) |
| 🔧 Troubleshooting | [docs.flutter.dev/get-started/install/troubleshoot](https://docs.flutter.dev/get-started/install/troubleshoot) |
| 🔄 FVM | [fvm.app](https://fvm.app) |
| 📦 Swift Package Manager | [docs.flutter.dev/packages-and-plugins/swift-package-manager](https://docs.flutter.dev/packages-and-plugins/swift-package-manager/for-app-developers) |
| 🗂️ SDK Archive | [docs.flutter.dev/release/archive](https://docs.flutter.dev/release/archive) |

---

## 🧠 Resumen del capítulo

| Paso | Comando clave | ¿Para qué? |
|------|--------------|------------|
| Instalar SDK | `brew install --cask flutter` | Obtener Flutter |
| Verificar PATH | `flutter --version` | Confirmar instalación |
| Diagnosticar | `flutter doctor -v` | Ver qué falta |
| Aceptar licencias | `flutter doctor --android-licenses` | Habilitar Android |
| Ver dispositivos | `flutter devices` | Listar emuladores/físicos |
| Primera app | `flutter create nombre && flutter run` | ¡Todo funcionando! |
| Gestión versiones | `fvm use stable` | Proyectos multiperfil |

---

<div align="center">

[← Capítulo 01: ¿Qué es Flutter?](./01-que-es-flutter.md) · [→ Capítulo 03: Tu primera app Flutter](./03-primera-app.md)

---

**Flutter Handbook** · Capítulo 02 de 28  
*Actualizado: Junio 2026 · Flutter 3.38 · Dart 3.9*

[![Flutter](https://img.shields.io/badge/Flutter-54C5F8?style=flat-square&logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](https://dart.dev)

</div>
