# MicroOS: Especificación Técnica Completa

## 1. BOOT SEQUENCE

```
┌─────────────────────────────────┐
│  BIOS/UEFI                      │
│  • Cargar bootloader (512 bytes)│
└────────────┬────────────────────┘
             ↓
┌─────────────────────────────────┐
│  Stage 2 Bootloader (4KB)       │
│  • Habilitar A20                │
│  • Cambiar a modo protegido     │
│  • Cargar kernel                │
└────────────┬────────────────────┘
             ↓
┌─────────────────────────────────┐
│  Kernel (boot.asm)              │
│  • Modo largo x86_64            │
│  • Configurar GDT               │
│  • Configurar IDT               │
│  • Inicializar paging           │
└────────────┬────────────────────┘
             ↓
┌─────────────────────────────────┐
│  Kernel (main.c)                │
│  • Inicializar heap             │
│  • Crear proceso init           │
│  • Scheduler loop               │
└─────────────────────────────────┘
```

### Memoria Layout

```
VIRTUAL ADDRESS SPACE (x86_64)

0xFFFF800000000000  ┌─────────────────────┐
                    │  KERNEL SPACE       │
                    │  ┌───────────────┐  │
                    │  │ Kernel Code   │  │ 512 MB
                    │  ├───────────────┤  │
                    │  │ Kernel Heap   │  │ 256 MB
                    │  ├───────────────┤  │
                    │  │ Device Memory │  │ 256 MB
                    │  └───────────────┘  │
0xFFFF800020000000  ├─────────────────────┤
                    │  (unmapped)         │
0x0000800000000000  ├─────────────────────┤
                    │  USER SPACE         │
                    │  ┌───────────────┐  │
                    │  │ App Code      │  │ 2 GB
0x0000000000000000  │  │ App Heap      │  │
                    │  │ App Stack     │  │
                    │  └───────────────┘  │
                    └─────────────────────┘
```

---

## 2. MEMORY MANAGEMENT

### Paging Structure (4-level)

```
PML4 (Level 4) - 512 entradas
  ↓
PML3 (Level 3) - 512 entradas/PML4
  ↓
PML2 (Level 2) - 512 entradas/PML3
  ↓
PML1 (Level 1) - 512 entradas/PML2
  ↓
Página física (4KB)
```

### Page Table Entry (PTE)

```
Bits  Descripción
────────────────────────────────────────────
0     Present (1 = en memoria)
1     Write (1 = escritura permitida)
2     User (1 = accesible desde Ring 3)
3     Write-Through
4     Cache Disable
5     Accessed (1 = fue accedido)
6     Dirty (1 = fue modificado)
12-51 Dirección física de página (40 bits)
53    No-Execute (1 = no ejecutar)
```

### Gestión de Heap del Kernel

```
Estructura simple pero segura:

typedef struct {
    size_t size;        // Tamaño del bloque
    uint32_t magic;     // 0xDEADBEEF para validación
    struct block *next;
} HeapBlock;

Operaciones:
- kmalloc(size)    → Busca primer ajuste, válida magic
- kfree(ptr)       → Verifica magic, combina bloques libres
- Verificación: Si magic != 0xDEADBEEF → PANIC
```

---

## 3. PROCESS MODEL

### Process Control Block (PCB)

```c
typedef struct {
    // Identificación
    pid_t pid;
    pid_t ppid;              // Parent PID
    
    // Estado
    enum {
        RUNNABLE,
        RUNNING,
        BLOCKED_IPC,
        BLOCKED_IRQ,
        ZOMBIE
    } state;
    
    // Contexto CPU
    struct {
        uint64_t rip, rsp, rbp;
        uint64_t rax, rbx, rcx, rdx;
        uint64_t rsi, rdi, r8, r9;
        uint64_t r10, r11, r12, r13, r14, r15;
        uint64_t rflags;
    } regs;
    
    // Memoria
    uint64_t *page_table;    // PML4 de este proceso
    void *kernel_stack;      // Para interrupciones
    
    // Capacidades
    capability_t *capabilities;  // Arreglo de permisos
    int cap_count;
    
    // IPC
    queue_t message_queue;
    pid_t waiting_for;       // PID esperando respuesta
    
    // Scheduling
    uint32_t time_quantum;   // Tick slice
    uint32_t priority;       // 0-255 (0 = máxima)
    
    // Accounting
    uint64_t ticks_used;
    uint64_t context_switches;
} ProcessControlBlock;
```

### Capability System

