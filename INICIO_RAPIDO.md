# 🚀 GUÍA DE INICIO RÁPIDO - Qué Hacer Ahora

Hola, soy un aficionado a la tecnología y quiero construir un sistema operativo educativo.

**¿Por dónde empiezo?**

---

## Opción A: Quiero Solo Entender Primero

Si quieres **aprender primero, construir después**:

### Lectura Recomendada (1-2 horas):

1. **CONCEPTOS_VISUALES.md** (Gráficos y diagramas)
   - Cómo funciona un microkernel
   - Scheduling explicado
   - IPC visualizado
   - Memory protection
   - Capability system

2. **Luego mira videos (YouTube):**
   - "Operating Systems Crash Course" - Crash Course (14 min)
   - "How CPU Scheduling Works" - Computility (10 min)
   - "Virtual Memory Explained" - Ben Eater (15 min)

3. **Luego continúa:**
   - Vas a OPCIÓN B

---

## Opción B: Quiero Construir Ahora Mismo

Si quieres **construir YA**:

### Paso 1: Instalar Herramientas (10 minutos)

Abre terminal y copia esto:

**Para Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install -y build-essential nasm qemu-system-x86 gdb git vim
```

**Para macOS:**
```bash
brew install nasm qemu
```

Verifica:
```bash
nasm --version
gcc --version
qemu-system-x86_64 --version
```

Si ves números de versión: ✅ Listo

---

### Paso 2: Crear Carpeta de Trabajo (2 minutos)

```bash
mkdir -p ~/microos
cd ~/microos
```

---

### Paso 3: Descargar Archivos (2 minutos)

Descarga de los outputs estos archivos:
- `simple_boot.asm` → ~/microos/simple_boot.asm
- `build_and_run.sh` → ~/microos/build_and_run.sh

Luego hazlo ejecutable:
```bash
chmod +x build_and_run.sh
```

---

### Paso 4: Ejecutar (1 minuto)

```bash
./build_and_run.sh
```

**¿Qué pasa?**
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

Deberías ver una **pantalla negra** con **"Booted!" en blanco** arriba.

**¡FELICIDADES!** Acabas de compilar y ejecutar tu primer kernel. 🎉

---

### Paso 5: Entender Qué Pasó (5 minutos)

Abre `simple_boot.asm` y lee los comentarios.

**Resumen:**
```
1. Compilador (nasm):
   simple_boot.asm → código máquina → simple_boot.o
   
2. Linker (ld):
   simple_boot.o → ejecutable → kernel.elf
   
3. Emulador (qemu):
   kernel.elf → simula CPU x86_64
   
4. Resultado:
   CPU ejecuta código del kernel
   Kernel escribe "Booted!" en pantalla (dirección 0xB8000)
   Kernel se duerme (hlt instruction)
```

---

## 🎓 Ahora Qué?

### Opción 1: Aprender Más (Recomendado)

Sigue esta secuencia:

1. **Lee CONCEPTOS_VISUALES.md completamente**
   - 30 minutos
   - Entiende cada diagrama
   - Apunta preguntas

2. **Lee microos_spec.md (Secciones 1-5)**
   - 1 hora
   - Sections: Boot, Memory, Processes, Scheduling, IPC
   - Salta lo difícil por ahora

3. **Mira tu primer kernel corriendo**
   - Ejecuta `./build_and_run.sh` de nuevo
   - Ahora sabes qué está pasando adentro
   - ¡Awesome!

4. **Haz una modificación pequeña:**
   - Abre simple_boot.asm
   - Cambia "Booted!" a "Hello OS!"
   - Ejecuta `./build_and_run.sh` de nuevo
   - Ves el cambio en pantalla
   - ¡Ahora ERES un kernel hacker!

---

### Opción 2: Saltar a Construcción

Si ya entiendes bien:

**Lee: DEVELOPMENT_PLAN.md (Fase 1)**

Ahora construye:

```
FASE 1: Boot + Memory Management
├── Semana 1: Bootloader funcional ✓ (ya lo hiciste!)
├── Semana 2: Heap allocator (kmalloc/kfree)
├── Semana 3: IDT y exception handling
└── Semana 4: Completar fase 1
```

**Luego continúa con Fase 2: Scheduler**

---

## 📚 Recursos Totales que Tienes

```
ESPECIFICACIONES:
├── microos_spec.md          (Técnico, 13 secciones)
├── microos_structure.md     (Estructura proyecto)
└── DEVELOPMENT_PLAN.md      (Roadmap 8 fases)

