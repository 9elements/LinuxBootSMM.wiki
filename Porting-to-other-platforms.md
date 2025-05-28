While LinuxBootSMM in its current form is rather platform independent, it heavily relies on coreboot providing register definitions for some of the higher level features. In its current state, LinuxBootSMM implements two higher level SMM specific features, enabling and disabling ACPI[[1]](#1). The ACPI related registers are platform dependent, and are provided by coreboot to the LinuxBootSMM SMI handler in coreboot tables.

## Currently supported platforms

## Other higher level features to be implemented

## References
<a id="1">[1]</a> [Advanced Configuration and Power Interface (ACPI) Specification](https://uefi.org/htmlspecs/ACPI_Spec_6_4_html/)