```c
typedef struct {
    uint32_t type;           // SEND_MSG, RECV_MSG, MAP_IRQ, etc.
    pid_t target;            // A qué PID aplica
    uint32_t permissions;    // Flags específicos
} Capability;

Tipos de capacidades:
- SEND_TO_PID(pid)       : Permitir enviar mensajes a pid
- RECV_FROM_PID(pid)     : Permitir recibir de pid
- MAP_IRQ(irq)           : Permitir interceptar IRQ
- ACCESS_DEVICE(major)   : Permitir acceso a device major
- MAP_PAGE(vaddr)        : Permitir mapear memoria en vaddr
```

---

## 4. INTER-PROCESS COMMUNICATION (IPC)

### Message Queue por Proceso

```
Process PID=100
  └── message_queue: [Message 1, Message 2, Message 3]
      - Head pointer
      - Tail pointer
      - Count
      - Lock (spinlock)

Operaciones atómicas:
- enqueue: O(1), CAS loop
- dequeue: O(1), CAS loop
- peek: O(1) sin modificar
```

### IPC Syscall Flow

```
SYNCHRONOUS (RPC-style):

User Process A                      Kernel                 User Process B
─────────────────────────────────────────────────────────────────────
  send_message(B, msg)
       │
       ├─→ syscall
       │        │
       │        ├─→ Validate A→B capability
       │        │
       │        ├─→ Copy message to kernel
       │        │
       │        ├─→ Enqueue to B's queue
       │        │
       │        ├─→ Wake B if blocked
       │        │
       │        ├─→ If SYNC: Block A
       │        │                    B wakes up
       │        │                    recv_message()
       │        │                         │
       │        │                         ├─→ Dequeue message
       │        │                         │
       │        │                         ├─→ Process
       │        │                         │
       │        │         send_reply(A, response)
       │        │←────────────────────┤
       │        │
       │        ├─→ Unblock A
       │        │
  [A continues]
```

### Timeout Mechanism

```c
// Para evitar deadlocks
struct timeout {
    uint64_t deadline;      // Ticks del kernel
    callback_t handler;     // Qué hacer al expirar
    void *user_data;
};

// El scheduler revisa timeouts en cada tick
// Si un servidor no responde en tiempo: reiniciarlo
```

---

## 5. SCHEDULER

### Algorithm: Completely Fair Scheduler (CFS)

```
Cada proceso tiene:
- vruntime: Tiempo virtual que ha corrido
- weight:   1024 / (1 + nice_level)

Scheduling Decision:
1. Elige proceso con menor vruntime
2. Dale time_slice = min_granularity * (sum_weight / weight)
3. Ejecuta, incrementa vruntime
4. Repite

Ventajas educativas:
- Justo (equidad real)
- Predecible (determinístico)
- Starvation-free
```

### Context Switch Ultra-Fast

```asm
; arch/x86_64/switch.asm

; ENTRADA: rdi = old_pcb, rsi = new_pcb

save_context:
    mov [rdi + OFFSET_RIP], [rsp]      ; Guardar RIP
    mov [rdi + OFFSET_RSP], rsp
    mov [rdi + OFFSET_RBP], rbp
    mov [rdi + OFFSET_RAX], rax
    ; ... más registros ...
    pushfq                              ; RFLAGS a stack
    pop [rdi + OFFSET_RFLAGS]

load_context:
    mov rsp, [rsi + OFFSET_RSP]
    mov rbp, [rsi + OFFSET_RBP]
    mov rax, [rsi + OFFSET_RAX]
    ; ... restaurar registros ...
    
    ; Cambiar MMU context (CRITICAL)
    mov r8, [rsi + OFFSET_PAGE_TABLE]
    mov cr3, r8                         ; TLB flush implícito
    
    jmp [rsi + OFFSET_RIP]              ; Saltar a RIP guardado
```

**Tiempo total:** ~50-100 ciclos (~15-30 nanosegundos en CPU moderna)

---

## 6. EXCEPTION HANDLING

### IDT Setup

```
Interrupt Descriptor Table (256 entradas)

Vector  Tipo                Handler
──────────────────────────────────────
0       Divide Error        fault_divide_error
1       Debug               fault_debug
2       NMI                 fault_nmi
3       Breakpoint          fault_breakpoint
...
32-47   Hardware IRQ 0-15   irq_handler (dynamic)
48-255  Software            (sin usar)
```

### Exception Handler Template

```asm
; Macro para entry points

%macro EXCEPTION_HANDLER 1
    extern handle_exception_%1
    exception_%1:
        push rbx                    ; Guardar registros caller-saved
        push r12
        mov rdi, %1                 ; arg: exception number
        mov rsi, [rsp + 16]         ; arg: error code (si aplica)
        call handle_exception_%1
        pop r12
        pop rbx
        iretq
%endmacro

EXCEPTION_HANDLER 0     ; Divide by zero
EXCEPTION_HANDLER 1     ; Debug
EXCEPTION_HANDLER 13    ; General Protection Fault
; etc...
```

