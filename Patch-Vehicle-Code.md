## How it works

SAIC/MG uses a single launcher APK (`com.saicmotor.launcher`) across multiple platforms. At runtime, the app reads a system property (`ro.product.carmode`) to determine which UI variant to load. On the MG4 SE this returns model code `0x45`, which selects the EH32-specific layout. The AS33 (MG HS EV) uses model code `0x881` and gets a visually modern UI with different card layouts and additional features. CarModel location: `smali/saicmotor/carapi/constant/CarModel`.

## Patches applied to `CarModel`

| Method | Original behaviour | Patched to |
|---|---|---|
| `getCarModelByGetProperty()` | reads `ro.product.carmode`, returns `0x45` on EH32 | hardcoded `0x881` (AS33) |
| `isAS33Project()` | compares model against AS33 code list | always `true` |
| `isAS33HMI()` | compares model against AS33 HMI list | always `true` |
| `isAS33HevProject()` | checks for AS33 HEV variant | always `false` |
| `isAS33PProject()` | checks for AS33 Plus variant | always `false` |
| `isEh32Project()` | checks for `0x45` | always `false` |
| `isEh32EUUKProject()` | checks for `0x45` + EU region | always `false` |
| `isEh32euuk()` | checks for `0x45` + region | always `false` |
| `isEh32euukMce24Cr()` | checks for `0x45` + year variants | always `false` |
| `isEh32Aus()` | checks for `0x45` + AU market | always `false` |
| `isEh32Israel()` | checks for `0x45` + IL market | always `false` |
| `isAS28Project()` | checks for `0xab`/`0xac` | always `false` |
| `isAS32Project()` | checks for `0xaf`/`0xae` | always `false` |
| `isIP42Project()` | checks for `0x84` | always `false` |
| `isIS31Project()` | checks for IS31 codes | always `false` |
| `isUseHardKeyApp()` | checks for platforms with hardware key service | always `false` (EH32 lacks AS33 HardKeyService) |