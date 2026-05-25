# Como conectar sua conta de anúncios ao Claude

Antes de usar os prompts de análise, vale conectar sua conta de anúncios direto ao Claude. Assim ele puxa os dados ao vivo e você não precisa ficar exportando planilha toda vez. Esse guia mostra como.

Importante: tudo aqui é pra LEITURA e AUDITORIA. A ideia é o Claude analisar seus dados e te dar recomendações, não operar a conta no seu lugar. Mantenha sempre em modo somente-leitura. Aplicar mudança de campanha continua sendo decisão sua, no gerenciador.

## Requisito

Claude Pro ou superior. O recurso de conectores personalizados é dos planos pagos.

## Caminho 1: o mais fácil (conector pronto, uns 3 minutos)

Existem serviços que já deixam a conexão pronta, é só autorizar. O Porter Metrics é um dos mais simples e tem plano gratuito pra testar. Funciona pra Google Ads e Meta Ads.

Passo a passo:

1. Crie uma conta no Porter Metrics e conecte sua conta de anúncios lá dentro (Google e/ou Meta). O plano gratuito já dá pra testar de ponta a ponta.
2. Copie a URL do MCP do Porter: mcp.portermetrics.com/mcp
3. No Claude.ai, clique no seu perfil (canto superior direito), vá em Configurações.
4. Abra a aba Conectores.
5. Role até o fim e clique em Adicionar conector personalizado.
6. Cole a URL do MCP e clique em salvar.
7. O Claude vai abrir uma tela de autorização (OAuth). Autorize o acesso à sua conta.

Pronto. A partir daí o Claude consegue puxar os dados da sua conta direto na conversa.

## Caminho 2: o oficial da Meta (gratuito)

Em abril de 2026 a Meta lançou o conector oficial dela. É gratuito e é o mais seguro, porque é a própria Meta. A configuração é um pouco mais técnica (envolve colar a URL do servidor e passar pelo login OAuth), e o acesso está sendo liberado aos poucos, então pode ser que ainda não esteja disponível pra todas as contas.

O servidor oficial da Meta fica em mcp.facebook.com/ads. O processo é o mesmo da aba Conectores do Claude: adicionar conector personalizado, colar a URL, autorizar.

Pro Google Ads, o caminho oficial equivalente também existe, ou você usa o Porter do Caminho 1, que cobre os dois.

## Caminho 3: sem conectar nada (colando os dados)

Se você não quiser conectar agora, tudo funciona do mesmo jeito colando os dados na mão: exporte o relatório da sua conta em CSV (ou tire prints) e cole na conversa do Claude. Os prompts rodam igual. É o jeito mais simples pra começar hoje, e depois você evolui pra conexão automática quando quiser.

## Aviso de segurança (leia, é importante)

Conecte sua conta apenas por vias oficiais: o conector oficial da Meta, ou serviços estabelecidos que usam a API oficial (como Porter). Nunca use ferramentas que automatizam o navegador ou fazem scraping do gerenciador, porque isso vai contra as regras das plataformas e pode colocar sua conta em risco.

Mantenha as conexões em modo somente-leitura. Use o Claude pra analisar e recomendar. Qualquer mudança de orçamento ou campanha, faça você mesmo no gerenciador, depois de revisar a recomendação. Análise é o que economiza seu tempo. A decisão final é sua.