---

## 7. DEVICE DRIVER ARCHITECTURE

### Device Server Pattern

```
Aplicación (ring 3)
    │ write(/dev/ttyS0, "hello")
    ├─ syscall(SEND_MESSAGE)
    │
Kernel (ring 0)
    ├─ Valida capacidad
    ├─ Enruta a device server
    │
Device Server (ring 3, pero con IRQ cap)
    ├─ Recibe mensaje
    ├─ Accede a device (con MMIO)
    ├─ Maneja IRQ
    └─ Responde

Ejemplo: Serial Driver

Device: 16550 UART
Base: 0x3F8

Registers:
- 0x3F8: THR (Transmit) / RBR (Receive)
- 0x3F9: IER (Interrupt Enable)
- 0x3FA: IIR (Interrupt Ident) / FCR (FIFO Control)
- 0x3FB: LCR (Line Control)
- 0x3FC: MCR (Modem Control)
- 0x3FD: LSR (Line Status)
```

### Interrupt Handling

```
Hardware IRQ
    │
Kernel IDT handler
    ├─ Save context
    ├─ Acknowledge interrupt (EOI)
    ├─ Find handler PCB
    ├─ Enqueue IRQ message
    ├─ Wake handler if blocked
    │
Handler Process (ring 3)
    ├─ Dequeue IRQ message
    ├─ Read device registers
    ├─ Process data
    ├─ Send message to client
```

---

## 8. SECURITY MODEL

### Privilege Levels

```
Ring 0 (Kernel)
├─ Acceso a CR3 (paging)
├─ Acceso a IDT/GDT
├─ IN/OUT instrucciones (I/O)
├─ Puede cambiar protección de memoria
└─ Únicas que ejecutan syscalls

Ring 3 (User)
├─ No puede ejecutar instrucciones privilegiadas
├─ Acceso solo a su address space
├─ Debe usar syscalls para todo privilegiado
└─ IN/OUT causará GPF
```

### Stack Canary

```c
// Protección contra stack overflow

typedef struct {
    // Variables locales
    char buffer[64];
    
    // ANTES del return address
    uint64_t canary;
    
    // Return address
    void *return_addr;
} StackFrame;

// En prologue:
uint64_t random_canary = get_random_canary();
*(sp - 8) = random_canary;

// En epilogue (antes de ret):
if (*(sp - 8) != random_canary) {
    panic("Stack overflow detected!");
}
```

### SMEP (Supervisor Mode Execution Prevention)

```
Si CR4.SMEP = 1:
- Kernel no puede ejecutar páginas marcadas con User bit
- Previene ret2user exploits

Si CR4.SMAP = 1:
- Kernel no puede acceder a memoria User sin permiso explícito
- Previene kernel read/write vulnerabilities
```

---

## 9. FILESYSTEM ABSTRACTION

### VFS Layer (Kernel)

```c
// Operaciones abstractas

typedef struct {
    int (*read)(fd_t fd, void *buf, size_t len);
    int (*write)(fd_t fd, const void *buf, size_t len);
    int (*open)(const char *path, int flags);
    int (*close)(fd_t fd);
} filesystem_ops_t;

// El kernel no sabe de ext4, FAT, etc
// Solo delega al filesystem server
```

### Filesystem Server IPC

```
App: open("/usr/bin/shell", O_RDONLY)
  │
  ├─→ syscall(SEND_MESSAGE to FS_SERVER)
  │    Message {
  │       op_code: FS_OPEN,
  │       path: "/usr/bin/shell",
  │       flags: O_RDONLY
  │    }
  │
FS Server (ring 3)
  ├─→ Verifica capability de app
  ├─→ Busca en ext4 filesystem
  ├─→ Responde con fd o error
  │
App recibe fd
```

---

## 10. PERFORMANCE OPTIMIZATIONS

### TLB Efficiency

```
Problema: Context switch causa TLB flush (caro)
Solución: Process Context ID (PCID)

Cada proceso tiene PCID (12 bits) único
Permite mantener multiple TLB entries

En CR3:
- Bits 0-11: PCID
- Bits 12-51: PML4 base address

Context switch solo cambia PCID, no full flush
Reduce latencia de switch en 50%
```

### Fast Syscall

```asm
; SYSCALL es más rápido que INT

; Tradicional INT 0x80:
; - Valida IDT
; - Cambios de privileio
; - Manejo de stack
; Total: ~500 ciclos

; Moderno SYSCALL:
; - Salto directo a syscall_handler
; - No necesita IDT
; Total: ~100 ciclos

; x86_64 setup:
wrmsr MSR_LSTAR, syscall_handler
wrmsr MSR_CSTAR, compat_handler  ; 32-bit compat
```

