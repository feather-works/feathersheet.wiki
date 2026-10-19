## Idioma das funções

Os nomes das funções seguem o idioma da interface (**Configurações → Aparência → Idioma**): em português, `=SOMA(A1:A3)`, `=PROCV(…)`, `=SE(…)`. Os nomes em inglês também são aceitos.

## Separadores

- Em português, os argumentos são separados por **ponto e vírgula**: `=SE(A1>0;"sim";"não")`.
- A **vírgula é decimal**: `1,5`.

## O que existe

- As **520 funções do Excel** — catálogo completo em [`FUNCOES.md`](https://github.com/FeatherOffice/feathersheet/blob/main/docs/funcionalidades/FUNCOES.md) e limites conhecidos em [`FUNCOES-FALTANTES.md`](https://github.com/FeatherOffice/feathersheet/blob/main/docs/planejamento/FUNCOES-FALTANTES.md).
- **Matrizes dinâmicas** que derramam para as células vizinhas (`FILTRO`, `ÚNICO`, `CLASSIFICAR`, `SEQUÊNCIA`…), com `#SPILL!` quando a área está ocupada.
- `LAMBDA`, funções voláteis, intervalos nomeados e referência estruturada de tabela (`=SOMA(Tabela1[Valor])`).
- **Referência entre abas**: `Dados!A1`, `'Meu Plano'!B2`.
- **Referência a outro arquivo**: `=[Vendas.fshz]Dados!A1`. Com os dois arquivos abertos, o valor acompanha as mudanças.

## Entender um erro

- Na aba **Fórmulas**, *Avaliar fórmula* mostra o cálculo passo a passo, e *Rastrear precedentes/dependentes* desenha de onde vem e para onde vai cada valor.
- **F1** abre a Ajuda já com a descrição e exemplos de cada função.
