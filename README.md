# Análise de Ads no Claude

Um pacote de prompts em português que transforma o Claude num analista de tráfego pago. Você conecta sua conta (ou cola os dados) e o Claude audita: diagnóstico de CPA, caça-desperdício, fadiga de criativo, auditoria de conta, relatório pro cliente e mais.

É uma ferramenta de auditoria e análise. O Claude lê seus dados, diagnostica e recomenda. Aplicar mudança na campanha continua com você, no gerenciador. Tudo aqui roda em modo de leitura, do jeito seguro.

Feito pra rodar dentro de um Projeto do Claude (claude.ai). Sem plataforma própria, sem mensalidade, sem dashboard. Você no controle dos seus dados.

## Por onde começar

1. Primeiro, conecte sua conta de anúncios ao Claude. O passo a passo está no arquivo COMO-CONECTAR.md deste repositório. Leva uns 3 minutos pela via mais fácil. (Se preferir, dá pra pular e só colar os dados na mão, também funciona.)
2. No Claude (claude.ai), crie um Projeto. Fica na barra lateral esquerda, em Projetos, Criar Projeto. Dê um nome tipo "Análise de Tráfego".
3. Em Conhecimento do Projeto, suba os arquivos .md da pasta skills/ que você quer usar. Pode subir todos.
4. Abra uma conversa nova dentro do Projeto.
5. Peça a análise que quer. Se a conta estiver conectada, o Claude puxa os dados sozinho. Se não, cole o CSV exportado da sua conta.

## O que tem aqui

Cada arquivo da pasta skills/ é uma análise:

- **diagnostico-cpa**: descobre o que fez seu custo por aquisição mudar
- **caca-desperdicio**: acha onde a verba está sendo queimada e sugere as exclusões
- **fadiga-criativo**: detecta criativos cansados antes do ROAS cair
- **auditoria-meta**: raio-x completo da conta de Meta Ads, com nota de saúde
- **auditoria-google**: raio-x completo da conta de Google Ads, com nota de saúde
- **planejador-budget**: modela o que acontece com o CPA em diferentes níveis de verba
- **analise-concorrente**: desmonta a estratégia de anúncios de um concorrente
- **teste-ab**: desenha e analisa testes A/B com significância estatística
- **relatorio-cliente**: gera o resumo executivo pra mandar pro cliente ou chefe
- **gerador-utm**: cria links UTM consistentes e padronizados
- **sobreposicao-publico**: acha públicos do Meta competindo entre si
- **mineracao-termos**: garimpa termos de busca do Google e sugere oportunidades e negativas

E o COMO-CONECTAR.md, com o guia de integração da conta.

## Requisito

Claude Pro ou superior (pra ter acesso a Projetos e conectores).

## Segurança

Conecte a conta só por vias oficiais (conector oficial da Meta ou serviços que usam a API oficial, como Porter). Nunca use automação de navegador ou scraping, que vai contra as regras das plataformas. Mantenha tudo em leitura: o Claude analisa e recomenda, você decide e aplica.

## Quem fez

Montado por Rafael Berezuk. Uso livre. Se te ajudou, deixa uma estrela e me marca lá no Instagram (@rafaelberezuk).