### Kernel Logging

```c
// Ring buffer para logs sin allocación

#define LOG_SIZE (1024 * 1024)  // 1 MB
char log_buffer[LOG_SIZE];
int log_pos = 0;

// Escribe sin bloquear, sin malloc
void klog(const char *fmt, ...) {
    va_list ap;
    va_start(ap, fmt);
    int written = vsnprintf(
        &log_buffer[log_pos],
        LOG_SIZE - log_pos,
        fmt,
        ap
    );
    log_pos = (log_pos + written) % LOG_SIZE;
}

// Se puede leer desde userspace via syscall
```

---

## 11. BUILD & DEPLOYMENT

### Build System

```makefile
# Makefile

KERNEL_SRC = kernel/
BOOTLOADER_SRC = boot/
ISO_NAME = microos.iso

kernel.elf: $(KERNEL_SRC)/**/*.c $(KERNEL_SRC)/**/*.asm
    $(CC) -ffreestanding -fno-stack-protector \
          -mno-red-zone -mno-mmx -mno-sse \
          -c $(KERNEL_SRC)/*.c -o kernel.o
    $(AS) $(KERNEL_SRC)/boot.asm -o boot.o
    $(LD) -T link.ld boot.o kernel.o -o kernel.elf

bootloader.bin: $(BOOTLOADER_SRC)/boot.asm
    $(AS) -32 $(BOOTLOADER_SRC)/boot.asm \
          -o bootloader.o
    $(LD) -m elf_i386 bootloader.o -o bootloader.elf
    objcopy -O binary bootloader.elf bootloader.bin

microos.iso: kernel.elf bootloader.bin
    # Crear ISO booteable
    ...

qemu: microos.iso
    qemu-system-x86_64 -cdrom microos.iso \
                       -m 512M \
                       -enable-kvm \
                       -serial stdio
```

---

## 12. TESTING STRATEGY

### Unit Tests (Kernel)

```c
// tests/test_scheduler.c

#include "kernel.h"
#include "test.h"

TEST(scheduler_fairness) {
    ProcessControlBlock p1 = create_process(1);
    ProcessControlBlock p2 = create_process(2);
    
    p1.vruntime = 0;
    p2.vruntime = 0;
    
    for (int i = 0; i < 1000; i++) {
        ProcessControlBlock *next = schedule();
        ASSERT(next != NULL);
    }
    
    // Ambos deben tener similar vruntime
    ASSERT(abs(p1.vruntime - p2.vruntime) < 10);
}

TEST(ipc_message_ordering) {
    Message m1 = {.msg_id = 1};
    Message m2 = {.msg_id = 2};
    
    send_message(PID_B, &m1);
    send_message(PID_B, &m2);
    
    Message r1 = recv_message(PID_B);
    Message r2 = recv_message(PID_B);
    
    ASSERT_EQ(r1.msg_id, 1);
    ASSERT_EQ(r2.msg_id, 2);
}
```

### Integration Tests

```bash
#!/bin/bash
# tests/integration.sh

# Test 1: Boot and init
qemu-system-x86_64 -kernel kernel.elf \
                   -nographic \
                   -serial stdio \
                   -append "test" \
    | grep -q "Init process started" && echo "✓ Boot OK"

# Test 2: Process creation
echo "spawn_process /bin/shell" | \
qemu-system-x86_64 -kernel kernel.elf \
    | grep -q "Shell started" && echo "✓ Process creation OK"

# Test 3: IPC latency
time (qemu-system-x86_64 -kernel kernel.elf \
                         -append "benchmark_ipc")
```

---

## 13. DOCUMENTATION STANDARD

Cada componente debe tener:

```
kernel/core/scheduler.c

/**
 * scheduler.c - Process scheduling with CFS algorithm
 *
 * This module implements a Completely Fair Scheduler for process
 * scheduling in user space. All operations are O(log n) due to
 * red-black tree data structure.
 *
 * Public API:
 *   - schedule()           : Select next process to run
 *   - add_runnable(pcb)    : Mark process as runnable
 *   - remove_runnable(pcb) : Remove from scheduler
 *
 * Invariants:
 *   - Only one process runs at a time
 *   - No process starves (all get CPU time)
 *   - vruntime monotonically increases
 *
 * Performance:
 *   - schedule(): O(log n) where n = number of processes
 *   - Context switch: < 100 cycles
 *
 * See: Kernel Architecture Guide, Section 4.2
 */
```

