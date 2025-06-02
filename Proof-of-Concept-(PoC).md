This page describes the PoC implementation of MM payload. The design itself is described in dedicated [page](wiki/Proposed-design), and here we discuss less about the flow, and more about the implementation.

## Loader module


## MM interface (coreboot)
The interface on the boot time is responsible for verifying that the driver placed the handler in given memory region, and copying the handler to SMRAM. It will look for a header at the received address, verify the shared signature and whether payload's handler fits the SMRAM region:

```c
struct mm_header *mm_header;

mm_header = (void *)mm_address;

if (mm_header->mm_signature != REALMODE_END_SIGNATURE) {
	printk(BIOS_WARNING, "MM signature mismatch! Bootloader: %x, Payload: %x.\n",
			REALMODE_END_SIGNATURE, mm_header->mm_signature);
	return PAYLOAD_MM_RET_FAILURE;
}

if (mm_header->mm_blob_size > payload_mm_region_size) {
	printk(BIOS_WARNING, "Payload wants to reserve more space that available!\n");
	return PAYLOAD_MM_RET_FAILURE;
}
```
The header has the following structure:
```c
struct mm_header {
	u32	text_start;
	u32	mm_entry_32;
	u32	mm_entry_64;
	u32 	mm_signature;
	u32 	mm_blob_size;
};
```
If the header was found, the handler will be copied to SMRAM:
```c
memcpy((void *)payload_mm_region_base, (void *)mm_address, payload_mm_blob_size);
printk(BIOS_DEBUG, "Payload MM loaded core module to 0x%lx.\n", payload_mm_region_base);

mm_entrypoint_address = payload_mm_get_entrypoint(payload_mm_region_base, payload_mm_region_size);

if (!mm_entrypoint_address)
	return PAYLOAD_MM_RET_FAILURE;

return PAYLOAD_MM_RET_SUCCESS;
```
The `payload_get_entrypoint()` is relies on the information from the header, however, to make sure that handler was indeed copied to SMRAM, it will look for the header at the base address of the dedicated SMRAM region:
```c
struct mm_header *mm_header = (void *)region_base;

if (mm_header->mm_signature != REALMODE_END_SIGNATURE) {
	printk(BIOS_WARNING, "MM signature mismatch! Bootloader: %x, Payload: %x.\n",
			REALMODE_END_SIGNATURE, mm_header->mm_signature);
        return 0;
}

if (!ENV_X86_64)
	return region_base + mm_header->mm_entry_32;

return region_base + mm_header->mm_entry_64;
```
the entry point is, depending on the bitness of coreboot, either the SMRAM payload region base address + offset calculated by the loader.

On the normal SMI event, that is after the boot was finished, the role of coreboot is reduced to calling payloads' handler with appropriate arguments. In general, the passed arguments have following structure:
```c
struct lb_entry_context {
	uint16_t command;
	uint32_t pm1_cnt;
	uint16_t acpi_base;
};
```
these are then passed with the call:
```c
void (*mm_entrypoint)(struct lb_entry_context) = (void *)(uintptr_t)mm_entrypoint_address;
mm_entrypoint(lb_entry_context);
```

## Handler
For the time being, the Linux-owned payload is written fully in x86 assembly - combining it with C code would introduce unnecessary complexity which is not need for the currently implemented features (see [porting page](wiki/Porting-to-other-platforms#other-higher-level-features-to-be-implemented)). 
Depending on the coreboot bitness, different entry points are called (see above). In both cases, handler preserves current state of the registers on the stack:
```asm
push	%esp
// ebx, esi, edi and ebp are going to be preserved (see comment in smm_stub.S if target is x86_64)
push	%ebx
push	%esi
push	%edi
push	%ebp
push	%eax
```
in case of 64bit coreboot, it becomes more fun, since we are preserving cr registers as well (which is essentially setting up the ground for the call to C code):
```asm
pushq	%rsp

pushq	%rbp
pushq	%rbx
pushq	%r12
pushq	%r13
pushq	%r14
pushq	%r15

movq	%cr3, %rax	
pushq	%rax

movq	%cr4, %rbx
pushq	%rbx
or	$0x640, %rbx

movq	%rbx, %cr4

movq	%cr0, %rbx
pushq	%rbx
or	$0x22, %rbx

mov	%rbx, %cr0

movq	%rsp, %r12
andq	$~0xF, %rsp

subq	$0x200, %rsp
fxsave64 (%rsp)
```
In both cases, the state must be restored before giving control back to coreboot.

### Handling arguments
Since both coreboot and Linux are using the same ABI (Sys V), it makes things straight forward to handle the arguments. 
Calling `mm_entry_32` from coreboot pushes `lb_entry_context` to the stack and increments esp by 4, so now our stack looks like this:
```
| third arg      |
| second arg     |
| first arg      |
| return address |
| stack pointer  | <- esp
```
Then we push all the registers (see above) and hence our stack looks like this now:
```
| third arg      |
| second arg     |
| first arg      |
| return address |
| esp (preserved)|
| ebx            |
| esi            |
| edi            |
| ebp            |
| eax            |
| stack pointer  | <- esp
```
So, now to get the entry we need, we do (9 * 4)(esp) to get third argument (ACPI base address),
(8 * 4)(esp) to get second argument (PM1_CNT byte), and (7 * 4) to get the command (for more details see [[1] Ch.3, p.5](#1)). Thus:
```asm
cmpl $MM_ACK, 28(%esp)
je ack32

cmpl $MM_ACPI_ENABLE, 28(%esp)
je acpi_enable32

cmpl $MM_ACPI_DISABLE, 28(%esp)
je acpi_disable32

cmpl $MM_STORE, 28(%esp)
je mm_store32

jmp restore_cb_state
``` 
<br>

In case of 64-bit coreboot, the process is less complicated. As described in Sys V ABI for x86_64 [[2] Ch.3.2.2, p.20](#2), the function arguments will be stored in from left to right in rdi, rsi, rdx, rcx, r8 and r9. Now taking a look at the struct that we pass along (see above), we will only care about rdi and rsi. First two elements fits in the rdi. Since `command` is an 16-bit integer and it is the first passed argument, we know it will be in di. Thus:
```asm
cmp $MM_ACK, %di
je ack

cmp $MM_ACPI_DISABLE, %di
je acpi_disable

cmp $MM_ACPI_ENABLE, %di
je acpi_enable

cmp $MM_STORE, %di
je mm_store

jmp restore_cb_state64
```
### ACPI enable/disable

## References
<a id="1">[1]</a> [System V Application Binary Interface, Intel386 Architecture Processor Supplement, Fourth Edition](https://www.sco.com/developers/devspecs/abi386-4.pdf) \
<a id="2">[2]</a> [System V Application Binary Interface, AMD64 Architecture Processor Supplement, Draft Version 0.99.6](https://refspecs.linuxbase.org/elf/x86_64-abi-0.99.pdf)