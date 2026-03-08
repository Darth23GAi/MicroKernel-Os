# MicroOS: Plan de Desarrollo Detallado

## Objetivo Final
**Microkernel educativo x86_64 que bootea, crea procesos, hace IPC seguro y ejecuta aplicaciones.**

Performance target: Context switch < 10 µs, IPC < 20 µs  
Seguridad: Memory isolation + Privilege separation + Capability-based security

---

## FASE 1: Bootloader y Kernel Base (3-4 semanas)

### Hito 1.1: Boot Funcional
**Objetivo:** QEMU printea "Kernel booted!"

```
Tareas:
□ Escribir bootloader.asm (load en 1MB)
  ├─ Multiboot header (GRUB compatible)
  ├─ Switch a modo protegido
  ├─ Habilitar PAE + paging
  └─ Jump a 64-bit
  
□ Escribir boot.asm (64-bit entry)
  ├─ Configurar GDT 64-bit
  ├─ Configurar IDT (mínimo)
  ├─ Establecer pila del kernel
  └─ Llamar kernel_main()

□ Escribir kernel.c main()
  ├─ Early serial init
  ├─ Printear "Kernel booted!"
  └─ Halt

Validación:
  qemu-system-x86_64 -kernel kernel.elf -serial stdio
  → Ver "Kernel booted!"
  
Tiempo estimado: 1 semana

Test para pasar:
  boot_test_1: "Kernel starts"
```

---

### Hito 1.2: Memory Management
**Objetivo:** kmalloc/kfree funcional

```
Tareas:
□ Implementar simple heap allocator
  ├─ Bump allocator para fase inicial
  ├─ Next-fit para fragmentation reducida
  └─ Validación de magia (0xDEADBEEF)

□ Escribir memory.c
  ├─ kmalloc(size)
  ├─ kfree(ptr)
  ├─ Kernel panic si corrupción detectada
  └─ Logging de allocations (debug)

□ Escribir kernel logging
  ├─ Ring buffer (sin malloc)
  ├─ kprintf() implementado
  └─ Early printeo a serial

Validación:
  - Allocar 10 bloques
  - Liberar en orden aleatorio
  - Verificar integridad de heap
  
Tiempo estimado: 1 semana

Test para pasar:
  memory_test_1: "Allocations work"
  memory_test_2: "Free works"
  memory_test_3: "Corruption detected"
```

---

### Hito 1.3: IDT y Exception Handling
**Objetivo:** Manejo de excepciones básico

```
Tareas:
□ Escribir IDT setup
  ├─ GDT con Task State Segment (TSS)
  ├─ IDT con 32 entradas para excepciones
  ├─ Stack de kernel para interrupts
  └─ lgdt, lidt instructions

□ Escribir exception handlers (assembly)
  ├─ Dividir por cero
  ├─ General Protection Fault (GPF)
  ├─ Page Fault
  ├─ Breakpoint
  └─ Stack overflow detection

□ Escribir exception.c
  ├─ handle_exception(exception_num, error_code)
  ├─ Kernel panic para faults fatales
  ├─ Logging de contexto
  └─ Debug register dump

Validación:
  - Trigger divide by zero → Kernel panic con contexto
  - Trigger GPF → Error handler
  - Intentar acceso inválido → Page fault
  
Tiempo estimado: 1 semana

Test para pasar:
  exception_test_1: "Divide by zero handled"
  exception_test_2: "General protection fault handled"
```

---

## FASE 2: Process Management & Scheduler (3-4 semanas)

### Hito 2.1: Process Control Blocks
**Objetivo:** Crear y destruir procesos

