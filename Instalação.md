## Baixar

| Sistema | Arquivo | Como instalar |
|---|---|---|
| **Windows 10/11** | [FeatherSheet-windows-x64.exe](https://github.com/FeatherOffice/feathersheet/releases/latest/download/FeatherSheet-windows-x64.exe) | abra o instalador (não pede administrador) |
| **Linux** (Ubuntu, Debian, Mint…) | [feathersheet-linux-amd64.deb](https://github.com/FeatherOffice/feathersheet/releases/latest/download/feathersheet-linux-amd64.deb) | `sudo apt install ./feathersheet-linux-amd64.deb` |
| **Linux** (qualquer distribuição) | [feathersheet-linux-x86_64.tar.gz](https://github.com/FeatherOffice/feathersheet/releases/latest/download/feathersheet-linux-x86_64.tar.gz) | extraia e rode `./instalar.sh` |
| **macOS** | — | ainda não disponível |

As somas de verificação (`SHA256SUMS`) e as versões anteriores ficam na [página de versões](https://github.com/FeatherOffice/feathersheet/releases).

## Atualizar

Baixe o arquivo novo e instale por cima: o `apt` e o instalador do Windows substituem a versão anterior. Na primeira abertura depois de atualizar, a janela **O que há de novo** mostra as mudanças (ela também fica no menu **Ajuda**).

## Compilar a partir do código

```sh
git clone https://github.com/FeatherOffice/feathersheet
cd feathersheet/crates/feathersheet-gui
cargo run --release
```

No Linux são necessárias as bibliotecas de janela do sistema: `libxkbcommon`, `libwayland` ou `libx11`, e `libfontconfig`.
