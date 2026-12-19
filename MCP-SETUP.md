# MCPs do projeto

O arquivo `.mcp.json` registra 20 servidores MCP open source. Todos rodam localmente e não têm mensalidade.

## Pré-requisitos

- Node.js (`npx`) e `uv` (`uvx`) instalados.
- Docker, apenas para o servidor `github` e para subir o Crawl4AI e o SearXNG.

## Variáveis de ambiente (todas opcionais)

| Variável | Para quê |
|---|---|
| `GITHUB_PERSONAL_ACCESS_TOKEN` | Token do GitHub (grátis) para o servidor `github` |
| `DATABASE_URI` | String de conexão Postgres/Supabase para o `postgres` |
| `SEARXNG_URL` | URL da instância SearXNG (padrão `http://localhost:8080`) |
| `OBSIDIAN_VAULT` | Caminho do vault Obsidian (padrão `./vault`) |
| `EXCEL_FILES_PATH` | Pasta dos arquivos `.xlsx` (padrão `./excel-files`) |
| `MEMORY_FILE_PATH` | Arquivo da memória (padrão `./.memory/memory.jsonl`) |

## Serviços que precisam estar rodando

- **crawl4ai**: `docker run -d -p 11235:11235 unclecode/crawl4ai:latest`. O MCP responde em `/mcp/sse`.
- **searxng**: suba uma instância própria (imagem `searxng/searxng`) com o formato JSON habilitado.
- **whisper**: instale `whisper-cli` ou `whisper.cpp`. Com `WHISPER_PROVIDER=local` nada é enviado à OpenAI.

## Pontos de atenção

- **charts** (`@antv/mcp-server-chart`): por padrão renderiza em serviço hospedado pela AntV, então os dados do gráfico saem da máquina. Para dados de cliente, use a opção de servidor de renderização privado descrita no README do pacote.
- **excalidraw**, **whisper** e **obsidian** são projetos de comunidade, menores que os oficiais. Revise o repositório antes de usar com dados sensíveis.
- **markitdown-mcp** ainda está em versão alpha (`0.0.1a9`).
- **postgres** está em modo `restricted` (somente leitura). Troque para `unrestricted` só em ambiente de teste.
- Revise sempre as permissões que cada servidor pede na primeira execução.