```
Tareas:
□ Definir ProcessControlBlock structure
  ├─ PID, PPID, state, priority
  ├─ RegisterContext (16 registros)
  ├─ Page table (PML4)
  ├─ Kernel stack
  └─ Message queue

□ Implementar add_process()
  ├─ Allocate PID
  ├─ Allocate PCB
  ├─ Create address space (PML4)
  ├─ Setup initial stack
  └─ Add to process_table[]

□ Implementar remove_process()
  ├─ Free PCB
  ├─ Free address space
  ├─ Free kernel stack
  └─ Update process_table[]

Validación:
  - Crear 5 procesos
  - Verificar PID únicos
  - Destruir procesos
  
Tiempo estimado: 1 semana

Test para pasar:
  process_test_1: "Create process"
  process_test_2: "Process table integrity"
  process_test_3: "Process destruction"
```

---

### Hito 2.2: Completely Fair Scheduler
**Objetivo:** Cambiar entre procesos

```
Tareas:
□ Implementar CFS
  ├─ vruntime per process
  ├─ Encontrar proceso con menor vruntime
  ├─ Actualizar vruntime en context switch
  └─ time_quantum basado en prioridad

□ Escribir context_switch.asm
  ├─ Guardar contexto (16 registros + RFLAGS)
  ├─ Restaurar registros
  ├─ Cambiar PML4 (MMU context)
  ├─ Saltar a RIP destino
  └─ Tiempo total < 100 ciclos

□ Escribir scheduler.c
  ├─ scheduler_init()
  ├─ schedule_next()
  ├─ current_process()
  └─ scheduler_stats() (debug)

Validación:
  - 3 procesos con vruntime = 0
  - Correr scheduler 100 veces
  - Verificar equidad (todos tienen similar vruntime)
  
Tiempo estimado: 2 semanas

Test para pasar:
  scheduler_test_1: "Process execution order"
  scheduler_test_2: "Fair CPU time distribution"
  scheduler_test_3: "Context switch < 10µs"
```

---

### Hito 2.3: Memory Isolation (Paging)
**Objetivo:** Cada proceso en su address space

```
Tareas:
□ Virtual memory setup
  ├─ Crear PML4 per process
  ├─ Mapear kernel en todas
  ├─ Mapear código del proceso
  ├─ Mapear heap del proceso
  └─ Stack del proceso

□ Escribir paging.c
  ├─ create_address_space()
  ├─ map_page(vaddr, paddr, user, write)
  ├─ unmap_page(vaddr)
  ├─ Invalidar TLB (invlpg)
  └─ Page fault handler

□ Stack overflow detection
  ├─ Guard page al final del stack
  ├─ Desmapear guard page
  ├─ Page fault → Panic
  └─ Prevent stack overflow exploits

Validación:
  - Proceso 1 escribe en su espacio
  - Proceso 2 no ve los datos
  - Intentar acceso fuera = Page fault
  
Tiempo estimado: 2 semanas

Test para pasar:
  paging_test_1: "Address space isolation"
  paging_test_2: "Stack guard page"
  paging_test_3: "Page fault handling"
```

---

## FASE 3: Inter-Process Communication (2-3 semanas)

### Hito 3.1: Message Queue IPC
**Objetivo:** Procesos se comunican

```
Tareas:
□ Message structure
  ├─ sender (validado por kernel)
  ├─ msg_id, op_code
  ├─ payload (data[256])
  ├─ flags (SYNC, ASYNC, REPLY_REQUIRED)
  └─ Validación en kernel

□ Implementar send_message()
  ├─ Validar destino PID
  ├─ Verificar capacidad
  ├─ Copiar message a kernel
  ├─ Enqueue en receptor
  ├─ Despertar receptor si bloqueado
  └─ Logging

□ Implementar recv_message()
  ├─ Dequeue de propia queue
  ├─ Si vacía: bloquear (PROC_BLOCKED_IPC)
  ├─ Scheduler switchea procesos
  ├─ Regresar cuando llegue mensaje
  └─ Retornar mensaje

□ Implementar ipc.c
  ├─ Queue management
  ├─ Atomic operations
  ├─ Timeout para deadlock prevention
  └─ Debug stats

Validación:
  - ProcA envía "Hello" a ProcB
  - ProcB recibe
  - ProcB envía respuesta
  - ProcA recibe respuesta
  
Tiempo estimado: 1.5 semanas

Test para pasar:
  ipc_test_1: "Send and receive"
  ipc_test_2: "Blocking on receive"
  ipc_test_3: "IPC latency < 20µs"
```