GUÍAS PASO A PASO:
├── GUIA_PASO_1.md           (Este es el primero)
├── CONCEPTOS_VISUALES.md    (Gráficos + diagramas)
└── README files de cada fase

CÓDIGO INICIAL:
├── simple_boot.asm          (Bootloader mínimo) ✓
├── boot.asm                 (Bootloader completo)
├── kernel.h                 (Headers del kernel)
├── scheduler.c              (Scheduling)
├── ipc.c                    (Inter-process comm)
└── build_and_run.sh         (Script compilación) ✓
```

---

## ❓ FAQ: Preguntas Frecuentes

### P: "No soy programador, ¿puedo hacerlo?"
**R:** Sí. Este proyecto es para aprender. Los comentarios explican todo.

### P: "¿Cuánto tiempo me toma?"
**R:** 
- Entender conceptos: 2-3 horas
- Compilar primer kernel: 20 minutos (ya hecho!)
- Construir completo: 5-6 meses (dedicación semanal)

### P: "¿Necesito una computadora especial?"
**R:** No. Cualquier laptop con Linux/Mac/Windows(WSL) funciona.

### P: "¿Se va a romper mi computadora?"
**R:** No. QEMU es un emulador. Tu computadora no está en riesgo.

### P: "¿Puedo usar Windows?"
**R:** Sí, con WSL2 (Windows Subsystem for Linux).
```bash
wsl --install
wsl
# Ahora tienes terminal Linux en Windows
```

### P: "¿Cuáles son los próximos pasos?"
**R:** 
1. Ejecuta simple_boot.asm ✓
2. Entiende qué pasó (CONCEPTOS_VISUALES)
3. Modifica "Booted!" a otro texto
4. Lee DEVELOPMENT_PLAN Fase 1
5. Agrega heap allocator (kmalloc)

---

## 🎯 PLAN DE HOJA DE RUTA REALISTA

```
SEMANA 1:
└─ ✓ Entender conceptos
└─ ✓ Instalar herramientas
└─ ✓ Bootear kernel simple
└─ Modificar código pequeño

SEMANA 2:
└─ Agregar heap allocator (kmalloc/kfree)
└─ Imprimir desde código C (no solo ASM)
└─ Crear tabla de procesos

SEMANA 3:
└─ Implementar scheduler básico
└─ Context switch manual (assembly)
└─ Ejecutar 2 procesos alternándose

SEMANA 4:
└─ IPC simple (message queue)
└─ Crear PCB (Process Control Block)
└─ Comunicación entre procesos

DESPUÉS:
└─ Memory management (paging)
└─ Exception handling
└─ Device drivers
└─ Filesystem
└─ Shell interactivo
```

---

## ✅ Checklist AHORA MISMO

Haz esto en los próximos 20 minutos:

- [ ] Instalar herramientas (nasm, gcc, qemu)
- [ ] Crear carpeta ~/microos
- [ ] Descargar simple_boot.asm y build_and_run.sh
- [ ] Ejecutar `./build_and_run.sh`
- [ ] Ver "Booted!" en pantalla
- [ ] Presionar Ctrl+A luego X para salir
- [ ] Leer CONCEPTOS_VISUALES.md
- [ ] Modificar "Booted!" a "Hello OS!"
- [ ] Ejecutar de nuevo
- [ ] Ver el cambio en pantalla

**LISTO:** Ya construiste tu primer kernel. ¡Eres desarrollador de sistemas!

---

## 🤝 Cómo Continuar

**Si entendiste bien:**
- Continúa a FASE 1 del DEVELOPMENT_PLAN

**Si algo está confuso:**
- Pregunta en los comentarios del código
- Vuelve a leer CONCEPTOS_VISUALES
- Experimenta modificando simple_boot.asm

**Si quieres ir más rápido:**
- Los archivos kernel.h, scheduler.c, ipc.c están listos
- Puedes usarlos como referencia
- Sigue el DEVELOPMENT_PLAN paso a paso

---

## 🎓 Resumen Final

Hoy aprendiste:
✓ Qué es un microkernel
✓ Cómo funciona scheduling
✓ Qué es IPC
✓ Cómo funciona paging
✓ Compilar y ejecutar código assembly en una CPU virtual

Mañana vas a:
→ Agregar más funcionalidad
→ Escribir código C
→ Crear procesos reales
→ Hacer IPC
→ Construir un sistema operativo

**¡Bienvenido al mundo de los sistemas operativos!** 🚀

---

**¿Listo para empezar?**

Ejecuta esto:
```bash
mkdir -p ~/microos && cd ~/microos
# (Descarga los archivos)
./build_and_run.sh
```

¡Nos vemos en el código! 😊

