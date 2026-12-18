# Hands-on Challenges

Coleção de laboratórios práticos focados em fundamentos de sistemas de baixo nível e engenharia de backend, com ambientes reproduzíveis em **Podman** e automação via **`Makefile`**.

## Engenharia de Software

| # | Data | Laboratório | Stack | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| 001 | 2026-12-14 | [Ring Buffer (C vs. Go)](https://github.com/hands-on-challenges/ring-buffer) | C, Go | Comparação entre fila circular contígua em memória e fila baseada em slices, analisando alocações, aritmética modular e *escape analysis*. |
| 002 | 2026-12-18 | [Gerenciador de Permissões Bitwise](https://github.com/hands-on-challenges/bitwise-permissions) | C | Implementação de uma biblioteca de permissões estilo POSIX (`rwx`) usando `uint8_t`, bitmasks e operadores bitwise (`&`, `\|`, `~`, `^`). |

## Fluxo Padrão de Execução (Podman)

Dentro do diretório de qualquer laboratório:

```bash
make help
make container-build
make container-up
make container-exec TARGET=all
```

Para encerrar e limpar o ambiente ao finalizar:

```bash
make container-destroy
```