---

### Hito 3.2: Capability System
**Objetivo:** Control de acceso a IPC

```
Tareas:
□ Capability representation
  ├─ Array per process
  ├─ Cada capacidad = "puedo enviar a PID X"
  ├─ MAX_CAPABILITIES = 16
  └─ Validación en kernel

□ Implementar grant_capability()
  ├─ grant_capability(from, to)
  ├─ Agregar capacidad a array
  ├─ Logging
  └─ Error si tabla llena

□ Implementar has_capability()
  ├─ Check si from puede enviar a to
  ├─ Kernel (PID=0) siempre puede
  ├─ Otros: buscar en array
  └─ Retornar 1/0

Validación:
  - A no tiene capacidad → send falla
  - Grant capacidad A→B
  - A envía a B → éxito
  - A intenta enviar a C → falla
  
Tiempo estimado: 1 semana

Test para pasar:
  capability_test_1: "Capability denied by default"
  capability_test_2: "Grant capability works"
  capability_test_3: "Revoke capability (edge case)"
```

---

## FASE 4: Hardware Abstraction (2-3 semanas)

### Hito 4.1: Serial Driver
**Objetivo:** Comunicación confiable

```
Tareas:
□ Serial (16550 UART) initialization
  ├─ Detectar puerto (COM1 = 0x3F8)
  ├─ Configurar baud rate (115200)
  ├─ Habilitar FIFO
  ├─ Configurar control lines
  └─ Test transmisión

□ Escribir serial.c
  ├─ serial_init()
  ├─ serial_write(char)
  ├─ serial_read() → char
  ├─ Buffer circular para recepción
  └─ Error handling

□ Interrupt handling para serial
  ├─ IRQ 4 (COM1)
  ├─ Handler lee datos
  ├─ Enqueue en buffer
  └─ Notificar a getty

Validación:
  - QEMU con -serial stdio
  - Escribir desde kernel
  - Leer input desde consola
  - Manejo de overrun
  
Tiempo estimado: 1.5 semanas

Test para pasar:
  serial_test_1: "Write to serial"
  serial_test_2: "Read from serial"
  serial_test_3: "IRQ handling"
```

---

### Hito 4.2: PIC & Timer
**Objetivo:** Manejo de interrupts y tiempo

```
Tareas:
□ 8259 Programmable Interrupt Controller
  ├─ Inicializar master + slave
  ├─ Configurar vector offsets
  ├─ Enmascarar interrupts
  ├─ Sending EOI (End Of Interrupt)
  └─ IRQ redirection

□ System timer (PIT o APIC)
  ├─ Configurar para 1000 Hz (1ms ticks)
  ├─ IRQ 0 handler
  ├─ Increment kernel tick counter
  ├─ Trigger scheduler cada N ticks
  └─ Timeout handling para procesos

□ Escribir pic.c y timer.c
  ├─ pic_init()
  ├─ pic_eoi()
  ├─ timer_init()
  ├─ get_ticks()
  └─ sleep_ms(ms)

Validación:
  - Timer count incrementa
  - Scheduler corre cada 10ms
  - Procesos ven tiempo avanzar
  
Tiempo estimado: 1 semana

Test para pasar:
  timer_test_1: "Timer increments"
  timer_test_2: "Scheduler periodic"
  timer_test_3: "IRQ timing accuracy"
```

---

## FASE 5: Filesystem Abstraction (3-4 semanas)

### Hito 5.1: VFS Layer
**Objetivo:** Kernel no conoce ext4, FAT, etc.

