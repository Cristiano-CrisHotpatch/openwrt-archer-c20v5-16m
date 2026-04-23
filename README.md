# OpenWrt — TP-Link Archer C20 v5 (mod 16MB)

Build automatizado via GitHub Actions do OpenWrt com suporte ao chip de flash
de 16MB soldado no lugar do original de 8MB.

## Resultado esperado

- Overlay (espaço gravável) de ~1,7 MB → **~9 MB**
- Pacotes incluídos: `mwan3`, `nodogsplash`, `tailscale`, `luci`

## Como usar

### 1. Fork este repositório
Clique em **Fork** no canto superior direito do GitHub.

### 2. Disparar o build
No seu fork:
1. Vá em **Actions**
2. Selecione **Build OpenWrt — Archer C20 v5 (16MB)**
3. Clique em **Run workflow** → **Run workflow**

O build leva ~40 minutos.

### 3. Baixar o firmware
Ao final, vá em **Actions → seu build → Artifacts** e baixe
`openwrt-archer-c20v5-16m.zip`.

Dentro do zip você encontrará:
- `*-sysupgrade.bin` → usar para atualizar via LuCI ou sysupgrade
- `*-factory.bin` → para instalação inicial via TFTP (se necessário)

### 4. Instalar via LuCI (sysupgrade)
1. Acesse `http://192.168.1.1` → **System → Backup / Flash Firmware**
2. Desmarque "Keep settings" (recomendado para mudança de layout)
3. Selecione o arquivo `*-sysupgrade.bin`
4. Clique em **Flash image** e aguarde o reboot

### 5. Verificar
```bash
cat /proc/mtd
df -h
```
O overlay deve aparecer com ~9 MB.

## Estrutura do repositório

```
.github/workflows/build.yml          ← workflow do Actions
dts/
  mt7628an_tplink_16m-split-uboot.dtsi  ← layout de partições 16MB
  mt7628an_tplink_archer-c20-v5-16m.dts ← device tree completo
```

## Layout de partições (16MB)

| Partição | Offset | Tamanho |
|----------|--------|---------|
| factory-uboot | 0x000000 | 192 KiB |
| boot | 0x030000 | 128 KiB |
| **firmware** | **0x050000** | **15808 KiB** ← expandido |
| config | 0xFC0000 | 64 KiB |
| rom | 0xFD0000 | 64 KiB |
| romfile | 0xFE0000 | 64 KiB |
| radio | 0xFF0000 | 64 KiB |

## ⚠️ Aviso

Use por sua conta e risco. Feito para uso com chip Winbond W25Q128
soldado no lugar do W25Q64 original.
