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
`ac0869d4823dce36737e19b4aafc6e7d987b5147dddbbfd9b725eab7b804d6e0`

Depois grave num pendrive com Rufus ou balenaEtcher.

## Versão leve (721,8 MB)

ISO reduzida (era 1,4 GB), instalação de ~2,0 GB. Navegador: Firefox (clique no 🦊 do Dock; na primeira vez baixa o pacote oficial da Mozilla, ~80 MB, com verificação SHA-512 — precisa de internet).