```
Tareas:
□ VFS abstraction layer
  ├─ Abstract file operations
  ├─ open, read, write, close
  ├─ mkdir, rmdir, unlink
  ├─ readdir
  └─ Delegation al filesystem server

□ Escribir vfs.h
  ├─ filesystem_ops_t struct
  ├─ vfs_open(), vfs_read(), etc
  ├─ Registration mechanism
  └─ Message to filesystem server

□ System calls para FS
  ├─ SYS_OPEN
  ├─ SYS_READ
  ├─ SYS_WRITE
  ├─ SYS_CLOSE
  └─ Routing a filesystem server

Validación:
  - Aplicación abre "/test.txt"
  - Kernel enruta a FS server
  - FS server responde con fd
  - Lectura funciona
  
Tiempo estimado: 2 semanas

Test para pasar:
  vfs_test_1: "File open"
  vfs_test_2: "File read/write"
  vfs_test_3: "Directory operations"
```

---

### Hito 5.2: Filesystem Server (Minimal)
**Objetivo:** Servicio que lee/escribe discos

```
Tareas:
□ Ext4 minimal reader
  ├─ Read superblock
  ├─ Navigate inode tables
  ├─ Read file blocks
  ├─ NO escritura (read-only)
  └─ Error handling

□ Escribir fs_server.c
  ├─ Main loop
  ├─ Recibir IPC messages (SYS_OPEN, etc)
  ├─ Procesar requests
  ├─ Enviar respuestas
  └─ Logging

□ Protocol
  ├─ Message formato para FS
  ├─ Error codes
  ├─ File handles
  └─ Metadata replies

Validación:
  - Cargar ramdisk con archivos
  - FS server lee
  - Aplicación obtiene contenido
  
Tiempo estimado: 2 semanas

Test para pasar:
  fsserver_test_1: "Read existing file"
  fsserver_test_2: "File not found"
  fsserver_test_3: "Directory listing"
```

---

## FASE 6: User Space & Init (2-3 semanas)

### Hito 6.1: Libc Minimal
**Objetivo:** Aplicaciones pueden usar estándar

```
Tareas:
□ libc headers
  ├─ stdio.h → printf()
  ├─ stdlib.h → malloc(), free()
  ├─ string.h → strcpy(), etc
  ├─ unistd.h → syscalls
  └─ errno

□ Implementar funciones clave
  ├─ malloc/free (wrapper a kmalloc)
  ├─ printf/sprintf
  ├─ strcpy, strlen, strcmp
  ├─ memcpy, memset
  ├─ strtok, atoi
  └─ Syscall wrappers

□ Syscall ABI
  ├─ send_message()
  ├─ recv_message()
  ├─ open(), read(), write(), close()
  ├─ spawn_process()
  └─ exit()

Validación:
  - Aplicación llama printf()
  - Output aparece en serial
  - malloc/free funcionan
  
Tiempo estimado: 1 semana

Test para pasar:
  libc_test_1: "malloc/free"
  libc_test_2: "printf"
  libc_test_3: "String functions"
```

---

### Hito 6.2: Init Process y Shell
**Objetivo:** Sistema operativo funcional

```
Tareas:
□ Init process (PID=1)
  ├─ Creado por kernel
  ├─ Spawn getty en serial
  ├─ Spawn filesystem server
  ├─ Respawn si mueren
  ├─ Signal handling
  └─ Graceful shutdown

□ Shell simple
  ├─ Prompt "$ "
  ├─ Parse comandos
  ├─ Spawn procesos
  ├─ Esperar a que terminen
  ├─ Builtins: cd, exit, help
  └─ History (opcional)

□ Basic utils
  ├─ echo
  ├─ cat
  ├─ ls
  ├─ pwd
  ├─ whoami
  └─ help

Validación:
  - Boot hasta prompt "$"
  - "$ echo hello"
  - "$ ls"
  - "$ cat /etc/hostname"
  - "$ exit"
  
Tiempo estimado: 2 semanas

Test para pasar:
  integration_test_1: "Boot to shell"
  integration_test_2: "Command execution"
  integration_test_3: "Application exit"
```

---

