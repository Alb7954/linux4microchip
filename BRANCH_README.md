# Branch: adrv9002-pfsoc-debug

**Base**: tag `linux4microchip+fpga-2025.03` (commit `cd122ed21905`)
**Autore**: Alberto Maranzana
**Data creazione**: 2026-02-04

## Scopo

Questo branch contiene le modifiche al kernel Linux per abilitare il supporto del transceiver RF **ADI ADRV9002** sulla piattaforma **Microchip PolarFire SoC** (MPFS Video Kit).

## Modifiche principali

- **Device Tree**: Configurazione ADRV9002 per MPFS Video Kit
- **DMA**: Abilitazione driver AXI-DMAC per RISC-V/PolarFire
- **IIO ADC**: Driver CF_AXI_ADC e ADRV9001/9002 (navassa)
- **IIO Buffer**: Fix cache coherency per piattaforme non-coherent
- **IIO Frequency**: Driver CF_AXI_DDS
- **Firmware**: Profili e firmware per ADRV9002

## Documentazione

- [ADRV9002_Kernel_Modifications.md](ADRV9002_Kernel_Modifications.md) - Riepilogo modifiche e patches
- [IIO_DMA_Cache_Coherency_Fix.md](IIO_DMA_Cache_Coherency_Fix.md) - Fix cache coherency DMA

## Configurazione kernel

```
CONFIG_AXI_DMAC=y
CONFIG_CF_AXI_ADC=y
CONFIG_ADRV9001=y
CONFIG_IIO_BUFFER_DMAENGINE=y
CONFIG_IIO_DMA_BUF_MMAP_LEGACY=y
```

## Origine

Fork da: https://github.com/linux4microchip/linux
Tag base: `linux4microchip+fpga-2025.03`
