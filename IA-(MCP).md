O FeatherSheet traz um servidor **MCP** (Model Context Protocol), que deixa uma IA instalada no seu computador — como o Claude Code ou o Claude Desktop — ler, escrever, ordenar, filtrar e conferir planilhas.

## Ligar

1. Abra **Configurações → IA (MCP)** e ligue o canal. Lá também dá para deixar a IA **somente leitura**, e a lista mostra o que ela pode fazer.
2. A mesma tela mostra o comando pronto para copiar, com o caminho do seu executável:

   **Claude Code**
   ```sh
   claude mcp add feathersheet -- "/caminho/do/feathersheet" --mcp
   ```

   **Outros clientes (JSON)**
   ```json
   { "mcpServers": { "feathersheet": { "command": "/caminho/do/feathersheet", "args": ["--mcp"] } } }
   ```

## Como funciona

- **Com o app aberto**, a IA age na planilha da tela, e **cada pedido é um Ctrl+Z**.
- **Sem o app**, ela abre e grava arquivos diretamente.
- A IA nunca recebe a planilha inteira: ela vê a estrutura, amostras e estatísticas por coluna, e as contas pesadas (filtrar, agrupar, somar) são feitas pelo FeatherSheet.

## Privacidade

O canal é local; o FeatherSheet não envia nada. O que chega à IA depende do serviço de IA que **você** escolheu usar.