## FASE 7: Security Hardening (2-3 semanas)

### Hito 7.1: Stack Canaries & NX
**Objetivo:** Protección contra buffer overflow

```
Tareas:
□ Stack canaries
  ├─ Random canary per function
  ├─ Guardar antes return address
  ├─ Verificar antes de return
  ├─ Panic si corrupted
  └─ Compiler flags: -fstack-protector

□ NX Bit (No-eXecute)
  ├─ Marcar stack como NX
  ├─ Marcar heap como NX
  ├─ Activar CR4.PAE
  ├─ Page faults en intento de ejecución
  └─ Panic si kernel code en user page

□ SMEP/SMAP (si CPU)
  ├─ CR4.SMEP = kernel no ejecuta user pages
  ├─ CR4.SMAP = kernel no accede user memory sin AC flag
  └─ Explicit allow (stac/clac) para kerneld data access

Validación:
  - Overflow canary → Panic
  - Intentar ejecutar stack → Page fault
  - Kernel no puede leer user memory sin permiso
  
Tiempo estimado: 1.5 semanas

Test para pasar:
  security_test_1: "Canary protection"
  security_test_2: "NX enforcement"
  security_test_3: "SMEP enabled"
```

---

### Hito 7.2: Capability-Based Security
**Objetivo:** Fine-grained access control

```
Tareas:
□ Refined capabilities
  ├─ SEND_TO(pid) - enviar mensaje a X
  ├─ RECV_FROM(pid) - recibir de X
  ├─ MAP_IRQ(irq) - interceptar IRQ X
  ├─ ACCESS_DEVICE(major) - acceder device X
  ├─ MAP_PAGE(vaddr) - mapear memoria X
  └─ Revocation

□ Init grants capabilities
  ├─ Shell ← getty (para recibir input)
  ├─ App ← filesystem server
  ├─ Driver ← IRQ
  ├─ App ← device server
  └─ Logging de grants

□ Enforcement
  ├─ Cada syscall verifica capabilities
  ├─ IPC rechazado sin capacidad
  ├─ Device access rechazado
  └─ Page mapping rechazado

Validación:
  - App no puede leer /root/.ssh/id_rsa sin permiso
  - Driver no puede enviar a shell
  - Leak de info rechazada
  
Tiempo estimado: 1 semana

Test para pasar:
  security_test_4: "Capability enforcement"
  security_test_5: "Unauthorized access denied"
  security_test_6: "Privilege escalation prevented"
```

---

## FASE 8: Testing & Documentation (2-3 semanas)

### Hito 8.1: Unit Tests
**Objetivo:** Cada componente verificado

```
Tareas:
□ Test suite per component
  ├─ tests/unit/test_scheduler.c
  ├─ tests/unit/test_ipc.c
  ├─ tests/unit/test_memory.c
  ├─ tests/unit/test_paging.c
  ├─ tests/unit/test_vfs.c
  └─ tests/unit/test_security.c

□ Test framework
  ├─ ASSERT_EQ(a, b)
  ├─ ASSERT_NE(a, b)
  ├─ ASSERT(cond)
  ├─ TEST(name) { ... }
  └─ test_runner

□ Coverage goal: > 80%
  ├─ Críticos: scheduler, IPC, security
  ├─ Básicos: memory, paging
  ├─ Optional: drivers
  └─ Report: coverage.txt

Tiempo estimado: 1.5 semanas

Test para pasar:
  Todos los unit tests PASS
```

---

### Hito 8.2: Integration Tests
**Objetivo:** Sistema completo funciona

