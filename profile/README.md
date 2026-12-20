# Hands-on Challenges

Coleção de laboratórios práticos focados em fundamentos de sistemas de baixo nível e engenharia de backend, com ambientes reproduzíveis em **Podman** e automação via **`Makefile`**.

## Engenharia de Software

| # | Data | Laboratório | Stack | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| 001 | 2026-12-14 | [Ring Buffer (C vs. Go)](https://github.com/hands-on-challenges/se001-ring-buffer) | C, Go | Comparação entre fila circular contígua em memória e fila baseada em slices, analisando alocações, aritmética modular e *escape analysis*. |
| 002 | 2026-12-18 | [Gerenciador de Permissões Bitwise](https://github.com/hands-on-challenges/se002-bitwise-permissions) | C | Implementação de uma biblioteca de permissões estilo POSIX (`rwx`) usando `uint8_t`, bitmasks e operadores bitwise (`&`, `\|`, `~`, `^`). |

## Segurança da Informação

| # | Data | Laboratório | Stack | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| 001 | 2026-12-14 | [pktd: Memória, Binários ELF e Telemetria Linux](https://github.com/hands-on-challenges/is001-elf-linux-telemetry) | C, Python 3, GCC, Binutils, GDB, strace, Podman | Análise de layout de stack, endianness, mitigações ELF (NX, PIE, ASLR, Full RELRO, Stack Canary) e telemetria de transição W^X (`mmap` → `mprotect` → `munmap`). |
| 002 | 2026-12-20 | [Memória Virtual, Hardening ELF e seccomp-bpf](https://github.com/hands-on-challenges/is002-virtual-memory-elf-hardeninig) | C, GCC, Binutils, strace, GDB, seccomp-bpf, Podman | Experimentos práticos sobre bloqueio NX, ciclo benigno W^X, medição de ASLR com `-no-pie` vs. `-fPIE -pie`, verificação de `GNU_RELRO`/`BIND_NOW` e `Stack Canary`, e filtro `seccomp-bpf` bloqueando `mprotect(..., PROT_EXEC)`. |

## Fluxo Padrão de Execução (Podman)

Dentro do diretório de qualquer laboratório:

```bash
make help
make container-build
make container-up
make container-exec TARGET=all
```

Para abrir um shell interativo em experimentos manuais:

```bash
make container-shell
```

Para encerrar e limpar o ambiente ao finalizar:

```bash
make container-destroy
```
