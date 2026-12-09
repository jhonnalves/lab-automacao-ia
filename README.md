> **Este laboratório evoluiu para a Clara:** [github.com/jhonnalves/clara-agente-whatsapp](https://github.com/jhonnalves/clara-agente-whatsapp)

# Lab Automação IA

Laboratório de automação para construir uma base reutilizável de atendimento automatizado por WhatsApp, usando n8n, Evolution API e modelos de IA. O projeto roda localmente em Docker e está em desenvolvimento: a recepção das mensagens já funciona, e a resposta pelo agente de IA ainda não.

## Como funciona

```text
WhatsApp
   ↓
Evolution API
   ↓
webhook
   ↓
n8n
   ↓
extração de dados (mensagem e número)
   ↓
agente de IA            ← em desenvolvimento
   ↓
resposta no WhatsApp    ← ainda não implementada
```

## Status

Os últimos testes com mensagens reais foram em agosto de 2026.

### O que já funciona

- Infraestrutura em Docker: n8n, Evolution API, PostgreSQL, Redis e painel da Evolution.
- Mensagens do WhatsApp chegando ao n8n por webhook, pelo evento `MESSAGES_UPSERT`.
- Extração do texto da mensagem e do número do remetente.

### O que está em desenvolvimento

- **Agente de IA respondendo no WhatsApp.** O agente já está no fluxo, mas ainda não concluiu nenhuma execução nos testes registrados, e o fluxo ainda não tem a etapa que envia a resposta de volta.
- **Causa da parada nos testes.** Todas as 30 execuções com o agente falharam por limite de uso (*rate limit*) do modelo gratuito no OpenRouter. Durante essas falhas, troquei o modelo no fluxo, mas salvei sem publicar, então a versão em produção continuou usando o modelo antigo.

## Tecnologias

- Docker e Docker Compose
- n8n 2.32.6
- Evolution API 2.3.7
- PostgreSQL 15 e Redis 8
- OpenRouter, para acesso a modelos de IA
- WSL 2 com Ubuntu, no ambiente de desenvolvimento

## Estrutura

```text
.
├── docker-compose.n8n.yml        # n8n
├── docker-compose.evolution.yml  # Evolution API, painel, PostgreSQL e Redis
├── evolution-manager/            # Imagem do painel com nginx ajustado
├── workflows/
│   └── atendimento-whatsapp.json # Fluxo do n8n, sem credenciais
└── .env.example                  # Variáveis de ambiente necessárias
```

## Como rodar

É preciso ter o Docker Desktop instalado.

1. Copie o arquivo de variáveis e preencha o `.env`:

   ```bash
   cp .env.example .env
   ```

   | Variável | Valor |
   | --- | --- |
   | `N8N_HOST_PORT` | `8080` |
   | `AUTHENTICATION_API_KEY` | Uma chave forte, criada por você |
   | `DATABASE_PROVIDER` | `postgresql` |
   | `DATABASE_CONNECTION_URI` | URL do PostgreSQL, com o host `evolution-postgres`, a porta `5432` e o parâmetro `?schema=evolution_api` |
   | `DATABASE_CONNECTION_CLIENT_NAME` | `evolution_exchange` |
   | `CACHE_REDIS_ENABLED` | `true` |
   | `CACHE_REDIS_URI` | `redis://evolution-redis:6379/6` |
   | `CACHE_REDIS_TTL` | `604800` |
   | `CACHE_REDIS_PREFIX_KEY` | `evolution` |
   | `CACHE_REDIS_SAVE_INSTANCES` | `false` |
   | `POSTGRES_DATABASE`, `POSTGRES_USERNAME`, `POSTGRES_PASSWORD` | Nome do banco, usuário e senha, os mesmos usados na URL |

2. Suba os serviços:

   ```bash
   docker compose -f docker-compose.evolution.yml up -d --build
   docker compose -f docker-compose.n8n.yml up -d
   ```

3. No n8n (`http://localhost:8080`), importe `workflows/atendimento-whatsapp.json`, crie uma credencial do OpenRouter, defina o caminho do nó Webhook e publique o fluxo.

4. No painel da Evolution (`http://localhost:3000`), crie uma instância, conecte o WhatsApp pelo QR Code e configure o webhook com o evento `MESSAGES_UPSERT`, usando o endereço abaixo:

   ```text
   http://host.docker.internal:8080/webhook/SEU-CAMINHO
   ```

Esse endereço foi testado com Docker Desktop. Em Docker no Linux, sem Docker Desktop, a comunicação entre os containers precisa de outra configuração.

## O que aprendi

- **Porta interna e externa:** o n8n escuta na porta 5678 dentro do container, e o mapeamento `8080:5678` o expõe na 8080 da máquina. Quem acessa de fora do container precisa usar a porta externa.
- **Container falando com a máquina:** dentro de um container, `localhost` é o próprio container. Para a Evolution alcançar o n8n, usei `host.docker.internal`.
- **Salvar não é publicar:** alterações salvas no n8n não entram em produção até o fluxo ser publicado. Foi isso que manteve o modelo antigo em uso depois da troca.
- **Limites de modelos gratuitos:** o plano gratuito pode bloquear chamadas por limite de uso, e um atendimento real precisa prever essa falha.
- **Formato real dos dados:** as expressões de extração precisam seguir exatamente o JSON recebido no webhook, como `body.data.key.remoteJid`.
- **Sessão do WhatsApp:** depois de muito tempo desligada, a sessão pode ser encerrada, e é preciso ler o QR Code de novo.
- **Segredos fora do código:** senhas e chaves ficam no `.env`, e os fluxos são exportados sem credenciais antes de ir para o repositório.

## Próximos passos

- Publicar o fluxo com um modelo que atenda ao volume de testes.
- Adicionar a etapa que envia a resposta do agente pelo WhatsApp.
- Tratar falhas do modelo, com nova tentativa e mensagem alternativa.
- Dar memória de conversa ao agente.
- Tratar mensagens que não são texto simples, como áudio e imagem.
- Publicar em um VPS com HTTPS e credenciais próprias do servidor.

## Autor

Veja outros projetos no meu perfil: [github.com/jhonnalves](https://github.com/jhonnalves)
