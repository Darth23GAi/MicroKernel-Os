# ❓ PREGUNTAS FRECUENTES - Para Aficionados

---

## Sección 1: Lo Básico

### P: "¿Qué es exactamente un kernel?"
**R:** Un kernel es el **corazón del sistema operativo**. Es el software que:
- Decide qué programa corre en cada momento
- Controla el acceso a memoria
- Arbitra acceso a hardware (disco, red, etc.)
- Maneja interrupciones (cuando algo sucede)

**Analogía:** Si tu computadora es una casa, el kernel es el dueño que decide:
- Quién duerme en cada habitación
- Quién usa el baño
- Quién puede usar la cocina
- Cuándo llega y se va cada persona

---

### P: "¿Qué es un microkernel vs. macrokernel?"
**R:** **Dos formas diferentes de organizar:**

**Macrokernel (Linux, Windows):**
- El kernel hace TODO (archivos, red, dispositivos)
- Si algo falla = todo se cae
- Más rápido pero menos seguro
- Como si el dueño de la casa hiciera todo personalmente

**Microkernel (nuestro proyecto):**
- El kernel hace LO MÍNIMO (solo arbitrar)
- Servicios separados para archivos, red, etc.
- Si un servicio falla = solo se reinicia ése
- Más lento pero más seguro y flexible
- Como si el dueño solo tuviera reglas, servicios separados

---

### P: "¿Por qué hacemos un microkernel si es más lento?"
**R:** Porque:
1. **Para aprender** → Es más simple de entender
2. **Para seguridad** → Aisla mejor los problemas
3. **Para educación** → El código es más limpio
4. **Para futuro** → Es el paradigma del mañana (Fuchsia, QNX)

---

### P: "¿Qué es x86_64?"
**R:** Es la **arquitectura del procesador**. Significa:
- x86 = familia de procesadores Intel/AMD
- 64 = pueden manejar números de 64 bits (más potencia)
- Es lo que usan laptops, desktops, servidores

Otras arquitecturas: ARM (celulares), RISC-V (futuro), PowerPC

---

### P: "¿Necesito saber C o Assembly?"
**R:** No, pero te enseñaremos:
- **Assembly:** Lenguaje más primitivo, instrucciones básicas
- **C:** Lenguaje más amigable, la mayoría del kernel

No necesitas experiencia previa. Los comentarios explican todo.

---

## Sección 2: El Proyecto

### P: "¿Cuánto código tengo que escribir?"
**R:** Por fases:
```
Fase 1 (Boot):          ~500 líneas (assembly + C)
Fase 2 (Scheduler):     ~1000 líneas (C)
Fase 3 (IPC):           ~1000 líneas (C)
Fase 4 (Hardware):      ~800 líneas (C)
Fase 5 (Filesystem):    ~1500 líneas (C)
Fase 6 (Userland):      ~2000 líneas (C)
Fase 7 (Security):      ~500 líneas (C)
────────────────────────────────
TOTAL:                  ~7300 líneas
```

**Comparación:**
- Google Chrome: 30 millones líneas
- Linux kernel: 20 millones líneas
- Nuestro kernel: 7,300 líneas ← MINI!

Perfecto para aprender.

---

### P: "¿De verdad puedo completarlo en 5-6 meses?"
**R:** Sí, si dedicas:
- 10-15 horas/semana
- Siguiendo el plan paso a paso
- Sin saltarte fases

Si solo tienes 5 horas/semana: 10-12 meses

Si tienes equipo de 3 personas: 2-3 meses

---

### P: "¿Qué necesito para hacer esto?"
**R:**

**Hardware:**
- Laptop/PC (cualquiera, incluso vieja)
- 4GB RAM mínimo
- 10GB disco disponible

**Software:**
```bash
nasm          → Compilador de assembly
gcc           → Compilador de C
ld            → Linker
qemu          → Emulador de CPU
gdb           → Debugger
git           → Control de versiones
```

Todo es **gratis y open source**.

---

