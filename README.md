# Análise de Ads no Claude

Um pacote de prompts em português que transforma o Claude num analista de tráfego pago. Você cola os dados da sua conta (ou conecta via MCP) e o Claude roda a análise: diagnóstico de CPA, caça-desperdício, fadiga de criativo, auditoria de conta, relatório pro cliente e mais.

Feito pra rodar dentro de um Projeto do Claude (claude.ai). Sem plataforma, sem mensalidade, sem dashboard. Você no controle dos seus dados.

## Como usar

1. Crie um Projeto no Claude (claude.ai, sidebar esquerda, Projetos, Criar Projeto). Dê um nome tipo "Análise de Tráfego".
2. Em Conhecimento do Projeto, suba os arquivos `.md` deste repositório que você quer usar.
3. Abra uma conversa nova dentro do Projeto.
4. Exporte os dados da sua conta de ads (Google Ads ou Meta Ads Manager) em CSV, ou tire prints, e cole na conversa.
5. Peça a análise que você quer. O Claude lê o prompt do conhecimento do projeto e roda.

Sem precisar de export toda vez, dá pra conectar via MCP (acesso de leitura direto à conta). Mas funciona perfeitamente só colando os dados, que é o jeito mais simples pra começar.

## O que tem aqui

Cada arquivo é uma análise:

- **diagnostico-cpa** está em: descobre o que fez seu custo por aquisição mudar
- **caca-desperdicio** está em: acha onde a verba está sendo queimada sem retorno
- **fadiga-criativo** está em: detecta criativos cansados antes do ROAS cair
- **auditoria-meta** está em: raio-x completo da conta de Meta Ads
- **auditoria-google** está em: raio-x completo da conta de Google Ads
- **planejador-budget** está em: modela o que acontece com o CPA em diferentes níveis de verba
- **analise-concorrente** está em: desmonta a estratégia de anúncios de um concorrente
- **teste-ab** está em: desenha e analisa testes A/B com significância estatística
- **relatorio-cliente** está em: gera o resumo executivo pra mandar pro cliente ou chefe
- **gerador-utm** está em: cria links UTM consistentes e padronizados
- **sobreposicao-publico** está em: acha públicos do Meta competindo entre si
- **mineracao-termos** está em: garimpa termos de busca do Google atrás de oportunidade e desperdício

## Requisito

Claude Pro ou superior (pra ter acesso a Projetos).

## Quem fez

Montado por Rafael Berezuk. Uso livre. Se te ajudou, me marca lá no Instagram (@rafaelberezuk).
