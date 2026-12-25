# Bot do Clima

Chatbot para Telegram feito no **n8n** que informa a temperatura atual de qualquer cidade do Brasil. O usuário manda o nome da cidade (e, se quiser, a UF), o workflow consulta a API gratuita da **OpenWeather** e responde com uma mensagem curta:

```
Você:  Belo Horizonte, MG
Bot:   🌤️ A temperatura em Belo Horizonte é de 25°C.
```

Se a cidade não existir ou a API responder com erro:

```
❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR).
```

## Arquivos do repositório

| Arquivo | Descrição |
|---|---|
| `workflow-chatbot-telegram.json` | Workflow exportado do n8n, sem credenciais nem tokens |
| `docker-compose.yml` | Sobe o n8n localmente com Docker (opcional) |
| `.env.example` | Modelo das variáveis de ambiente esperadas |

## Como o workflow funciona

```
Telegram Trigger → Definir Cidade → Consultar OpenWeather → Resposta Válida?
                                                              ├─ sim → Formatar Mensagem → Google Gemini (desativado) → Mensagem Final → Enviar Temperatura
                                                              └─ não → Enviar Erro
```

1. **Telegram Trigger**: recebe as mensagens de texto enviadas ao bot.
2. **Definir Cidade** (Set): grava o texto na variável `queue` já ajustado para a OpenWeather. Remove espaços nas pontas e duplicados, tira os acentos, passa para minúsculas e acrescenta `,br` quando o país não foi informado. Exemplos:
   - `São Paulo, SP` → `sao paulo,sp,br`
   - `  belo   HORIZONTE ,  mg ` → `belo horizonte,mg,br`
   - `Curitiba` → `curitiba,br`
3. **Consultar OpenWeather** (HTTP Request): `GET https://api.openweathermap.org/data/2.5/weather` com *Send Query Parameters* ativado:
   - `q` = `{{ $json.queue }}` (o parâmetro de busca da API se chama `q`; o valor vem da variável `queue`)
   - `units` = `metric` (graus Celsius)
   - `lang` = `pt_br`
   - `appid` = `{{ $env.OPENWEATHER_API_KEY }}`

   O nó retorna a resposta completa (status + corpo) e não interrompe o fluxo em erros HTTP, para que a validação seguinte decida o caminho.
4. **Resposta Válida?** (IF): segue pelo caminho de sucesso somente se o status for `200`, se `main.temp` existir e se o nome da cidade estiver presente. Qualquer outra situação (404, chave inválida, falha de rede, mensagem vazia) vai para **Enviar Erro**.
5. **Formatar Mensagem** (Code): arredonda a temperatura e monta a frase final com o nome da cidade devolvido pela API. É a mensagem determinística, que também funciona como fallback do Gemini.
6. **Google Gemini** (opcional, vem desativado): reescreve a mensagem em tom mais natural.
7. **Mensagem Final** (Code): usa o texto do Gemini se ele estiver ativo e responder no formato `{"message":"...","ok":true}`. Em qualquer outro caso usa a mensagem do passo 5.
8. **Enviar Temperatura** / **Enviar Erro** (Telegram): respondem no mesmo chat que enviou a mensagem.

## Pré-requisitos

