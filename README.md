# Bot de Clima no Telegram com n8n

Chatbot no Telegram, feito com n8n, que informa a temperatura atual de qualquer cidade do Brasil. O usuário envia o nome da cidade, o workflow consulta a API gratuita da OpenWeather e devolve uma mensagem curta e amigável.

## Fluxo

1. **Telegram Trigger**: recebe a mensagem de texto do usuário.
2. **Edit Fields**: captura o texto e cria a variável `queue`, sem espaços extras, em minúsculas e sem acentos. Também guarda `chatId` e `rawText`.
3. **HTTP Request**: consulta `https://api.openweathermap.org/data/2.5/weather` com `q` (a variável `queue`), `units=metric`, `lang=pt_br` e `appid` (variável de ambiente `OPENWEATHER_API_KEY`). A opção "Never Error" fica ligada para o erro 404 chegar ao If.
4. **If**: valida se o retorno tem `cod = 200` e o campo `main.temp`.
   - **true**: o node Code monta a mensagem com a cidade e a temperatura arredondada.
   - **false**: o node Edit Fields1 monta a mensagem de erro.
5. **Send a text message**: envia a resposta ao usuário no Telegram.

Exemplos de resposta:
- Sucesso: `☀️ A temperatura em Belém é de 31°C, com céu limpo.`
- Erro: `❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR).`

## Pré-requisitos

- n8n em execução (por exemplo, via Docker).
- Bot do Telegram criado no [@BotFather](https://t.me/BotFather), com o token em mãos.
- Conta na [OpenWeather](https://home.openweathermap.org/users/sign_up) e uma chave de API em https://home.openweathermap.org/api_keys.

## Como importar o workflow

1. No n8n, abra **Workflows** e use **Import from File**.
2. Selecione o arquivo `workflow-chatbot-telegram.json`.
3. O arquivo não traz tokens nem chaves. Configure as credenciais abaixo antes de ativar.

## Credenciais e variáveis

| Variável | Onde é usada |
|---|---|
| `OPENWEATHER_API_KEY` | Parâmetro `appid` do HTTP Request, lida por `{{ $env.OPENWEATHER_API_KEY }}` |
| `TELEGRAM_BOT_TOKEN` | Credencial **Telegram API** do n8n |

### Telegram
1. Em **Credentials → New**, escolha **Telegram API** e cole o token do BotFather em `TELEGRAM_BOT_TOKEN`.
2. Nos nodes **Telegram Trigger** e **Send a text message**, selecione essa credencial.

### OpenWeather
Defina a variável de ambiente `OPENWEATHER_API_KEY` no container do n8n.

Exemplo no `docker-compose.yml`, em todos os serviços do n8n (editor e worker, se usar modo queue):

```yaml
environment:
  - OPENWEATHER_API_KEY=${OPENWEATHER_API_KEY}
```

Depois, recrie os containers para a variável ser lida. Para o `$env` funcionar nas expressões, mantenha `N8N_BLOCK_ENV_ACCESS_IN_NODE=false`.

## Como executar

1. Salve e ative (publique) o workflow.
2. Não use o botão "Executar fluxo de trabalho" com o workflow ativo, porque o Telegram não aceita teste e produção ao mesmo tempo.
3. Envie ao bot o nome de uma cidade, por exemplo `Belém`, `Manaus` ou `São Paulo,SP,BR`.
4. Resposta esperada: `☀️ A temperatura em <cidade> é de <valor>°C, com <descrição>.`
5. Teste o erro com uma cidade inexistente, como `Xyzlandia`. Resposta esperada: a mensagem de erro com o formato correto.

## Segurança

- O JSON exportado não contém tokens nem chaves. Use apenas a variável de ambiente e a credencial do n8n.
- Não suba arquivos `.env` ou qualquer arquivo com segredos reais para o repositório.
