# User Stories - Esteira de Qualidade Automatizada para os 30 Simuladores

## 1. Catálogo de Produtos Monitorados
**US-001**: Como desenvolvedor, eu quero cadastrar o catálogo de produtos monitorados (Hub, jogos, PJE Nuvem) com URL e criticidade, para que o sistema saiba quais simuladores testar e com que prioridade.

**Critérios de Aceite:**
- [ ] Lista de produtos com campos: nome, URL, tipo (Hub/jogo/PJE Nuvem), nível de criticidade (alta/media/baixa)
- [ ] Capacidade de adicionar/editar/remover produtos da lista
- [ ] Produtos de criticidade alta são testados primeiro e falhas geram alerta imediatamente
- [ ] Dados armazenados no Supabase e persistentes entre pipelines

## 2. Suíte Parametrizada de Smoke/E2E para os 30 Simuladores
**US-002**: Como engenheiro de QA, eu quero executar uma suíte parametrizada de smoke/E2E para os 30 simuladores, para que verificações automáticas sejam feitas a cada alteração de código.

**Critérios de Aceite:**
- [ ] Playwright automatiza abertura do iframe de cada jogo
- [ ] Espera automática do elemento canvas estar disponível
- [ ] Envio de comandos de teclado pré-definidos para "jogar"
- [ ] Confere se placar/movimento respondem corretamente
- [ ] Suite roda em ambiente Vercel Preview Deploy
- [ ] Suíte é parametrizada para aceitar diferentes URLs e configurações

## 3. Detecção de Erros e Estado Inicial
**US-003**: Como desenvolvedor, eu quero que o sistema detecte erros de console, tela em branco e canvas que não renderiza, para que falhas sejam identificadas rapidamente.

**Critérios de Aceite:**
- [ ] Captura e log de erros do console do navegador durante o teste
- [ ] Detecção de tela branca/erro ao carregar o jogo
- [ ] Detecção quando o canvas não inicializa ou falha ao renderizar
- [ ] Falhas nessas categorias contam como "teste quebrado"

## 4. Testes de Fluxo Crítico
**US-004**: Como usuário, eu quero testes de fluxo crítico: login Supabase, abrir jogo, salvar progresso, para que os caminhos mais importantes sejam validados automaticamente.

**Critérios de Aceite:**
- [ ] Fluxo: fazer login no Supabase → navegar para o jogo → salvar progresso no jogo
- [ ] Validação se o login é bem-sucedido (token/estado autenticado)
- [ ] Validação se o progresso é salvo sem erros
- [ ] Falha em qualquer passo do fluxo conta como teste reprovado

## 5. Pipeline no GitHub Actions
**US-005**: Como DevOps, eu quero que o pipeline rode no GitHub Actions em PR e em push, para que a qualidade seja verificada continuamente.

**Critérios de Aceite:**
- [ ] Workflow GitHub Actions dispara em `pull_request` e `push` para `main`
- [ ] Pipeline inclui: checkout de código → setup Node → setup Playwright → rodar testes → salvar evidências no Supabase
- [ ] Pipeline roda em ambiente isolado (Vercel Preview Deploy)
- [ ] Fallback case não haja acesso ao repositório (teste no site público)

## 6. Quality Gate Configurável
**US-006**: Como produto, eu quero um quality gate configurável (mínimo de aprovação, tempo máximo de carregamento), para que o time decida quando o merge é bloqueado.

**Critérios de Aceite:**
- [ ] Threshold de taxa de sucesso mínima configurável (ex: 90% dos 30 jogos devem passar)
- [ ] Tempo máximo de carregamento por jogo configurável (ex: 10 segundos)
- [ ] Se taxa de sucesso < threshold → merge bloqueado
- [ ] Se tempo > limite → teste marcado como falha
- [ ] Valores configurados no Supabase ou arquivo de ambiente

## 7. Painel com Histórico e Evidências
**US-007**: Como stakeholder, eu quero um painel com histórico, taxa de sucesso, duração e evidências, para que visualize a saúde dos produtos ao longo do tempo.

**Critérios de Aceite:**
- [ ] Tela inicial mostrando taxa de sucesso geral (ex: 95% passaram)
- [ ] Lista por produto/jogo com status passado/falhou
- [ ] Histórico temporal (última execução, tendência de melhor/worse)
- [ ] Evidências acessíveis: vídeos, screenshots, logs de erro
- [ ] Filtros por data, produto, criticidade
- [ ] Built com Next.js consumindo dados do Supabase

## 8. Alerta Automático em Caso de Falha
**US-008**: Como time, eu quero alerta automático em caso de falha, para que seja notificado imediatamente quando algo quebra.

**Critérios de Aceite:**
- [ ] Alerta disparado quando quality gate reprova o merge
- [ ] Envio de mensagem no WhatsApp (via webhook ou API)
- [ ] Conteúdo do alerta inclui: quais jogos falharam, links para evidências, taxa de sucesso
- [ ] Alerta também enviado para e-mail/Slack como alternativa
- [ ] Alerta não dispara em testes locais (apenas no pipeline GitHub Actions)

## 9. Relatório de Release Exportável
**US-009**: Como gestor, eu quero relatório de release exportável (PDF/Markdown), para que tenha documentação da qualidade da release.

**Critérios de Aceite:**
- [ ] Geração de relatório em Markdown com resumo dos testes
- [ ] Relatório em PDF formatado para compartilhamento
- [ ] Inclui: taxa de sucesso por jogo, evidenças linkadas, tempo total de execução
- [ ] Disponível no painel com botão "Exportar"
- [ ] Pode ser anexado em notas de release ou CHANGELOG

---

# Resumo das User Stories

| ID | Título | Papel Principal |
|----|--------|-----------------|
| US-001 | Catálogo de Produtos Monitorados | Desenvolvedor |
| US-002 | Suíte Parametrizada de Smoke/E2E | Engenheiro QA |
| US-003 | Detecção de Erros e Estado Inicial | Desenvolvedor |
| US-004 | Testes de Fluxo Crítico | Usuário |
| US-005 | Pipeline no GitHub Actions | DevOps |
| US-006 | Quality Gate Configurável | Produto |
| US-007 | Painel com Histórico e Evidências | Stakeholder |
| US-008 | Alerta Automático em Caso de Falha | Time |
| US-009 | Relatório de Release Exportável | Gestor |

Pronto! Agora temos user stories detalhadas para todas as 9 funcionalidades do MVP. Cada user story inclui o papel, a feature desejada e os critérios de aceite mensuráveis.

Podemos prosseguir para a próxima fase: definir requisitos não funcionais (performance, confiabilidade, escalabilidade) ou explorar o códigobase existente para verificar o que já está implementado.