### P: "¿Mi computadora está en riesgo?"
**R:** **No.** QEMU es un **emulador**, no executa en tu CPU real:
```
Tu computadora → QEMU (emulador) → Virtual CPU
                                 └─ Sandbox
                                    Seguro
                                    Aislado
```

Es como jugar a un videojuego. Tu sistema operativo real no se afecta.

---

## Sección 3: Entender Conceptos

### P: "¿Qué es un proceso?"
**R:** Un **proceso** es un programa ejecutándose.

**Diferencia:**
- **Programa** = Archivo en disco (ej: /usr/bin/firefox)
- **Proceso** = Programa en ejecución (ej: Firefox abierto)

**Analogía:** 
- Receta = Programa (está escrita en un papel)
- Cocinero cocinando = Proceso (está haciendo algo)

**Características:**
- Cada proceso tiene su propia memoria
- Cada proceso tiene su propio PID (Process ID)
- Varios procesos pueden ejecutarse del mismo programa

---

### P: "¿Qué es context switch?"
**R:** Es cambiar de proceso en CPU.

**Analogía:** 
Tienes a 3 chefs en 1 horno:
```
4ms: Chef A cocina
4ms: Chef B cocina  
4ms: Chef C cocina
4ms: Chef A cocina (nuevamente)
(repite)
```

Parece que cocinan simultáneamente, pero en realidad se turnan.

**Lo que sucede:**
```
1. Guardar todo lo que Chef A estaba haciendo
2. Darle horno a Chef B
3. Chef B continúa donde dejó
4. Repetir
```

**En CPU:**
```
1. Guardar registros de Proceso A
2. Cambiar tabla de traducción (dirección virtual → física)
3. Cargar registros de Proceso B
4. Ejecutar Proceso B
```

---

### P: "¿Qué es scheduling?"
**R:** Es **decidir quién ejecuta cuándo**.

Problema: Solo 1 CPU pero N programas

Solución: CPU rota entre programas rápidamente

**Algoritmos:**
- **Round-Robin:** Todos iguales
- **CFS (nuestro):** Todos equitativos basado en vruntime
- **Priority-based:** Algunos más importante que otros

---

### P: "¿Qué es IPC (Inter-Process Communication)?"
**R:** Es cómo **procesos se hablan entre sí**.

**Analógía:**
```
Sin IPC (MALO):
  Firefox: "Necesito leer /home/file.txt"
  Firefox: [Agarra disco directamente]
  ¿Qué si lee datos de Chrome? ← PROBLEMA

Con IPC (BUENO):
  Firefox: "Filesystem server, dame /home/file.txt"
  Firefox: [Espera respuesta]
  Filesystem server: [Lee disco]
  Filesystem server: "Aquí está"
  Firefox: [Continúa]
  ← SEGURO
```

**Ventajas:**
- Firefox nunca toca disco
- Filesystem server arbitra
- Si Filesystem server falla, Firefox puede reiniciarlo
- Control fino de acceso

---

### P: "¿Qué es memory protection / paging?"
**R:** Es mantener procesos **completamente separados en memoria**.

**Sin memory protection (MALO):**
```
RAM:
[0x1000] Firefox: 0x42
[0x1008] Firefox: 0xFF
[0x1010] Chrome: 0x99  ← Firefox puede leer!
[0x1018] Chrome: 0xAA  ← Firefox puede modificar!
```

Firefox puede leer/modificar datos de Chrome. ¡Catastrofe!

**Con memory protection (BUENO):**
```
Virtual Address Space de Firefox:
0x1000 virtual → 0xA000 física (su RAM)
0x1008 virtual → 0xA008 física (su RAM)

Virtual Address Space de Chrome:
0x1000 virtual → 0xB000 física (su RAM, diferente)
0x1008 virtual → 0xB008 física (su RAM, diferente)

¡Misma dirección virtual, RAM diferente!
```

