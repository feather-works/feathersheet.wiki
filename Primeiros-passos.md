Na primeira abertura, a janela **Primeiros passos** pede seu nome (vai como autor dos comentários e nas propriedades do arquivo), explica o salvamento e deixa escolher idioma, tema e cor de destaque. Ela continua no menu **Ajuda → Primeiros passos**, e tudo pode ser mudado depois em **Configurações**.

## Arquivos que o app abre

| Formato | Abre | Grava | Observação |
|---|---|---|---|
| `.fshz` | ✔ | ✔ | formato próprio: menor, abre muito mais rápido e guarda os resultados das fórmulas |
| `.xlsx` | ✔ | ✔ | cores do tema, formas, imagens e gráficos |
| `.xlsm` | ✔ | | as macros VBA são convertidas para JavaScript (veja [[Macros]]) |
| `.csv` | ✔ | ✔ | milhões de linhas sem travar a janela |
| `.parquet` | ✔ | | |

## Salvar e recuperar

- **Ctrl+S** salva; **Ctrl+Shift+S** é *Salvar como…*.
- O **salvamento automático** grava apenas arquivos `.fshz` que já foram salvos uma vez.
- Uma planilha nova, ou um `.xlsx`, `.csv` ou `.parquet` aberto, fica protegido pela **recuperação automática**: se o computador desligar, a planilha volta pela tela inicial. Para ter o salvamento automático, use *Salvar como…* em `.fshz`.

## Para onde ir depois

- **F1**: Ajuda com busca
- **Alt+F11**: editor de macros
- **F12**: Monitor (memória, console e o tempo de cada ação)
- [[Atalhos]] · [[Fórmulas]]
