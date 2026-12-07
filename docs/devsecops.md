# DevSecOps no KitTrack EJR (GitHub Actions)

## Objetivo
Esta pipeline incorpora segurança ao processo de desenvolvimento desde o início (shift-left), em vez de tratar segurança como etapa final. Cada alteração enviada ao repositório passa por build, testes e verificações automatizadas de segurança antes de ser considerada pronta para avançar.

## Como a pipeline funciona

| Etapa | Atividade | Objetivo | Implementação |
|---|---|---|---|
| Checkout | Obter o código-fonte do repositório | Integrar o GitHub Actions ao projeto | `actions/checkout@v4` |
| Build | Construir/preparar a aplicação | Verificar se o projeto compila/prepara corretamente | `npm ci` + `npm run build --if-present` |
| Testes | Executar testes automatizados | Identificar falhas funcionais | `npm test --if-present` |
| Security Scan | Executar verificações automatizadas de segurança | Identificar vulnerabilidades e problemas de configuração | Gitleaks + Trivy |
| Relatório | Registrar os resultados da execução | Permitir acompanhamento dos problemas | Step Summary, artifact e SARIF |

## Verificações automatizadas de segurança (mínimo 2)

1. **Gitleaks (segredos/credenciais):** varre o código e o histórico em busca de chaves, tokens, senhas e outros segredos expostos. Isso apoia a **Confidencialidade** da Tríade CIA e evita vazamento de credenciais.
2. **Trivy (vulnerabilidades e más configurações):** analisa dependências/arquivos do projeto em busca de vulnerabilidades conhecidas e problemas de configuração com severidade alta/crítica. Isso apoia a **Integridade** (não usar componentes vulneráveis) e a **Disponibilidade** (reduzir risco de exploração/falha).

> Observação: o Trivy está configurado com `exit-code: 1` para falhar em achados CRITICAL/HIGH, bloqueando a continuidade quando há risco relevante.

## Como isso incorpora a cultura DevSecOps

- **Segurança desde o commit:** os scans rodam automaticamente em `push` e `pull_request`, não só no final.
- **Automação:** as verificações são repetíveis e não dependem de revisão manual para problemas conhecidos.
- **Feedback rápido:** o desenvolvedor vê falhas no próprio GitHub Actions, com resumo e artefatos.
- **Responsabilidade compartilhada:** segurança deixa de ser "de outra equipe" e passa a fazer parte do fluxo de desenvolvimento.
- **Evidência e rastreabilidade:** logs, artefatos e relatórios SARIF registram o que foi verificado e o resultado.
- **Melhoria contínua:** as regras podem evoluir (novos scans, política de severidade, SAST, SBOM) conforme o projeto amadurece.

## Evidências a coletar

1. Print da execução da pipeline no GitHub Actions (jobs verdes/vermelhos).
2. Print do **Step Summary** da execução.
3. Artefato `security-reports` baixado da execução.
4. Aba **Security > Code scanning** com alertas SARIF (quando houver).
5. Link do arquivo `.github/workflows/ci-security.yml` versionado no repositório.
6. Este documento (`docs/devsecops.md`) versionado.

## Como executar

1. Criar/usar um repositório no GitHub do Projeto Integrador.
2. Adicionar este arquivo em `.github/workflows/ci-security.yml`.
3. Fazer commit e push para `main` ou abrir um Pull Request.
4. Acessar **Actions** e abrir a execução "CI + Security".
5. Salvar prints/logs/artefatos como evidência.

## Ajustes quando o projeto estiver definido

- Se o projeto não for Node.js, trocar as etapas de build/teste pela stack real.
- Adicionar comandos reais de teste (`npm test`, `pytest`, `dotnet test`, etc.).
- Incluir scan de imagem Docker/contêiner quando houver build de imagem.
- Incluir deploy e verificação pós-deploy (health check) para cobrir Disponibilidade.
- Proteger a branch `main` para exigir pipeline verde antes de merge.
