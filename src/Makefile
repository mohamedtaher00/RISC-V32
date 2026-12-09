# Memory mapping (base : size in bytes)
# Note: This memory map is shifted 0x10000 for spike's convineince
INSTRUCTION_START := 0x00010000
INSTRUCTION_SIZE  := 0x00004000
DATA_START        := 0x00014000
DATA_SIZE         := 0x00010000
MMIO_START        := 0x80000000
MMIO_SIZE         := 0x00001000   # UART at +0x00, GPIO at +0x10

# Config
PREFIX  ?= riscv32-unknown-elf-
AS      := $(PREFIX)as
LD      := $(PREFIX)ld
OBJCOPY := $(PREFIX)objcopy
OBJDUMP := $(PREFIX)objdump

SRC       ?= testcode.s
HEX       ?= table.hex
MIF       ?= table.mif
BASE      ?= 0x000000
SPIKE_MEM ?= 0x7000

GTK_THEME ?= Adwaita:dark

EXT := $(suffix $(SRC))
# The benchmark ELFs end in *.riscv
ifeq ($(filter $(EXT),.elf .riscv .s .S),)
$(error Expected .elf, .riscv, .s or .S (got '$(SRC)'))
endif

ifneq ($(filter $(EXT),.elf .riscv),)
ELF := $(SRC)
else
ELF := code.elf
endif

ifeq ($(filter $(EXT),.s .S),)
BUILD_ELF := no
else
BUILD_ELF := yes
endif

all: sim

ifeq ($(BUILD_ELF),yes)
$(ELF): $(SRC)
	$(AS) -march=rv32i $< -o code.o
	$(LD) -m elf32lriscv -Ttext=$(BASE) -o $@ code.o
endif


$(HEX): $(ELF)
	$(OBJCOPY) -O binary $< code.bin
	od -An -v -t x4 -w4 code.bin | tr -d ' ' > $@

$(MIF): $(HEX)
	srec_cat $(HEX) -vmem --line-length 20 -o $(MIF) -mif 32

sim: $(MIF)
	vlog *.v
	vsim -L altera_mf_ver -c -do "run -all;quit" top_tb > log.log

spike: $(ELF)
	spike -l --log-commits --isa=rv32i \
		-m$(INSTRUCTION_START):$(INSTRUCTION_SIZE),$(DATA_START):$(DATA_SIZE),$(MMIO_START):$(MMIO_SIZE) \
		$< 2> spike.log

wave:
	GTK_THEME=$(GTK_THEME) gtkwave top_dump.vcd top.gtkw

clean:
	rm -f code.o code.bin $(HEX) $(MIF) *.vcd log.log spike.log work/ -r
ifeq ($(BUILD_ELF),yes)
	rm -f code.elf
endif

.PHONY: all sim spike dump wave clean
