# JIP-9: PVM C interface

A C interface through which tooling runs PVM programs on any PVM that exports it. This JIP is
optional. It does not affect consensus, networking or anything another node can observe.

## Motivation

A tool that runs PVM code binds to one PVM through that PVM's own API. Running the same program on a
second PVM means writing the glue again, in a language both sides can reach.

With a common interface a tool is written once and loads any PVM that exports it:

- Testing. One runner feeds the PVM test vectors to any PVM, and a fuzzer runs two PVMs side by side
  and reports the first difference in exit reason, gas, registers or memory.
- Performance testing. One benchmark runs on any PVM. Creating a program and running it are separate
  calls, so compile time and execution time can be measured apart.
- Service tooling. Test runners and simulators for service authors are not tied to one PVM or one
  language.
- Cross-checking. A tool that already implements the host calls can run the same refine or
  accumulate on a second PVM and compare the results, for example the gas used.
- Replay. Given a recorded trace of host calls, such as the ecalli trace proposed in
  [JIPs #14](https://github.com/polkadot-fellows/JIPs/pull/14), a tool can replay a refine or
  accumulate on any PVM, answering each host call from the trace instead of running it.

The PVM does not implement host calls. It reports them, and the host handles them.

## Conventions

The interface is the C header `pvm.h`, given in full at the end. A conforming PVM exports every
function in it.

A `pvm_program_t` is an opaque handle to one program: the $\mathbf{p}$ of the Gray Paper (GP), as its
deblob function decodes it. For a standard program it also holds the data that $Y$ lays out.

A `pvm_t` is an opaque handle to one PVM instance: the pc, gas, registers and RAM that the GP's
$\Psi$ runs on, together with its program.

Programs and instances come in two kinds, one for each way the GP sets up a program:

| Blob | Decode once | Create an instance |
| --- | --- | --- |
| Plain, decoded with deblob | `pvm_program_new` | `pvm_new` |
| Standard, set up with $Y$ | `pvm_program_new_standard` | `pvm_new_standard` |

A standard program can also make a plain instance with `pvm_new`; a plain program cannot make a
standard one.

- A program may be used from any number of threads at once, and may be freed while instances made
  from it still run.
- An instance may be used from any thread, but calls on the same instance must not overlap. Calls
  on different instances may run concurrently.
- The PVM copies what it needs. `blob`, `args`, `regs` and `buf` need not outlive the call.
- How the library is built, named and loaded is outside this JIP. It may be linked statically or
  dynamically.

The interface does not depend on the GP version. Which version a PVM implements is a property of
that PVM, and its documentation must state it.

## Status codes

Most functions return a `pvm_status` (`int32_t`). Values of 0 and above are answers about the
program or its memory, which the host should handle. Values below 0 mean the call failed for a
reason outside the program, such as a bug or a lack of resources. The host must not turn them into a
program result.

- 0 `PVM_OK`: Success.
- 1 `PVM_INACCESSIBLE`: Some byte of a memory range is not readable, or not writable, as required.
- 2 `PVM_INVALID_PROGRAM`: The program could not be decoded, or the start pc is not the start of an
  instruction.
- -1 `PVM_ERR_BAD_ARG`: A required pointer is NULL, a mode is not defined, a page range is not
  allowed, or a program is not the kind the function needs.
- -2 `PVM_ERR_INTERNAL`: The PVM failed internally, for example because of a bug or because it ran
  out of memory. After this the only valid call on the handle is `pvm_free`.

Out parameters are written only when `PVM_OK` is returned. A buffer pointer may be NULL when its
length is 0.

## Exit reasons

`pvm_run` reports why the PVM stopped through a `uint32_t` reason and a `uint64_t` argument:

- 0 `PVM_EXIT_HALT`: Halted. The argument is 0.
- 1 `PVM_EXIT_PANIC`: Panicked. The argument is 0.
- 2 `PVM_EXIT_OOG`: Out of gas. The argument is 0.
- 3 `PVM_EXIT_FAULT`: Page fault. The argument is the address of the lowest page that could not be
  accessed.
- 4 `PVM_EXIT_HOST`: Host call. The argument is the `ecalli` instruction's $\nu_X$, as the GP
  defines it.

## Access modes

- 0 `PVM_ACCESS_NONE`: Neither readable nor writable.
- 1 `PVM_ACCESS_READ`: Readable.
- 3 `PVM_ACCESS_READ_WRITE`: Readable and writable.

Pages are $\mathsf{Z}_P = 4096$ bytes and RAM is $2^{32}$ bytes. Page $n$ starts at address
$n \cdot \mathsf{Z}_P$.

## Functions

Every function that takes a handle returns `PVM_ERR_BAD_ARG` for a NULL handle, except where stated.

### Programs

#### `pvm_program_new(blob, len, program)`

Decodes `blob` with the GP's deblob function. On `PVM_OK`, writes the program to `*program`.
Returns `PVM_INVALID_PROGRAM` if deblob fails.

Decoding is separate from `pvm_new` so that code which runs many times is decoded once.

A PVM that compiles the whole program ahead of time should do so here and in
`pvm_program_new_standard`, not in `pvm_new` or the first `pvm_run`. A tool can then time
compilation and execution separately.

#### `pvm_program_new_standard(blob, len, program)`

Splits a standard program blob as the GP's function $Y$ does and decodes its code with deblob.
On `PVM_OK`, writes the program to `*program`. Returns `PVM_INVALID_PROGRAM` if $Y$ rejects the blob
or its code fails deblob.

#### `pvm_program_free(program)`

Destroys the program. Instances made from it are not affected. A NULL program is ignored.

### Instances

#### `pvm_new(program, pc, vm)`

Creates an instance of `program` that starts at `pc`. Registers and gas are 0, RAM is all zeros and
no page is accessible. On `PVM_OK`, writes the instance to `*vm`.

Returns `PVM_INVALID_PROGRAM` if `pc` is not the start of an instruction. The GP's deblob takes the
start pc, so where $\Psi$ would panic on such a program, this function refuses to create the
instance.

#### `pvm_new_standard(program, args, args_len, pc, gas, vm)`

Initialises a program made by `pvm_program_new_standard` with its arguments, as the GP's function
$Y$ does, and creates an instance that starts at `pc` with `gas`. On `PVM_OK`, writes the
instance to `*vm`.

Returns `PVM_ERR_BAD_ARG` for a program made by `pvm_program_new`, and `PVM_INVALID_PROGRAM` if $Y$
rejects the arguments or `pc` is not the start of an instruction.

#### `pvm_free(vm)`

Destroys the handle and releases its memory. A NULL handle is ignored.

### Running

#### `pvm_run(vm, reason, arg)`

Runs the instance `vm` from its current state until an exit, as the GP's $\Psi$ does, and writes the
exit reason and argument. Returns `PVM_OK` whenever the program ran, whatever the exit.

`pvm_run` may be called again after any exit, and continues from the state the exit left, for
example after the host has added gas or changed page access. After a host call, the host handles
the call and then calls `pvm_host_return`. Running again without it reports the same host call.

#### `pvm_host_return(vm, gas, regs)`

Continues after a host call, as the GP's $\Psi_H$ does: sets the remaining gas to `gas` and all 13
registers from `regs`. The next `pvm_run` continues from the instruction after the `ecalli`.

It is valid only when the last `pvm_run` reported `PVM_EXIT_HOST`, and only once. Otherwise the
instance is left in an unspecified state, and the PVM may return `PVM_ERR_BAD_ARG`.

### Gas, registers and pc

#### `pvm_gas_get(vm)`

Returns the remaining gas. Returns 0 for a NULL handle.

#### `pvm_gas_set(vm, gas)`

Sets the remaining gas to `gas` and changes nothing else.

#### `pvm_registers_get(vm, out)`

Writes the 13 registers to `out`. Writes nothing if `vm` or `out` is NULL.

#### `pvm_registers_set(vm, regs)`

Sets all 13 registers from `regs` and changes nothing else.

#### `pvm_pc_get(vm)`

Returns the pc. Returns 0 for a NULL handle.

### Memory

#### `pvm_read(vm, addr, buf, len)`

Copies `len` bytes of the PVM's RAM, starting at `addr`, into `buf`. Every byte of the range must be
readable. Otherwise it copies nothing and returns `PVM_INACCESSIBLE`. Addresses do not wrap: a range
that passes $2^{32}$ is inaccessible.

#### `pvm_write(vm, addr, buf, len)`

Copies `len` bytes from `buf` into the PVM's RAM, starting at `addr`. Every byte of the range must
be writable. Otherwise it copies nothing and returns `PVM_INACCESSIBLE`. Addresses do not wrap: a
range that passes $2^{32}$ is inaccessible.

#### `pvm_check_access(vm, addr, len, mode)`

Returns `PVM_OK` if every byte in the range is readable (`PVM_ACCESS_READ`) or writable
(`PVM_ACCESS_READ_WRITE`), and `PVM_INACCESSIBLE` otherwise. Copies nothing. An empty range is
accessible. `PVM_ACCESS_NONE` is not a valid mode here and returns `PVM_ERR_BAD_ARG`.

#### `pvm_set_access(vm, page, count, mode)`

Sets the access of pages `page` to `page + count - 1` to `mode` and keeps their contents. Returns
`PVM_ERR_BAD_ARG` and changes nothing if the range passes the end of RAM or `mode` is not defined.
A range with pages below address $2^{16}$ also returns `PVM_ERR_BAD_ARG`.

#### `pvm_zero(vm, page, count)`

Sets every byte of pages `page` to `page + count - 1` to 0, whatever their access, and keeps their
access. Returns `PVM_ERR_BAD_ARG` if the range passes the end of RAM.

## Header

```c
#ifndef PVM_H
#define PVM_H

#include <stdint.h>

#ifdef __cplusplus
extern "C" {
#endif

typedef struct pvm_program pvm_program_t;
typedef struct pvm pvm_t;
typedef int32_t pvm_status;

#define PVM_OK               0
#define PVM_INACCESSIBLE     1
#define PVM_INVALID_PROGRAM  2
#define PVM_ERR_BAD_ARG     (-1)
#define PVM_ERR_INTERNAL    (-2)

#define PVM_EXIT_HALT  0
#define PVM_EXIT_PANIC 1
#define PVM_EXIT_OOG   2
#define PVM_EXIT_FAULT 3
#define PVM_EXIT_HOST  4

#define PVM_ACCESS_NONE       0
#define PVM_ACCESS_READ       1
#define PVM_ACCESS_READ_WRITE 3

pvm_status pvm_program_new(const uint8_t *blob, uint64_t len, pvm_program_t **program);
pvm_status pvm_program_new_standard(const uint8_t *blob, uint64_t len, pvm_program_t **program);
void       pvm_program_free(pvm_program_t *program);

pvm_status pvm_new(const pvm_program_t *program, uint64_t pc, pvm_t **vm);
pvm_status pvm_new_standard(const pvm_program_t *program, const uint8_t *args, uint64_t args_len,
                            uint64_t pc, uint64_t gas, pvm_t **vm);
void       pvm_free(pvm_t *vm);

pvm_status pvm_run(pvm_t *vm, uint32_t *reason, uint64_t *arg);
pvm_status pvm_host_return(pvm_t *vm, uint64_t gas, const uint64_t regs[13]);

uint64_t   pvm_gas_get(const pvm_t *vm);
pvm_status pvm_gas_set(pvm_t *vm, uint64_t gas);
void       pvm_registers_get(const pvm_t *vm, uint64_t out[13]);
pvm_status pvm_registers_set(pvm_t *vm, const uint64_t regs[13]);
uint64_t   pvm_pc_get(const pvm_t *vm);

pvm_status pvm_read(const pvm_t *vm, uint64_t addr, uint8_t *buf, uint64_t len);
pvm_status pvm_write(pvm_t *vm, uint64_t addr, const uint8_t *buf, uint64_t len);
pvm_status pvm_check_access(const pvm_t *vm, uint64_t addr, uint64_t len, uint32_t mode);
pvm_status pvm_set_access(pvm_t *vm, uint64_t page, uint64_t count, uint32_t mode);
pvm_status pvm_zero(pvm_t *vm, uint64_t page, uint64_t count);

#ifdef __cplusplus
}
#endif
#endif
```