**Implementación:** MMU (Memory Management Unit) traduce:
```
Proceso pide: [dirección virtual]
    ↓
MMU: "En la tabla de este proceso... dirección virtual = física X"
    ↓
RAM[X]

Firefox no puede ver la tabla de Chrome.
Intento de acceso no autorizado = Page Fault = Proceso muere
```

---

### P: "¿Qué es capability system?"
**R:** Es un **sistema de permisos muy fino**.

**Analogía: Sistema de invitaciones a una fiesta**

```
TRADICIONAL (Linux):
- Firefox tiene permiso de: LEER ARCHIVOS
- Pero qué archivos? Todos bajo /home
- ¿Y si Firefox es malicioso?
- Puede leer /home/user/.ssh/id_rsa ← PROBLEMA

CAPABILITY (Nuestro):
- Firefox tiene capacidad: SEND_TO(filesystem_server)
- Firefox tiene capacidad: RECV_FROM(filesystem_server)
- Firefox NO tiene: MAP_IRQ(cualquier_irq)
- Firefox NO tiene: ACCESS_DEVICE(disk)

Si Firefox intenta hacer algo sin capacidad:
  Kernel: "¿Tienes capacidad?"
  Firefox: "No..."
  Kernel: "RECHAZADO"
```

---

## Sección 4: Técnica

### P: "¿Qué es assembly?"
**R:** Es el lenguaje **más cercano al hardware**.

Cada instrucción hace UNA cosa:
```asm
mov rax, 5          ; Poner 5 en registro rax
mov rbx, 3          ; Poner 3 en registro rbx
add rax, rbx        ; Sumar rbx a rax (resultado: 8)
mov [0x1000], rax   ; Guardar resultado en dirección 0x1000
```

**vs. C:**
```c
int a = 5;
int b = 3;
int c = a + b;
memory[0x1000] = c;
```

El compilador convierte C a assembly automáticamente.

**Por qué necesitamos assembly:**
- Boot del CPU es muy básico
- Necesitamos instrucciones específicas (cambiar registros de CPU)
- C no puede hacer eso

---

### P: "¿Qué es GDT / IDT / CR3?"
**R:** Tablas de configuración de la CPU:

**GDT (Global Descriptor Table):**
- Define qué es kernel vs. user code
- Define protección de memoria
- Define segmentos de código/datos

**IDT (Interrupt Descriptor Table):**
- Cuando algo sucede (interrupción), ¿qué ejecutamos?
- IRQ del teclado → ir a handler_keyboard
- Divide by zero → ir a fault_divide_error

**CR3:**
- Registro que apunta a tabla de paginación
- Cuando cambias CR3 = cambias proceso
- Cada proceso tiene su CR3 diferente

---

### P: "¿Qué es syscall?"
**R:** Es cómo un **proceso pide favores al kernel**.

**Analogía:** Sistema de tickets de ayuda

```
Proceso: "Kernel, necesito leer archivo /home/file.txt"
         (invoca syscall SYS_OPEN)
         ↓
Kernel: "OK, validando...
         ¿Eres proceso válido? SÍ
         ¿Tienes permiso? SÍ
         Abriendo archivo..."
         ↓
Kernel: "Aquí está el file descriptor 5"
         ↓
Proceso: "Gracias, ahora puedo leer con fd=5"
```

**Por qué syscall:**
- Procesos corren en Ring 3 (no privilegiado)
- Kernel corre en Ring 0 (privilegiado)
- Acceso a hardware requiere Ring 0
- Syscall = puente seguro entre rings

---

## Sección 5: Problemas y Soluciones

### P: "¿Qué pasa si dos procesos quieren acceder al disco simultáneamente?"
**R:** El kernel **arbitra** el acceso:

```
Proceso A: "Quiero leer sector 0x1000"
Proceso B: "Quiero leer sector 0x2000"

Kernel:
  1. Pone A en cola
  2. Pone B en cola
  3. Ejecuta A primero
  4. Espera a que A termine
  5. Ejecuta B
  
O usa filesystem server:
  Ambos hablan al filesystem server
  Filesystem server arbitra orden
```

---

