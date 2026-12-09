# AI Daily Digest Bot

> Bot self-hosted que coleta notícias, papers e repositórios sobre IA, resume e pontua cada item com um LLM local (Ollama) e envia um digest diário em português pelo Telegram.

![Python 3.11](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square)
![Licença MIT](https://img.shields.io/github/license/gustavo-mazur/daily-digest-ai-bot?style=flat-square)

## O problema e a abordagem

Acompanhar IA exige ler muitas fontes todo dia, e a maior parte é ruído. O bot faz essa triagem: coleta de várias fontes, extrai o texto, pede a um modelo local um resumo e uma análise estruturada, atribui uma nota de atenção e manda só o que passa do corte. Tudo roda na própria máquina (Docker Compose), sem API paga de LLM.

## Como funciona

```mermaid
flowchart LR
    B[Celery Beat, 07:00] --> C[collect: RSS, arXiv, GitHub, YouTube, Twitter]
    C --> E[extract: Trafilatura, Jina AI, Crawl4AI]
    E --> A[analyze e summarize: Ollama]
    A --> S[score: notas, correlação entre fontes, tendências]
    S --> D[dispatch: Telegram]
    S --> DB[(SQLite)]
    R[(Redis: filas, cache e DLQ)] --- C
```

- **Coletores** (`src/collectors/`): feeds de blogs oficiais e técnicos, arXiv (`cs.AI`), GitHub, canais do YouTube e Twitter (RSSHub ou API). As fontes e a autoridade de cada uma ficam em `config/feeds.yaml`.
- **Análise** (`src/processors/`): o modelo devolve JSON com categoria, entidades, resumo e critérios como profundidade técnica, novidade, adoção e risco de ruído. Os prompts estão em `config/prompts.yaml`.
- **Pontuação:** nota de 0 a 10 e faixas de atenção (S, A, B, C), com correlação entre fontes, clusters de assuntos, velocidade de estrelas de repositórios e um grafo de conhecimento de entidades.
- **Resiliência:** filas com Celery e Redis, retry, circuit breaker e DLQ para artigos que falham.
- **Observabilidade:** logs JSON, métricas por contador e `GET /health` na porta 18080.

## Stack e decisões

| Escolha | Por quê |
|---|---|
| Ollama com `qwen2.5:3b` por padrão | Modelo pequeno, definido em `.env.example`; troca por variável `OLLAMA_MODEL`. |
| Celery e Redis | Etapas independentes e assíncronas, e a de resumo isolada num worker de GPU com concorrência 1. |
| SQLite | Armazenamento local sem servidor para o histórico de artigos e o grafo. |
| python-telegram-bot | Entrega e comandos administrativos no mesmo canal. |

## Como rodar

Requer Docker e Docker Compose. O `docker-compose.yml` reserva uma GPU NVIDIA para o Ollama e para o worker de resumo, e o mínimo recomendado de memória é 8 GB de RAM. O funcionamento sem GPU não foi testado.

```bash
git clone https://github.com/gustavo-mazur/daily-digest-ai-bot.git
cd daily-digest-ai-bot
cp .env.example .env     # preencha TELEGRAM_BOT_TOKEN e ADMIN_CHAT_ID
bash scripts/setup.sh    # no Windows: .\scripts\setup.ps1
docker-compose ps        # ou docker compose ps
curl http://localhost:18080/health
```

Variáveis principais do `.env`:

| Variável | Para quê |
|---|---|
| `TELEGRAM_BOT_TOKEN` | Token do bot, criado no @BotFather |
| `ADMIN_CHAT_ID` | Seu ID no Telegram, para os comandos de administrador |
| `OLLAMA_API_URL`, `OLLAMA_MODEL` | Endereço e modelo do Ollama |
| `REDIS_URL`, `SQLITE_DB_PATH` | Fila e banco |
| `MIN_SCORE_THRESHOLD` | Nota mínima para um item entrar no digest |
| `TWITTER_*` | Opcionais, só para a coleta no Twitter |

Nunca versione o `.env`. O digest sai todo dia às 7h (fuso `America/Sao_Paulo`).

## Comandos do bot

| Comando | O que faz | Acesso |
|---|---|---|
| `/start` | Boas-vindas e ajuda | Público |
| `/status` | Último digest e estatísticas de hoje | Público |
| `/fetch` | Dispara o pipeline completo agora | Qualquer usuário (o código não checa admin neste comando) |
| `/test` | Envia um digest imediato | Admin |
| `/retry_failed` | Devolve artigos da DLQ para a extração | Admin |

## Testes

```bash
python -m pytest tests/ -v --cov=src
```

## Limitações conhecidas

- A coleta do Twitter depende de credenciais e permissões da API: o registro `engine_implementation_errors.md` documenta uma falha 401 nessa coleta, e o estado atual não foi reverificado.
- O resumo com LLM foi pensado para GPU NVIDIA.

## Licença

MIT. Veja [`LICENSE`](LICENSE).
