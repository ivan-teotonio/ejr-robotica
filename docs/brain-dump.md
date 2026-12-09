# Esteira de qualidade automatizada para os 30 simuladores(recomendada)

## O que é:

### um robô de testes que “joga” todos os simuladores da EJR Hub sozinho a cada alteração de código, registra evidências (vídeo, captura de tela, log de erros) e bloqueia a publicação quando algo quebra. Em volta dele, um painel web mostra o histórico e a saúde de cada produto.

## Como funciona na prática:

### o desenvolvedor abre um pull request; o GitHub Actions dispara; a Vercel gera um ambiente de pré-visualização daquela versão; o Playwright percorre os 30 jogos (abre o iframe, espera o canvas, envia comandos de teclado, confere se o placar/movimento responde, captura erros de console); os resultados vão para o Supabase; o painel mostra o que passou e o que falhou; se a taxa de sucesso ficar abaixo do limite, o merge é bloqueado e chega um alerta no WhatsApp

## Fluxo de CI/CD e Quality Gate

[Dev abre PR ou faz push]
│
▼
[GitHub Actions dispara pipeline]
├──► [Vercel: Preview Deploy]
└──► [Playwright: 30 simuladores (Hub, jogos, PJE Nuvem)]
│
├──► [Supabase: grava evidências] ──► [Painel: Next.js + Supabase]
│
▼
{Quality Gate}
├── Aprovado ──► [Merge e deploy em produção]
└── Reprovado ──► [Bloqueia entrega, aponta falha e alerta]

## Funcionalidades do MVP

| #   | Funcionalidade                                                                 | Trilha |
| --- | ------------------------------------------------------------------------------ | ------ |
| 1   | Catálogo de produtos monitorados (Hub, jogos, PJE Nuvem) com URL e criticidade | Testes |
| 2   | Suíte parametrizada de smoke/E2E para os 30 simuladores                        | Testes |
| 3   | Detecção de erros de console, tela em branco e canvas que não renderiza        | Testes |
| 4   | Testes de fluxo crítico: login Supabase, abrir jogo, salvar progresso          | Testes |
| 5   | Pipeline no GitHub Actions rodando em PR e em push                             | DevOps |
| 6   | Quality Gate configurável (mínimo de aprovação, tempo máximo de carregamento)  | DevOps |
| 7   | Painel com histórico, taxa de sucesso, duração e evidências                    | Dados  |
| 8   | Alerta automático em caso de falha                                             | DevOps |
| 9   | Relatório de release exportável (PDF/Markdown)                                 | Gestão |

## Diferenciais para impressionar no Demoday (se sobrar tempo):

### comparação visual de screenshots entre versões, teste de acessibilidade com axe, auditoria de performance com Lighthouse e teste de carga nas APIs com k6.

## Por que é a melhor aposta:

### resolve exatamente o gargalo declarado, usa a stack que a empresa já tem (não exige nada novo), é demonstrável ao vivo (“vou quebrar um jogo de propósito e mostrar o pipeline reprovando”), escala para qualquer número de jogos e entrega um artefato que a empresa consegue usar de verdade depois.

## Riscos:

### exige algum acesso ao repositório ou, no mínimo, ao site público (dá para testar externamente, sem tocar no código); jogos em iframe exigem cuidado com seletores; a empresa pode não responder às dúvidas — nesse caso, o plano B é testar o site público e documentar as suposições.
