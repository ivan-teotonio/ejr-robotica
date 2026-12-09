# Requisitos Não Funcionais - Esteira de Qualidade Automatizada

## 1. Performance

### 1.1 Tempo de Execução da Suite
- A suíte de testes para os 30 simuladores deve concluir em **no máximo 10 minutos** (média de 20 segundos por jogo).
- Tempo máximo de carregamento por jogo: **10 segundos** (configurável no quality gate).
- Se um jogo levar mais que o limite, o teste deve ser marcado como "falha - timeout".

### 1.2 Performance dos Jogos
- Os testes devem verificar se o canvas do jogo carrega dentro de **5 segundos** após a abertura do iframe.
- Detecção de tela branca deve ocorrer em até **3 segundos** após o carregamento.

### 1.3 Overhead do Pipeline
- O GitHub Actions pipeline deve ter um overhead máximo de **2 minutos** além do tempo de execução dos testes (setup, checkout, etc.).

## 2. Confiabilidade (Reliability)

### 2.1 Estabilidade dos Testes
- Menos de **5% de flakiness** aceitável (testes intermitentes que passam/falham sem mudança de código).
- Qualquer teste que falhar 3 vezes consecutivas deve ser marcado para revisão e possível ajuste de seletores.

### 2.2 Tratamento de Erros
- O sistema deve capturar **100% dos erros de console** não tratados durante a execução dos testes.
- Erros não capturados devem ser logrados no Supabase com stack trace e contexto do teste.

### 2.3 Idempotência
- A execução do pipeline deve ser **idempotente**: rodar o mesmo código duas vezes deve gerar resultados consistentes (considerando estado inicial limpo).

## 3. Escalabilidade

### 3.1 Número de Jogos
- O sistema deve suportar **até 100 jogos** sem degradação significativa de performance (arquitetura pensada para crescimento além dos 30 atuais).
- Catálogo de produtos deve ser carregado dinamicamente do Supabase, não hardcoded.

### 3.2 Volume de Evidências
- O Supabase deve suportar armazenamento de **vídeos e screenshots** de todas as execuções sem limitação prática por período de retenção definido nas políticas.

### 3.3 Concorrência
- O pipeline GitHub Actions deve suportar **execuções simultâneas** de diferentes PRs sem conflitos de dados no Supabase (namespacing por PR/branch).

## 4. Segurança

### 4.1 Acesso a Supabase
- As credenciais do Supabase (SERVICE_ROLE_KEY, ANON_KEY) devem ser armazenadas de forma segura no GitHub Secrets e nunca expostas no código ou logs.
- Acesso ao banco de dados deve ser row-level security (RLS), permitindo apenas inserção de evidências pelo pipeline e leitura pelo painel.

### 4.2 Dados de Teste
- Dados de login/teste devem ser anonimizados ou usar contas de teste sem dados sensíveis.
- Evidências (prints, vídeos) não devem conter dados de usuários reais em produção.

## 5. Manutenibilidade

### 5.1 Atualização de Seletores
- Seletores CSS/XPath para elementos dos jogos devem ser **documentados** e versionados.
- Quando um jogo mudar a estrutura do DOM, o tempo máximo para atualizar seletores é **1 semana** (via issue de manutenção).

### 5.2 Configuração Centralizada
- URLs dos jogos, critério de sucesso e thresholds do quality gate devem ser configurados **uma única vez** no Supabase e consumidos automaticamente pelo pipeline.

### 5.3 Observabilidade
- O pipeline deve emitir logs estruturados (JSON format) com: tempo de execução por jogo, sucesso/fallha, erros de console, timestamps.
- Painel deve exibir tendências (últimas 5 execuções) para identificar degradação gradual.

## 6. Disponibilidade

### 6.1 Disponibilidade do Pipeline
- O GitHub Actions pipeline deve estar disponível **99% do tempo** (falhas de infraestrutura da GitHub/Action são excepcionais).
- Em caso de falha de serviço externo (Vercel, Supabase), o pipeline deve falhar de forma gracefull com mensagem clara.

### 6.2 Tempo de Resposta do Painel
- O painel Next.js deve carregar a tela inicial em **menos de 2 segundos**.
- Filtros e buscas no painel devem responder em **menos de 500ms**.

## 7. Qualidade do Código

### 7.1 Cobertura de Testes
- A suíte principal deve ter **mínimo 80% de cobertura** dos caminhos críticos (login, abrir jogo, salvar progresso).
- Testes de "smoke" básicos devem cobrir todos os 30 jogos.

### 7.2 Documentação
- Toda nova funcionalidade deve vir com documentação de como adicionar/atualizar testes para novos jogos.
- README deve conter guia de manutenção de seletores e troubleshooting comum.

---

# Resumo por Categoria

| Categoria | Ponto-Chave |
|-----------|-------------|
| **Performance** | 10 min totais para 30 jogos (20s avg por jogo) |
| **Confiabilidade** | < 5% flakiness, 100% erros de console capturados |
| **Escalabilidade** | Suportar 100+ jogos, configuração dinâmica |
| **Segurança** | Credenciais no GitHub Secrets, RLS no Supabase |
| **Manutenibilidade** | Seletores documentados, configuração centralizada |
| **Disponibilidade** | 99% de uptime do pipeline, painel rápido |
| **Qualidade do Código** | 80% cobertura, documentação obrigatória |

Pronto! Agora temos os requisitos não funcionais documentados. O que achou? Quer voltar para o PRD completo ou explorar o código existente agora?