```
Tareas:
□ Integration test suite
  ├─ boot_test.sh - ¿Bootea?
  ├─ process_test.sh - ¿Crea procesos?
  ├─ ipc_test.sh - ¿IPC funciona?
  ├─ shell_test.sh - ¿Shell interactivo?
  ├─ filesystem_test.sh - ¿Lectura archivos?
  ├─ security_test.sh - ¿Seguridad?
  └─ performance_test.sh - ¿Performance meets targets?

□ Performance benchmarks
  ├─ context_switch_latency.c
  ├─ ipc_latency.c
  ├─ syscall_latency.c
  ├─ memory_allocation_speed.c
  └─ Report: benchmarks.txt

Tiempo estimado: 1.5 semanas

Criterios de aceptación:
  ✓ Bootea correctamente
  ✓ Crea procesos
  ✓ IPC < 20µs
  ✓ Context switch < 10µs
  ✓ Shell funciona
  ✓ Archivos se leen
```

---

### Hito 8.3: Documentación
**Objetivo:** Código educativo y aprendible

```
Tareas:
□ In-code documentation
  ├─ KERNEL.md - arquitectura general
  ├─ SCHEDULER.md - CFS explanation
  ├─ IPC.md - message passing design
  ├─ SECURITY.md - capability model
  ├─ MEMORY.md - paging layout
  └─ Cada .c file: bien comentado

□ External documentation
  ├─ README.md - quick start
  ├─ BUILD.md - instrucciones build
  ├─ TESTING.md - cómo correr tests
  ├─ CONTRIBUTING.md - development guide
  ├─ ARCHITECTURE.md - high level overview
  └─ API_REFERENCE.md - syscalls

□ Diagrams
  ├─ boot sequence
  ├─ process lifecycle
  ├─ IPC flow
  ├─ memory layout
  ├─ capability grant flow
  └─ (ASCII art o Mermaid)

Tiempo estimado: 1.5 semanas

Output:
  - docs/ folder con todos los .md
  - Inline comments en todos los .c
  - README.md con instrucciones start
```

---

## Timeline Total

```
FASE          DURACIÓN       MESES ACUMULATIVOS
────────────────────────────────────────────────
1: Boot        3-4 sem         1 mes
2: Scheduler   3-4 sem         2 meses
3: IPC         2-3 sem         2.5 meses
4: Hardware    2-3 sem         3 meses
5: Filesystem  3-4 sem         4 meses
6: Userland    2-3 sem         4.5 meses
7: Security    2-3 sem         5 meses
8: Testing     2-3 sem         5.5 meses
────────────────────────────────────────────────
TOTAL:         5-6 MESES       (1 desarrollador)
```

Con equipo de 2-3 personas: **3-4 meses**

---

## Success Criteria

Al final del proyecto:

✅ **Funcionalidad**
- [x] Bootea en QEMU/x86_64
- [x] Crea múltiples procesos
- [x] Context switching funciona
- [x] IPC entre procesos
- [x] Lee archivos
- [x] Shell interactivo

✅ **Performance**
- [x] Context switch < 10 µs
- [x] IPC < 20 µs
- [x] Syscall < 2 µs
- [x] Boot < 2 segundos

✅ **Seguridad**
- [x] Aislamiento de memoria
- [x] Aislamiento de privilegios
- [x] Capability system funcional
- [x] Stack canaries + NX
- [x] Sin buffer overflow exploits

✅ **Calidad de código**
- [x] > 80% test coverage
- [x] Clean code (no warnings)
- [x] Well commented
- [x] Good documentation

---

## Recursos Necesarios

### Hardware
- Laptop/PC (CPU x86_64 con KVM)
- Mínimo: 4GB RAM, 20GB disk

### Software
- QEMU (emulation)
- GCC/Clang (compiler)
- NASM (assembler)
- GNU Make (build)
- GDB (debugging)
- Git (version control)

### Books/References
- Intel 64 and IA-32 Architectures Software Developer's Manual
- Linux Kernel Development (Lovegrove Love)
- Operating Systems: Three Easy Pieces
- Tannenbaum: Modern Operating Systems

---

## Next Steps

**Esta semana:**
1. Setup toolchain (GCC, NASM, QEMU)
2. Clone repo template
3. Comienza FASE 1: Boot

**Próxima semana:**
4. Bootloader funcional
5. Kernel imprime "Hello"
6. Serial I/O working