### P: "¿Qué pasa si un proceso intenta leer RAM de otro?"
**R:** **Page Fault:**

```
Proceso A intenta: mov rax, [0xB000]
                   (dirección en tabla de B)

MMU revisa: "¿0xB000 está en tabla de A?"
            "No"
            
Interruption: PAGE FAULT
             ↓
Kernel:  "A, no tienes acceso a eso"
         "Matando proceso A"
         
Proceso B: Sigue tranquilo
```

---

### P: "¿Qué pasa si un proceso entra en bucle infinito?"
**R:** El scheduler lo **expulsa**:

```
Proceso A: for(;;) {} ← Bucle infinito

4ms después:
Scheduler: "Fin del time slice de A, siguiente"
Cambia a Proceso B
Proceso B ejecuta

4ms después:
Cambia a Proceso C

Proceso A vuelve a ejecutar en 12ms más
Sigue en bucle, pero otros procesos sí avanzan
```

---

### P: "¿Y si el kernel mismo tiene bug?"
**R:** El kernel **crashea** todo (BSOD en Windows, Kernel Panic en Linux)

**Por eso es crucial:**
- Código kernel es crítico
- Debe ser muy testado
- Debe tener validaciones

---

## Sección 6: Motivación

### P: "¿Por qué haría esto si ya existen Linux, Windows, etc.?"
**R:** Porque:

1. **Aprender:** Entiendes cómo funciona tu computadora
2. **Interesante:** Es uno de los problemas más desafiantes en CS
3. **Carrera:** Kernel developers ganan muy bien
4. **Orgullo:** ¡Construiste un SO de 0!
5. **Contribuir:** Con conocimiento puedes mejorar sistemas existentes

---

### P: "¿Hay otros proyectos similares?"
**R:** Sí:

- **OSDev.org:** Comunidad de OS developers
- **OS67:** Proyecto educativo mínimo
- **xv6:** MIT teaching kernel
- **MINIX:** Microkernel académico
- **Zircon:** Google's Fuchsia kernel (moderno)

Todos empezaron como hobbyists como tú.

---

### P: "¿Qué sigue después de terminar?"
**R:**

1. **Mejoras:**
   - Virtual filesystem (soportar múltiples FS)
   - Drivers de dispositivos reales
   - Networking real
   - Graphics
   - Multi-core

2. **Carrera:**
   - Job en kernel development
   - Contribuir a Linux
   - Trabajar en sistemas embebidos
   - Investigación en sistemas

3. **Comunidad:**
   - Publicar tu kernel
   - Enseñar a otros
   - Comunidad open source

---

## Sección 7: Empezar YA

### P: "¿Qué hago en los próximos 30 minutos?"
**R:**

1. **(5 min) Instala herramientas:**
```bash
sudo apt install build-essential nasm qemu-system-x86
```

2. **(10 min) Descarga archivos:**
   - simple_boot.asm
   - build_and_run.sh

3. **(5 min) Ejecuta:**
```bash
./build_and_run.sh
```

4. **(10 min) Celebra:**
   Ver "Booted!" en pantalla = ¡LO LOGRASTE!

---

### P: "¿Cómo sigo progresando?"
**R:**

**Semana 1:** Entender y bootear
- Lee CONCEPTOS_VISUALES
- Ejecuta simple_boot.asm
- Modifica el código

**Semana 2:** Agregar funcionalidad
- Lee microos_spec (Secciones 1-5)
- Agrega heap allocator
- Usa código C

**Semana 3+:** Sigue DEVELOPMENT_PLAN
- Fase por fase
- Test cada etapa
- Documenta progreso

---

## Conclusión

**Eres un aficionado a tecnología que quiere aprender cómo funcionan las cosas.**

Este proyecto te enseña exactamente eso: **Cómo funciona realmente una computadora.**

No necesitas ser ingeniero. Solo curiosidad.

**¿Listo?**

```bash
mkdir ~/microos && cd ~/microos
# Descarga los archivos
./build_and_run.sh
```

¡Bienvenido al futuro! 🚀

