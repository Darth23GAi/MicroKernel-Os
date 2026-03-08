# 🚀 Guía: Tu Primer Kernel Booteable

## ¿Qué vas a hacer?

Vas a compilar un pequeño bootloader que:
1. Es cargado por QEMU (emulador de CPU)
2. Imprime "Booted!" en la pantalla
3. Se detiene

**Tiempo:** 15 minutos

---

## PASO 1: Preparar el entorno

Abre una terminal (Ctrl+Alt+T en Linux, Terminal en Mac).

Copia esto:

```bash
# Crear carpeta de trabajo
mkdir -p ~/microos_project
cd ~/microos_project

# Verificar que tenemos las herramientas
nasm --version      # Deberías ver: NASM version X.XX
gcc --version       # Deberías ver: gcc (GCC) X.X.X
ld --version        # Deberías ver: GNU ld (GNU Binutils) X.XX
qemu-system-x86_64 --version  # Deberías ver: QEMU emulator version X.X.X
```

Si alguno falla, instala:

```bash
# Ubuntu/Debian
sudo apt install build-essential nasm qemu-system-x86

# macOS (con Homebrew)
brew install nasm qemu
```

---

## PASO 2: Crear los archivos

### Opción A: Copiar desde aquí

Los archivos están listos para descargar:
- `simple_boot.asm` (el bootloader)
- `build_and_run.sh` (el script de compilación)

Descárgalos a ~/microos_project/

### Opción B: Crearlos manualmente

**Archivo: `simple_boot.asm`**

Abre tu editor favorito (vim, nano, VS Code, etc.):

```bash
nano simple_boot.asm
```

Copia todo el contenido del archivo simple_boot.asm (que ves arriba).

Guarda: Ctrl+O, Enter, Ctrl+X

---

**Archivo: `build_and_run.sh`**

```bash
nano build_and_run.sh
```

Copia el contenido del script.

Guarda y hazlo ejecutable:

```bash
chmod +x build_and_run.sh
```

---

## PASO 3: Compilar

En tu terminal, dentro de ~/microos_project/:

```bash
./build_and_run.sh
```

**¿Qué sucede?**

```
╔════════════════════════════════════════╗
║ MicroOS Simple Boot - Build & Run      ║
╚════════════════════════════════════════╝

[1/4] Compilando assembly...
✓ Assembly compilado
[2/4] Linkeando...
✓ Linkado correctamente
[3/4] Información del kernel:
kernel.elf: ELF 64-bit LSB executable, x86-64, ...
[4/4] Ejecutando en QEMU...

════════════════════════════════════════
QEMU está corriendo...
════════════════════════════════════════
```

---

## PASO 4: Ver el resultado

Cuando QEMU se abra, deberías ver una **pantalla negra con "Booted!" en blanco** en la esquina superior izquierda.

```
Booted!
```

**¡FELICIDADES!** Acabas de bootear tu primer kernel.

---

## PASO 5: Salir

Para cerrar QEMU:

- **Linux**: Presiona `Ctrl+A` luego `X`
- **Mac**: Presiona `Cmd+Q`

O simplemente cierra la ventana de QEMU.

---

## 🤔 ¿Qué pasó?

```
┌──────────────────────────────────────────────┐
│ TU COMPUTADORA                               │
├──────────────────────────────────────────────┤
│                                              │
│  nasm simple_boot.asm -o simple_boot.o      │
│  └─> Compiló asm a código máquina          │
│                                              │
│  ld -T kernel.ld simple_boot.o -o kernel.elf
│  └─> Linkeó en ejecutable ELF              │
│                                              │
│  qemu-system-x86_64 -kernel kernel.elf     │
│  └─> Lanzó emulador virtual                │
│                                              │
└──────────────────────────────────────────────┘

        ↓

┌──────────────────────────────────────────────┐
│ EMULADOR VIRTUAL QEMU (CPU x86_64)           │
├──────────────────────────────────────────────┤
│                                              │
│  1. BIOS simula encendido                   │
│  2. BIOS carga kernel en 0x100000           │
│  3. Salta a _kernel_entry                   │
│  4. Assembly escribe en dirección 0xB8000   │
│     (pantalla VGA)                          │
│  5. Imprime "Booted!"                       │
│  6. hlt (CPU se duerme)                     │
│                                              │
│  RESULTADO: Ves "Booted!" en pantalla       │
│                                              │
└──────────────────────────────────────────────┘
```

---

## 📚 Entendiendo el Código

Abre `simple_boot.asm` y sigue esto:

```asm
[BITS 32]                   ; ← Modo protegido 32-bit
[ORG 0x100000]              ; ← Cargado en dirección 0x100000

; MULTIBOOT HEADER
; El firmware GRUB/QEMU busca esto
; Dice: "Soy un kernel Multiboot, cárgame"

align 4
multiboot_header:
    dd MULTIBOOT_MAGIC      ; ← "Hola, soy un kernel"
    dd MULTIBOOT_FLAGS      
    dd MULTIBOOT_CHECKSUM   ; ← Validación
    ...
```

```asm
_kernel_entry:              ; ← Punto de entrada
    cli                     ; ← Deshabilitar interrupciones
    
    ; Ahora vamos a escribir en pantalla
    ; Dirección 0xB8000 = pantalla VGA en memoria
    
    mov edi, 0xB8000        ; EDI = dirección pantalla
    
    ; Escribir 'B'
    mov byte [edi], 'B'     ; [edi] = 'B'
    mov byte [edi+1], 0x0F  ; [edi+1] = color blanco
    add edi, 2              ; edi = edi + 2 (siguiente posición)
    
    ; Escribir 'o'
    mov byte [edi], 'o'
    mov byte [edi+1], 0x0F
    add edi, 2
    
    ; ... más caracteres ...
    
    hlt                     ; ← Detener CPU (esperar indefinidamente)
```

**En resumen:**
1. CPU lee instrucciones desde dirección 0x100000
2. `cli` = Desactiva interrupciones (no queremos que nada nos moleste)
3. `mov [0xB8000], 'B'` = Escribir carácter en pantalla
4. `mov [0xB8000+1], 0x0F` = Escribir color (blanco)
5. `hlt` = CPU se duerme

---

## ✅ Checklist

- [ ] Instalé nasm, gcc, ld, qemu
- [ ] Descargué simple_boot.asm
- [ ] Descargué build_and_run.sh
- [ ] Ejecuté `chmod +x build_and_run.sh`
- [ ] Ejecuté `./build_and_run.sh`
- [ ] Vi "Booted!" en la pantalla
- [ ] Cerré QEMU exitosamente

---

## 🐛 Si algo no funciona

### Error: "nasm: command not found"
```bash
sudo apt install nasm
```

### Error: "qemu-system-x86_64: command not found"
```bash
sudo apt install qemu-system-x86
```

### QEMU no abre o cuelga
```bash
# Intenta con -display vnc en lugar de curses
# Edita build_and_run.sh línea:
# qemu-system-x86_64 -kernel kernel.elf -display vnc=127.0.0.1:5900 -m 512M
```

### La pantalla está negra o distorsionada
Eso es normal. Lo importante es que veas "Booted!" en algún lado.

---

## 🎓 Próximo Paso

Una vez que funcione, vamos a:

1. **Agregar salida serial** (más fácil que VGA)
2. **Pasar a 64-bit** (modo largo)
3. **Agregar el kernel C** (código más amigable)
4. **Hacer un scheduler** (manejar procesos)

¿Hiciste el paso 1 exitosamente? Avísame qué viste y continuamos. 😊

