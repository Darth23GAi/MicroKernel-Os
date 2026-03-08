# MicroOS Project Structure

```
microos/
├── README.md                          # Inicio rápido
├── ARCHITECTURE.md                    # Visión general
├── CONTRIBUTING.md                    # Cómo contribuir
│
├── Makefile                           # Build principal
├── CMakeLists.txt                     # (Alternativa)
├── .gitignore
│
├── docs/
│   ├── SPEC.md                        # Especificación técnica
│   ├── SYSCALL_ABI.md                 # ABI de syscalls
│   ├── IPC_PROTOCOL.md                # Protocolo IPC
│   ├── MEMORY_LAYOUT.md               # Layout de memoria
│   ├── SECURITY.md                    # Modelo de seguridad
│   └── PERFORMANCE.md                 # Benchmarks y optimization
│
├── kernel/                            # *** KERNEL ***
│   ├── kernel.c                       # main() del kernel
│   ├── kernel.h                       # Headers principales
│   ├── link.ld                        # Linker script
│   │
│   ├── arch/                          # Código específico de arquitectura
│   │   ├── x86_64/
│   │   │   ├── boot.asm               # Entry point del kernel
│   │   │   ├── cpu.c                  # Inicialización de CPU
│   │   │   ├── paging.c               # Gestión de memoria virtual
│   │   │   ├── interrupts.asm         # Handlers de interrupciones
│   │   │   ├── switch.asm             # Context switching
│   │   │   ├── io.h                   # in/out instrucciones
│   │   │   └── Makefile
│   │   │
│   │   └── (arm64/ para futuro)
│   │
│   ├── core/                          # Componentes principales
│   │   ├── scheduler.c                # Proceso scheduling
│   │   ├── scheduler.h
│   │   ├── process.c                  # PCB management
│   │   ├── process.h
│   │   ├── ipc.c                      # Inter-process communication
│   │   ├── ipc.h
│   │   ├── memory.c                   # Heap allocation
│   │   ├── memory.h
│   │   ├── capability.c               # Capability system
│   │   ├── capability.h
│   │   └── Makefile
│   │
│   ├── drivers/                       # Drivers privilegiados
│   │   ├── serial.c                   # Serial (UART)
│   │   ├── serial.h
│   │   ├── timer.c                    # System timer
│   │   ├── timer.h
│   │   ├── pic.c                      # Programmable Interrupt Controller
│   │   ├── pic.h
│   │   └── Makefile
│   │
│   └── util/
│       ├── string.c                   # strlen, memcpy, etc
│       ├── string.h
│       ├── printf.c                   # Minimal printf
│       ├── printf.h
│       ├── log.c                      # Kernel logging
│       ├── log.h
│       └── Makefile
│
├── servers/                           # *** PRIVILEGED SERVERS ***
│   ├── filesystem/
│   │   ├── fs_server.c                # Main server
│   │   ├── vfs.h                      # VFS abstraction
│   │   ├── ext4.c                     # ext4 driver (minimal)
│   │   └── Makefile
│   │
│   ├── device/
│   │   ├── device_server.c
│   │   ├── device.h
│   │   └── Makefile
│   │
│   ├── network/ (para futuro)
│   │   └── Makefile
│   │
│   └── Makefile                       # Build todos los servers
│
├── lib/                               # *** LIBRERÍA C ***
│   ├── libc.h                         # Definiciones estándar
│   ├── stdlib.c                       # malloc, free, etc
│   ├── stdio.c                        # printf, fprintf
│   ├── string.c                       # strcpy, strcmp, etc
│   ├── ctype.c                        # char classification
│   ├── syscall.h                      # Wrappers de syscall
│   ├── syscall.c
│   ├── start.asm                      # Entry point (_start)
│   └── Makefile
│
├── userland/                          # *** APLICACIONES ***
│   ├── init/
│   │   ├── init.c                     # Proceso init (PID=1)
│   │   ├── init.h
│   │   └── Makefile
│   │
│   ├── shell/
│   │   ├── shell.c                    # Shell simple
│   │   ├── shell.h
│   │   └── Makefile
│   │
│   ├── getty/
│   │   ├── getty.c                    # Login terminal
│   │   └── Makefile
│   │
│   ├── utils/
│   │   ├── echo.c
│   │   ├── cat.c
│   │   ├── ls.c
│   │   ├── pwd.c
│   │   └── Makefile
│   │
│   ├── tests/
│   │   ├── test_scheduler.c
│   │   ├── test_ipc.c
│   │   ├── test_memory.c
│   │   └── Makefile
│   │
│   └── Makefile
│
├── tests/                             # *** TESTS ***
│   ├── unit/
│   │   ├── test_scheduler.c
│   │   ├── test_ipc.c
│   │   ├── test_memory.c
│   │   └── run_tests.sh
│   │
│   ├── integration/
│   │   ├── boot_test.sh               # ¿Bootea?
│   │   ├── process_test.sh            # ¿Crea procesos?
│   │   ├── ipc_test.sh                # ¿Funciona IPC?
│   │   ├── performance_test.sh        # Benchmarks
│   │   └── security_test.sh           # Tests de seguridad
│   │
│   └── Makefile
│
├── tools/                             # *** HERRAMIENTAS ***
│   ├── mkiso.sh                       # Crear ISO booteable
│   ├── gdb_init                       # GDB configuration
│   ├── debug.sh                       # Lanzar QEMU con GDB
│   ├── format_code.sh                 # Code formatter
│   └── gen_docs.sh                    # Generar documentación
│
├── scripts/                           # *** SCRIPTS ***
│   ├── build.sh                       # Build completo
│   ├── test.sh                        # Correr todos tests
│   ├── run_qemu.sh                    # Emulador QEMU
│   ├── clean.sh                       # Limpieza
│   └── release.sh                     # Build release
│
├── build/                             # *** OUTPUT (generado) ***
│   ├── kernel.elf
│   ├── bootloader.bin
│   ├── servers.tar
│   ├── userland.tar
│   ├── microos.iso
│   └── (objetos intermedios)
│
└── .github/                           # GitHub Actions
    ├── workflows/
    │   ├── build.yml                  # CI: Build
    │   ├── test.yml                   # CI: Tests
    │   └── coverage.yml               # CI: Code coverage
    │
    └── ISSUE_TEMPLATE/
        ├── bug_report.md
        └── feature_request.md
```