- n8n (testado na versão 3.7.6, via Docker ou instalação local)
- Um bot no Telegram criado pelo [@BotFather](https://t.me/BotFather) (comando `/newbot`), que fornece o token
- Uma conta gratuita na [OpenWeather](https://home.openweathermap.org/users/sign_up) e uma API Key ([API Keys](https://home.openweathermap.org/api_keys)). Chaves novas podem levar alguns minutos até ficarem ativas.
- Um endereço **HTTPS público** para o n8n. O Telegram Trigger funciona por webhook, então o Telegram precisa conseguir acessar o n8n pela internet. Localmente dá para usar um túnel como `ngrok http 5678` ou `cloudflared tunnel --url http://localhost:5678`.

## Variáveis de ambiente

| Variável | Uso |
|---|---|
| `OPENWEATHER_API_KEY` | Chave da OpenWeather, lida no nó HTTP Request por `{{ $env.OPENWEATHER_API_KEY }}` |
| `TELEGRAM_BOT_TOKEN` | Token do bot fornecido pelo BotFather, usado na credencial do Telegram |
| `WEBHOOK_URL` | URL pública do n8n (apenas no Docker) |

Para o n8n permitir `$env` nas expressões, a variável `N8N_BLOCK_ENV_ACCESS_IN_NODE` precisa estar como `false`. O `docker-compose.yml` já faz isso.

> Nunca envie o `.env` ou qualquer token real para o repositório. O `.gitignore` já ignora o `.env`.

## Subindo o n8n com Docker (opcional)

```bash
cp .env.example .env      # edite o .env com seus valores
docker compose up -d
```

O n8n fica disponível em `http://localhost:5678`.

Sem Docker, defina as variáveis no terminal antes de iniciar o n8n:

```bash
# Linux / macOS
export OPENWEATHER_API_KEY=sua_chave
export TELEGRAM_BOT_TOKEN=seu_token
export N8N_BLOCK_ENV_ACCESS_IN_NODE=false
export WEBHOOK_URL=https://seu-tunel.exemplo.com/
n8n start
```

```powershell
# Windows (PowerShell)
$env:OPENWEATHER_API_KEY="sua_chave"
$env:TELEGRAM_BOT_TOKEN="seu_token"
$env:N8N_BLOCK_ENV_ACCESS_IN_NODE="false"
$env:WEBHOOK_URL="https://seu-tunel.exemplo.com/"
n8n start
```

## Importando o workflow

1. No n8n, vá em **Workflows → Create Workflow**.
2. No menu `⋯` (canto superior direito), escolha **Import from File...** e selecione `workflow-chatbot-telegram.json`.
3. O workflow **Bot do Clima** abre com os nós do Telegram sinalizados por falta de credencial. Configure-os conforme a próxima seção.

## Configurando as credenciais

### Telegram

1. Abra o nó **Telegram Trigger** e, em *Credential to connect with*, clique em **Create new credential**.
2. No campo **Access Token**, troque para o modo *Expression* e use `{{ $env.TELEGRAM_BOT_TOKEN }}`. Também dá para colar o token direto, mas ele fica salvo apenas no banco do n8n, nunca no JSON exportado.
3. Salve a credencial e selecione a mesma nos nós **Enviar Temperatura** e **Enviar Erro**.

### OpenWeather

Não é preciso criar credencial no n8n. O nó **Consultar OpenWeather** lê a chave da variável de ambiente `OPENWEATHER_API_KEY`. Basta defini-la antes de iniciar o n8n (no `.env`, se estiver usando Docker).

## Executando o chatbot

1. Com as credenciais configuradas, ative o workflow (chave **Active/Publish** no topo do editor). Para testar sem ativar, use **Execute workflow** e mande a mensagem em seguida.
2. No Telegram, abra a conversa com o seu bot e envie uma cidade, por exemplo:

| Mensagem enviada | Resposta esperada |
|---|---|
| `Curitiba, PR` | `🌤️ A temperatura em Curitiba é de 18°C.` |
| `São Paulo,SP,BR` | `🌤️ A temperatura em São Paulo é de 20°C.` |
| `Salvador` | `🌤️ A temperatura em Salvador é de 27°C.` |
| `Belo Horizonta` | `❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR).` |

As temperaturas acima são apenas ilustrativas. O valor real depende do clima no momento da consulta.

## Gemini (opcional)

O nó **Google Gemini** fica entre **Formatar Mensagem** e **Mensagem Final** e vem **desativado**. Assim o workflow funciona sem nenhuma chave do Google e a mensagem enviada é sempre a gerada pelo nó de fallback (**Formatar Mensagem**).

Configuração usada no nó:

- Modelo: `models/gemini-2.5-flash`
- Temperatura: `0.1` (saída praticamente determinística)
- Saída em JSON, em português, no formato `{"message":"...","ok":true}`

Para ativar:

1. Gere uma API Key no [Google AI Studio](https://aistudio.google.com/app/apikey).
2. No n8n, abra o nó **Google Gemini** e crie uma credencial **Google Gemini (PaLM) API** colando a chave no campo **API Key** (o host padrão `https://generativelanguage.googleapis.com` pode ser mantido).
3. Reative o nó (botão de ativar/desativar ou atalho `D` com o nó selecionado) e salve o workflow.

Se o Gemini falhar, ficar sem credencial ou responder fora do formato esperado, o nó **Mensagem Final** usa automaticamente a mensagem do fallback, e o usuário sempre recebe uma resposta.

## Segurança

- O arquivo `workflow-chatbot-telegram.json` não contém tokens, chaves nem IDs de credenciais.
- A chave da OpenWeather é lida em tempo de execução por `$env.OPENWEATHER_API_KEY`.
- O token do Telegram e a chave do Gemini ficam apenas nas credenciais do n8n ou nas variáveis de ambiente.
