# NovaOS

Desktop estilo macOS (Ubuntu 24.04 + interface NovaOS). ISO instalável, BIOS + UEFI.

## Como baixar a ISO

A pasta `iso/` tem a ISO dividida em partes (`NovaOS.iso.part-00`, `-01`, ...). Baixe **todas** e junte:

**Windows (Prompt de Comando, na pasta dos arquivos):**
```
copy /b NovaOS.iso.part-* NovaOS.iso
```
**Linux/macOS:**
```
cat NovaOS.iso.part-* > NovaOS.iso
```

Confira o SHA-256 do arquivo final:
`95647a86cfb24dbc67ae8c3f79f71c323a13a7dfea997377450b622a3bb0b115`

Depois grave num pendrive com Rufus ou balenaEtcher.