## Convenciones Importantes

### Naming

```
Kernel code:
  - Funciones: snake_case
  - Tipos: CamelCase (typedef)
  - Constantes: UPPER_SNAKE_CASE
  - Static: _leading_underscore

Ejemplos:
  - void schedule_next_process(void)
  - typedef struct PCB ProcessControlBlock
  - #define MAX_PROCESSES 256
  - static int _internal_helper(void)
```

### Error Handling

```c
// Syscalls retornan:
// Positivo: éxito (valor relevante)
// Negativo: error (código de error)
// 0: éxito sin valor

#define E_OK       0
#define E_INVALID -1   // Parámetro inválido
#define E_NOPERM  -2   // Sin permiso
#define E_NOMEM   -3   // Sin memoria
#define E_TIMEOUT -4   // Timeout
#define E_IOFAIL  -5   // I/O error

// En kernel:
// panic(msg) = error fatal, dump y halt
// ASSERT(cond) = verificación en debug
// log_error(msg) = log sin parar
```

### Guard Against

```
✓ Buffer overflows    → Siempre verificar tamaño
✓ Integer overflow    → Usar size_t para tamaños
✓ Use-after-free     → Validar punteros
✓ Double free        → Marcar como NULL
✓ Stack overflow     → Canaries + límite de stack
✓ Null deref         → ASSERT(ptr != NULL)
✓ Integer division/0 → ASSERT(divisor != 0)
```

### Comment Standard

```c
/**
 * brief_description_one_line
 *
 * Longer description of what this function does,
 * including any important invariants or assumptions.
 *
 * @param name1    Description of parameter
 * @param name2    Description of parameter
 * @return         Description of return value
 *
 * @note           Any important notes or gotchas
 * @warning        Any warnings
 *
 * @see            Related functions or docs
 */
```

