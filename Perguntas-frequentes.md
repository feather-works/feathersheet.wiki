**Preciso de conta ou internet?**
Não. Tudo roda no seu computador: sem conta, login, telemetria ou servidor.

**Abre planilhas grandes?**
Sim: até 100 milhões de linhas, com `.csv` e `.parquet` grandes e cálculo em paralelo. Para arquivos que você reabre sempre, salve em `.fshz`: abre bem mais rápido que o `.xlsx`, porque guarda os resultados das fórmulas.

**Abro e gravo .xlsx?**
Sim. Recursos do Excel que o app ainda não tem ficam listados na [comparação com o Excel](https://github.com/FeatherOffice/feathersheet/blob/main/docs/planejamento/PARIDADE-EXCEL.md).

**Por que meu .xlsx não salva sozinho?**
O salvamento automático vale só para `.fshz`. O `.xlsx` fica protegido pela recuperação automática; use *Salvar como…* em `.fshz` para ter os dois. Veja [[Primeiros passos]].

**A fórmula com vírgula deu erro.**
Em português o separador de argumentos é `;` e a vírgula é decimal. Veja [[Fórmulas]].

**Tem para macOS?**
Ainda não.

**Encontrei um defeito.**
Abra uma [issue](https://github.com/FeatherOffice/feathersheet/issues/new) dizendo o que fez, o que esperava e o que aconteceu. O **F12** mostra o console com o tempo e os erros de cada ação, e ajuda a anexar detalhes.
