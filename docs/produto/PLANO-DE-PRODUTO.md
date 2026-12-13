# PIE (Project Intelligence Engine): plano de produto
> Gerado em 13/12/2026 a partir da auditoria FUSE e de pesquisa de mercado. Commit: f7a75b7. Para implementar com o Claude Code: comece pela seção 9.

## 1. Resumo em uma página

| Item | Resposta |
|---|---|
| O que é | Ferramenta local que inventaria um projeto de software (Git, declarações de stack, imports TS/JS por AST, Prisma, Compose, Dockerfile, Nginx), guarda **evidências seladas com SHA-256**, compara versões, mede impacto de mudanças, roda verificações autorizadas (testes, sondas HTTP locais) e gera plano de correção e pacote de contexto para Codex e Claude Code. Funciona por CLI, servidor MCP, API local autenticada e painel React em pt-BR. |
| De onde vem | Fork do REA ("Reverse Engineer Anything", morluto/rea, licença MIT, pacote npm `rea-agents`), uma suíte de engenharia reversa (Ghidra, Hopper, Cutter, captura de pacotes, recuperação de JavaScript). A camada PIE tem cerca de 100 arquivos e 22,9 mil linhas em `src/pie`; o resto é REA. |
| Para quem (blueprint do repo) | Desenvolvedores que usam Codex e Claude Code, agências, times de SaaS e operadores de VPS (`docs/blueprint/01_VISAO_PRODUTO_E_ESCOPO.md`). |
| Por que alguém pagaria | Porque agentes de IA "acham" que implementaram algo e o PIE separa arquivo existente de comportamento comprovado, com evidência que não pode ser adulterada. A dor é real: 46% dos desenvolvedores desconfiam da precisão das ferramentas de IA e 45,2% dizem que depurar código gerado por IA toma mais tempo (Stack Overflow, pesquisa 2025). |
| Estado atual em uma frase | Plano próprio T0 a T6 com **todas as etapas parciais ou pendentes** (`docs/PIE_MASTER_PLAN.md`, ledger `complete=false`), seis motores incompletos, sem deploy, pacote marcado como privado, e o `AGENTS.md` exige decisão de escopo do mantenedor antes de integrar capacidades novas. |
| Nota da matriz FUSE | 67 de 100 (operacional, classe E), puxada em grande parte pelo código herdado do REA (1.918 arquivos de teste, 30 workflows). |
| Recomendação | **Não levar ao mercado agora. Primeiro, o Charles toma a decisão de escopo que o próprio repositório exige.** Sugestão deste plano: usar o PIE como **ferramenta interna da FUSE** para auditar e verificar os próprios apps (o portfólio tem dezenas de repositórios, e a auditoria FUSE é exatamente esse trabalho), terminar só os motores que essa auditoria usa e, depois de 3 meses de uso interno com resultado medido, decidir se vira produto ("laudo de código com prova" para agências). Se não houver decisão, arquivar. |
| 3 próximos passos | 1) Charles escolhe uma das três opções da seção 11 e registra no repositório (tarefa 1). 2) Rodar o PIE em 3 repositórios da FUSE e medir quanto do resultado foi útil (tarefa 2). 3) Separar a camada PIE do REA num pacote próprio, sem a suíte de engenharia reversa, se a decisão for seguir (tarefa 4). |

## 2. Nome, marca e domínio

### 2.1 Diagnóstico

- Sem domínio no DNS da FUSE. O nome do pacote ainda é `rea-agents` (`package.json`), e o README principal ainda é o do REA, com links para o site, Discord e npm do upstream. O `README_PIE.md` já declara que o PIE é independente e sem afiliação com o REA.
- "PIE" é uma sigla em inglês, genérica e difícil de buscar (a palavra "pie" tem milhões de resultados). Para um público brasileiro de agências, um nome que diga o resultado ("prova", "laudo") comunica melhor (inferido).

### 2.2 Nomes sugeridos (conferidos em 13/12/2026)

| Nome | .com.br | .com | Comentário |
|---|---|---|---|
| **Prova de Código** | livre | livre | Recomendado: diz o diferencial (evidência, não opinião). |
| **Laudo de Código** | livre | livre | Bom para o uso por agências (entregar um laudo ao cliente). |
| Raio-X do Código | a conferir | a conferir | Consulta barrada por limite de requisições da Hostinger. |
| Fuse Laudo | a conferir | a conferir | Idem. |
| PIE Engine | a conferir | a conferir | Idem; nome genérico, não recomendado. |

Observação: das 8 consultas permitidas para este app, 6 falharam por limite de requisições ("Too Many Requests") e 2 funcionaram. Os nomes "a conferir" precisam de nova consulta.

### 2.3 Riscos de marca e de terceiros

| Risco | Evidência | O que fazer |
|---|---|---|
| Identidade do REA no fork | `package.json` (`"name": "rea-agents"`); `README.md` com logotipo, site, Discord e npm do REA; aviso do próprio REA de que "um nome parecido ou README copiado não estabelece que um download é oficial" | Trocar nome do pacote, README e binários antes de qualquer publicação; manter licença MIT e `THIRD_PARTY_NOTICES.md` |
| Workflows de publicação do site do REA no fork | `.github/workflows/website-pages.yml` ("Publish REA website", disparo manual), `pages.yml`, `release.yml` | Desligar ou remover no fork para ninguém publicar o site do REA ou uma release `rea-agents` por engano |
| Suíte de engenharia reversa junto do produto | Workflows `real-ghidra-windows`, `real-hopper`, `real-packet-capture`, `real-javascript-recovery` e o lema do REA "See a feature you like. Understand how it works, down to the binary level." | Engenharia reversa de software de terceiros pode violar termos de uso e, dependendo do caso, leis de software (a conferir com advogado). Um produto PIE para clientes deve analisar só o código do próprio cliente; separar a camada PIE (tarefa 4) |
| Uso anterior do REA pela FUSE | O plano do Fuse Studio registra artefatos de engenharia reversa do Canva (`fusecanva`) | Não usar o PIE para analisar produtos de terceiros; registrar isso como regra no `AGENTS.md` (tarefa 1) |

## 3. O que o produto faz hoje

Fontes: `README_PIE.md`, `docs/PIE_MASTER_PLAN.md`, `docs/PIE_VALIDATION_REPORT.md`, código em `src/pie` (100 arquivos, 22.868 linhas por contagem direta).

| Módulo | Funcionalidade | Evidência | Estado (plano do repo) |
|---|---|---|---|
| Inventário | Inventário Git limitado, snapshots com proveniência por hash, declarações de stacks | `src/pie/discovery.ts`, `inventoryPath.ts`, `exportSnapshot.ts` | T2.1 parcial |
| Código | Imports ESM, `import()` e `require()` literais por AST Babel; rotas Express montadas com prefixos literais | `src/pie/imports.ts`, `codeFacts.ts`; master plan linhas sobre `readExpressDeclarations` | T2.2 parcial |
| Infra e dados | Compose (builds, mounts, env, secrets, profiles), Dockerfile, Nginx, Prisma e SQL estático (uniques, FKs) | `src/pie/infrastructure.ts`, `dataReview.ts` | T2.3, T4.4, T4.5 parciais |
| Comparação e impacto | Comparação de arquivos e declarações, candidatos a movimento por hash, plano de regressão por impacto | `src/pie/compare.ts`, `declarationChanges.ts`, `graph.ts` | T2.4, T4.6 parciais |
| Evidência | Evidência imutável com SHA-256, validação de adulteração, redação | `src/pie/evidence.ts` | T1.2 parcial |
| Persistência e fila | SQLite e PostgreSQL (Prisma), migrações, triggers imutáveis, fila com cancelamento e recuperação | `src/pie/persistence.ts`, `openPersistence.ts`, `src/pie/jobs/` | T1.2, T1.3 parciais; PostgreSQL real comprovado na CI |
| Verificação | Runner de testes com grant VERIFY, cópia isolada, Docker opcional; sonda HTTP local GET/HEAD com captura selada | `src/pie/execution/`, `httpProbeApiRoute.ts` | T3.1, T3.2 parciais |
| Políticas | OBSERVE, VERIFY e CHANGE; nenhuma execução sem autorização explícita | `src/pie/policy.ts`, `contracts.ts` | T1.1 parcial |
| Plano e handoff | Plano unificado com contestação, prioridade e notas; pacote de contexto por item para Codex/Claude | `src/pie/planning.ts`, `planContestation.ts`, `fixHandoff.ts` | T5.1, T5.2 parciais |
| Interfaces | CLI, MCP stdio, API local com sessão HttpOnly, CSRF e `PIE_API_TOKEN`, painel React pt-BR | `src/pie/cli.ts`, `mcp.ts`, `api.ts`, `browserSessions.ts` | T1.4, T1.5 parciais |
| Exportação | JSON, Markdown e HTML paginados | `src/pie/planExport.ts`, `dataReviewExport.ts` | T6.1 parcial |
| Segurança do próprio PIE | Autenticação, origem, CSRF, expiração, rate limit, isolamento por raiz (corrigido vazamento entre repositórios) | `docs/SECURITY_IMPLEMENTATION_PLAN.md`, `docs/SECURITY_VALIDATION_REPORT.md` | revisão parcial |

## 4. O que falta ou está quebrado

| # | Problema | Evidência | Gravidade |
|---|---|---|---|
| Q1 | Nenhuma etapa do plano está concluída; T6.3 (matriz Windows/Linux/macOS) e T6.4 (demonstração completa) pendentes | `docs/PIE_MASTER_PLAN.md`, tabela T0.1 a T6.4 | Crítica |
| Q2 | Decisão de escopo do mantenedor exigida e não registrada | `AGENTS.md` linha 7; registro do piloto | Crítica |
| Q3 | Motor segurança/LGPD (T4.3) e motor produto/UX (T4.2) parciais, sem jornadas reais | master plan | Alta |
| Q4 | Suporte de linguagem restrito a TS/JS e parte de PHP/Laravel declarada; muitos apps da FUSE e de clientes usam outras stacks | T2.2, T2.3 | Alta |
| Q5 | Release Please falha na CI (permissão de Actions para criar PR, segundo o relatório) | registro do piloto | Média |
| Q6 | `test:focused` depende de artefatos nativos do REA ausentes no Windows | master plan (linha sobre `check-dependency-install`) | Média |
| Q7 | Identidade REA no pacote, README e workflows | seção 2.3 | Alta |
| Q8 | Camada PIE é cerca de 4,5% do código (22,9 mil de cerca de 510 mil linhas em `src`); manter o REA inteiro custa CI e atenção | contagem direta; 30 workflows | Alta |
| Q9 | Verificação Docker real indisponível no Windows usado no desenvolvimento | master plan | Média |
| Q10 | Sem instalador nem distribuição pública (pacote privado de propósito) | `README_PIE.md` | Média (correto até haver decisão) |
| Q11 | Sem métricas de utilidade: não há registro de quantos achados foram confirmados como reais | nada no repositório | Alta |

## 5. Pesquisa de mercado

### 5.1 Público e problema

- **Problema:** código gerado por agentes de IA chega "quase certo". Na pesquisa Stack Overflow 2025, 84% usam ou planejam usar IA, 46% desconfiam da precisão, 66% reclamam de soluções "quase certas, mas não exatamente" e 45,2% dizem que depurar código de IA demora mais.
- **Público:** agências e software houses que entregam sistemas a clientes, times pequenos que programam com Codex ou Claude Code, e quem herda um sistema e precisa entender o que existe de fato.

### 5.2 Concorrentes

Preços vistos em 13/12/2026.

| Nome | País | O que faz | Preço público | Ponto forte | Ponto fraco | Fonte |
|---|---|---|---|---|---|---|
| CodeRabbit | EUA | Revisão de PR com IA | Por uso: Essentials US$ 1 por revisão, Advanced US$ 3 por revisão | Integra no GitHub, rápido | Olha o PR, não o sistema inteiro nem o comportamento | coderabbit.ai/pricing |
| Greptile | EUA | Revisão de código com contexto do repositório | Starter grátis (1 dev, 50 créditos); Pro US$ 1 por crédito; Enterprise sob consulta | Entende o repositório todo | Opinião de IA, sem evidência executada | greptile.com/pricing |
| SonarQube Cloud | Suíça | Análise estática de qualidade e segurança | Grátis até 50 mil linhas; Team a partir de US$ 34/mês até 100 mil linhas | Padrão de mercado, muitas linguagens | Regras estáticas; não comprova funcionalidade | sonarsource.com/plans-and-pricing |
| CodeScene | Suécia | Saúde do código e análise comportamental do histórico Git | Community grátis; Standard € 18 e Pro € 27 por autor ativo/mês (anual) | Prioriza dívida técnica pelo histórico | Não verifica se a função funciona | codescene.com/pricing |
| REA (upstream) | Comunidade | Engenharia reversa por MCP | Gratuito (MIT) | Muito amplo | Outro propósito (engenharia reversa) | github.com/morluto/rea (README) |

### 5.3 Tamanho e tendências

- Adoção de IA em programação perto de universal (84%, Stack Overflow 2025) com confiança caindo (46% desconfiam). O espaço de "verificar o que a IA fez" tende a crescer (inferido a partir desses números).
- Os concorrentes cobram por revisão, por crédito ou por autor ativo, o que mostra que o mercado aceita preço por uso.
- Não achei número com fonte do mercado brasileiro de ferramentas de qualidade de código.

### 5.4 O que faz o cliente pagar e o que reclama

- Paga por: menos bugs em produção, revisão mais rápida, relatório para mostrar ao cliente ou ao chefe.
- Reclama (inferido dos pontos fracos acima): falsos positivos de análise estática; comentários de IA genéricos; nenhuma ferramenta diz "isto foi comprovado rodando".

### 5.5 Diferencial possível

1. **Evidência selada, não opinião:** cada achado aponta arquivo, linha, hash e, quando autorizado, a execução que comprovou.
2. **Local:** o código não sai da máquina (bom argumento de LGPD e sigilo para agências).
3. **Feito para agentes:** o pacote de contexto por item alimenta Codex e Claude Code e o reteste fecha o ciclo.
4. **Em pt-BR**, com laudo exportável em HTML para entregar ao cliente.

## 6. Proposta de produto

**Opção recomendada agora: ferramenta interna da FUSE.**
- Objetivo: rodar o PIE em todos os repositórios da FUSE, gerar o laudo de cada um e alimentar os planos de produto e as tarefas do Claude Code.
- Escopo: só o que essa auditoria usa (inventário, TS/JS e Prisma, Compose/Docker/Nginx, segurança básica, exportação Markdown/HTML, handoff para agentes).
- Fora do escopo: engenharia reversa, análise de produtos de terceiros, motores sem uso medido.

**Opção futura (depois de 3 meses de uso interno com resultado): "Laudo de Código" para agências.**
- Posicionamento: "Laudo do seu sistema com prova: o que existe, o que funciona e o que falta, pronto para seus agentes corrigirem."
- Planos sugeridos (a validar): Grátis para 1 repositório pequeno; Profissional R$ 99/mês por desenvolvedor; Agência R$ 399/mês com 10 repositórios e laudo com marca da agência. Lógica: abaixo de SonarQube Team em dólar convertido para times pequenos e com entrega que os concorrentes não têm (laudo com prova).
- Canal: comunidades de desenvolvedores que usam Claude Code e Codex no Brasil; parcerias com agências.

## 7. Inventário completo de melhorias

| ID | Área | Melhoria | Por que importa | Prio | Esf. | Critério de pronto |
|---|---|---|---|---|---|---|
| DEC-01 | Produto | Registrar a decisão de escopo do mantenedor (interno, produto ou arquivar) | Exigência do `AGENTS.md` | P0 | P | `docs/PIE_SCOPE_DECISION.md` com data e escolha do Charles |
| DEC-02 | Produto | Regra no `AGENTS.md`: analisar só código próprio ou de clientes com autorização; nada de produtos de terceiros | Risco jurídico e de marca | P0 | P | Regra escrita e citada no README do PIE |
| PRD-01 | Produto | Piloto interno em 3 repositórios da FUSE com laudo completo | Medir utilidade real | P0 | M | 3 laudos exportados e revisados |
| PRD-02 | Produto | Registro de achados confirmados ou falsos pelo revisor | Métrica de precisão | P0 | M | Campo de confirmação no plano e relatório de precisão |
| PRD-03 | Produto | Laudo HTML em pt-BR com resumo executivo para não técnicos | Entrega para cliente | P1 | M | Laudo com resumo de uma página |
| PRD-04 | Produto | Suporte a Python e PHP/Laravel completo (rotas, modelos) | Muitas stacks fora de TS/JS | P1 | G | Inventário de um projeto Laravel e um Python reais |
| PRD-05 | Produto | Motor segurança/LGPD: segredos, dados pessoais em logs, cabeçalhos, dependências vulneráveis | Valor alto para agências | P1 | G | Achados semeados detectados em projeto de teste |
| PRD-06 | Produto | Motor funcional com jornada real (Playwright local) | Prova de funcionamento | P2 | G | Uma jornada de login verificada com evidência |
| PRD-07 | Produto | Comparação entre o que o plano do agente diz e o que o código tem | Dor central | P1 | M | Relatório "prometido x comprovado" |
| PRD-08 | Produto | Integração com a matriz de maturidade da auditoria FUSE | Reuso interno | P1 | M | Nota calculada a partir das evidências |
| PRD-09 | Produto | Modo "laudo rápido" que roda em menos de 5 minutos num repositório médio | Adoção | P2 | M | Medido em 3 repositórios |
| ARQ-01 | Qualidade | Separar a camada PIE num pacote próprio, sem a suíte REA (ou com o REA como dependência opcional) | 95% do código é de outro propósito | P0 (se seguir) | G | Pacote PIE compila e testa sem os módulos de engenharia reversa |
| ARQ-02 | Qualidade | Uniformizar o tipo Result em discovery, motores e persistência (pendência do T1.1) | Confiabilidade | P2 | M | Testes de erro tagged em todos os motores |
| QUA-01 | Qualidade | Fechar T6.3: CI Windows, Linux e macOS para a camada PIE | Só plataformas executadas são verificadas | P1 | M | Workflow `pie.yml` com matriz verde |
| QUA-02 | Qualidade | Fechar T6.4: demonstração completa com checklist e evidências | Critério de pronto do plano | P1 | M | Checklist preenchido com links de evidência |
| QUA-03 | Qualidade | Corrigir Release Please (permissão de Actions) ou remover | CI vermelha | P2 | P | CI sem falha de release |
| QUA-04 | Qualidade | `test:focused` sem depender de artefatos nativos do REA | Testes locais no Windows | P1 | P | Comando roda num Windows limpo |
| QUA-05 | Qualidade | Projeto de teste com defeitos semeados para medir recall de cada motor | Medir qualidade | P1 | M | Relatório de recall por motor |
| INF-01 | Infraestrutura | Desligar no fork os workflows de site e release do REA | Evitar publicação por engano | P0 | P | Workflows removidos ou com `if: false` documentado |
| INF-02 | Infraestrutura | Reduzir os 30 workflows ao que a camada PIE precisa | Custo e ruído de CI | P1 | M | Lista de workflows mantidos com justificativa |
| INF-03 | Infraestrutura | Rotina de sincronização com o upstream REA (ou corte definitivo) | 113 commits só no upstream, 4 conflitos | P2 | P | Decisão e rotina em `docs/PIE_UPSTREAM_DIFF.md` |
| INF-04 | Infraestrutura | Instalador ou `npx` próprio quando houver decisão de distribuir | Distribuição | P3 | M | Pacote com nome novo publicado |
| INF-05 | Infraestrutura | Compose de exemplo para rodar PIE com PostgreSQL numa VPS da FUSE (só para uso interno) | Uso interno contínuo | P2 | M | Compose sobe e responde só em loopback ou VPN |
| SEG-01 | Segurança | Fechar a matriz de rotas da API com testes de autorização (SEC-03 em validação) | Vazamento entre raízes já ocorreu | P1 | M | Teste para cada rota |
| SEG-02 | Segurança | SAST, SCA e varredura de segredos no próprio repositório | Pendente no relatório de segurança | P1 | P | Workflow com as três varreduras |
| SEG-03 | Segurança | Política de retenção e apagamento das evidências | Evidências guardam trechos de código de clientes | P1 | P | Comando de apagar por projeto e prazo padrão |
| LGP-01 | LGPD | Redação de dados pessoais em evidências e exportações (CPF, e-mail, telefone) | Código de cliente pode conter dados reais | P1 | M | Teste com dados fictícios redigidos |
| LGP-02 | LGPD | Termo de uso para clientes: o código não sai da máquina, o que o agente de IA recebe | Transparência | P2 (se produto) | P | Documento publicado |
| UX-01 | UX | Primeira execução guiada no painel (escolher pasta, rodar, ver laudo) | Adoção | P2 | M | Novo usuário gera laudo sem ler documentação |
| UX-02 | UX | Linguagem do painel para não especialistas ("comprovado", "não verificado") | Leigos e clientes | P2 | P | Revisão de textos |
| ONB-01 | Onboarding | Guia de 1 página: instalar, rodar em um repositório, ler o laudo | Adoção interna | P1 | P | `docs/PIE_QUICKSTART.md` |
| MKT-01 | Marketing/SEO | README próprio do PIE como README principal; REA vai para `docs/upstream-README.md` | Identidade | P0 | P | README principal é o do PIE |
| MKT-02 | Marketing/SEO | Trocar o nome do pacote e dos binários | Identidade | P1 | P | `package.json` sem `rea-agents` |
| MKT-03 | Marketing/SEO | Estudo de caso com laudos dos apps da FUSE (sem dados sensíveis) | Prova social | P3 | P | Página com 2 casos |
| VEN-01 | Vendas/cobrança | Licença por desenvolvedor validada no app (se produto) | Receita | P3 | G | Licença ativa libera recursos |
| VEN-02 | Vendas/cobrança | Laudo com marca da agência (plano Agência) | Diferencial pago | P3 | M | Laudo com logo e cores da agência |
| SUP-01 | Suporte | Comando `doctor` com mensagens em pt-BR e ação para cada falha | Suporte | P2 | P | Cada falha tem ação |
| SUP-02 | Suporte | Pacote de diagnóstico sem segredos | Suporte | P3 | P | Arquivo gerado sem tokens |

Total: 38 itens.

## 8. Roteiro em fases

| Fase | Objetivo | Itens | Critério de saída |
|---|---|---|---|
| **0. Arrumar a casa** | Decisão tomada e identidade limpa | DEC-01, DEC-02, INF-01, MKT-01 | Decisão registrada; workflows do REA desligados; README do PIE como principal |
| **1. Ferramenta interna útil** | Laudos reais dos apps da FUSE | PRD-01, PRD-02, PRD-03, PRD-07, PRD-08, QUA-04, QUA-05, SEG-01, SEG-02, SEG-03, LGP-01, ONB-01, INF-02 | 3 laudos com precisão medida acima de 70% de achados confirmados |
| **2. Preparar produto** (só se a decisão for produto) | Pacote próprio e multiplataforma | ARQ-01, MKT-02, QUA-01, QUA-02, QUA-03, PRD-04, PRD-05, UX-01, UX-02, SUP-01, INF-03, INF-05 | Pacote PIE separado com CI verde em 3 sistemas e T6.4 concluído |
| **3. Lançamento e crescimento** | Primeiros clientes | PRD-06, PRD-09, INF-04, LGP-02, VEN-01, VEN-02, MKT-03, SUP-02, ARQ-02 | 10 agências pagantes |

Se a decisão for arquivar: só INF-01 e um aviso no README, depois arquivar o repositório no GitHub.

## 9. Plano de execução para o Claude Code

Regras do repositório (`AGENTS.md`): seguir a regra de escopo e integração fail-closed do `CONTRIBUTING.md`; **não integrar capacidades com perguntas de escopo, autoridade, efeito colateral ou verificação em aberto**; capacidades novas que envolvam execução no alvo, injeção, mutação ou recuperação de proteção exigem decisão de escopo do mantenedor antes de implementação substancial. Commits e títulos de PR no padrão Conventional Commits. Desenvolvimento e publicação na branch `main` (`README_PIE.md`), sem rebase nem force-push (T0.1). O plano único é `docs/PIE_MASTER_PLAN.md`; atualizar o relatório `docs/PIE_VALIDATION_REPORT.md` com o que rodou. Nenhuma tarefa abaixo cria capacidade nova de execução antes da tarefa 1.

### Tarefa 1: Registrar a decisão de escopo
- **Fecha:** DEC-01, DEC-02.
- **Passos:** o Charles escolhe; o Claude Code só escreve o documento com as opções e a regra.
- **Aceite:** documento existe, `AGENTS.md` aponta para ele, nenhuma capacidade nova integrada.
- **Prompt para o Claude Code:**
```
Leia AGENTS.md, CONTRIBUTING.md (seção de escopo) e docs/PIE_MASTER_PLAN.md. Crie
docs/PIE_SCOPE_DECISION.md com três opções descritas de forma neutra: (A) ferramenta interna da
FUSE limitada a inventário, evidências, Compose/Docker/Nginx, Prisma, segurança básica, exportação
e handoff; (B) produto para clientes, com separação do REA; (C) arquivar. Deixe o campo "Decisão
do mantenedor" vazio para o dono preencher, com data. Acrescente ao AGENTS.md uma regra: o PIE
analisa apenas código do próprio usuário ou de clientes que autorizaram, nunca produtos de
terceiros. Não implemente nenhuma capacidade. Commit em Conventional Commits (docs:).
```

### Tarefa 2: Piloto interno com medição de precisão
- **Fecha:** PRD-01, PRD-02 (depois da decisão A ou B).
- **Arquivos:** `src/pie/planning.ts`, `planStates.ts`, persistência, painel; `docs/PIE_PILOT.md`.
- **Prompt para o Claude Code:**
```
Só execute se docs/PIE_SCOPE_DECISION.md tiver a decisão A ou B preenchida. Verifique se o plano
já tem um estado para o revisor marcar um achado como "confirmado" ou "falso positivo". Se não,
acrescente esse estado em SQLite e PostgreSQL (migração), serviço, CLI, MCP e API, com testes nos
dois bancos (PostgreSQL pode ficar skipped localmente, como nos testes atuais). Crie um comando
que gera o relatório de precisão por motor (confirmados / total revisados). Escreva
docs/PIE_PILOT.md com o roteiro para rodar o PIE em 3 repositórios e registrar a revisão. Não
execute nada em repositórios reais.
```

### Tarefa 3: Desligar workflows do REA e trocar o README principal
- **Fecha:** INF-01, MKT-01.
- **Prompt para o Claude Code:**
```
Liste .github/workflows e classifique cada um: necessário para a camada PIE, só do REA, ou
publicação (site, release, pages). Para os de publicação do REA (website-pages.yml, pages.yml,
release.yml, release-recovery.yml), proponha removê-los num PR, explicando no corpo do PR. Mova
README.md para docs/upstream-README.md e torne README_PIE.md o README principal, mantendo
LICENSE e THIRD_PARTY_NOTICES.md e a frase de que o PIE é independente do REA. Não mude código.
```

### Tarefa 4: Separar a camada PIE do REA (só com decisão B)
- **Fecha:** ARQ-01, MKT-02.
- **Prompt para o Claude Code:**
```
Só execute se a decisão registrada for B. Mapeie as importações de src/pie para fora de src/pie
(grep por imports relativos que saem da pasta) e escreva docs/PIE_SEPARATION.md com: o que a
camada PIE usa do REA, o que pode ser copiado com aviso MIT, o que pode virar dependência
opcional, e um plano em passos pequenos para criar o pacote próprio sem os módulos de engenharia
reversa (Ghidra, Hopper, Cutter, captura de pacotes, recuperação de JavaScript). Não mova código
nesta tarefa; a execução vem depois da revisão do dono.
```

### Tarefa 5: Redação de dados pessoais nas evidências
- **Fecha:** LGP-01, parte de SEG-03.
- **Prompt para o Claude Code:**
```
Em src/pie/evidence.ts e nas exportações (planExport.ts, dataReviewExport.ts), confira o que já é
redigido. Acrescente redação de CPF, e-mail e telefone brasileiros em trechos de código citados
nas evidências e nos laudos exportados, preservando o hash do arquivo original e registrando que
houve redação. Testes só com dados fictícios. Atualize docs/PIE_VALIDATION_REPORT.md com o que rodou.
```

### Tarefas seguintes
Seguir a seção 8 conforme a decisão registrada.

## 10. Métricas de sucesso

| Métrica | Meta |
|---|---|
| Achados confirmados pelo revisor / total revisado | acima de 70% |
| Defeitos semeados encontrados por motor (recall) | acima de 80% nos motores mantidos |
| Tempo de um laudo num repositório médio | abaixo de 10 minutos (a medir) |
| Tarefas do Claude Code geradas a partir do laudo e fechadas com reteste | métrica principal de uso interno |
| Se produto: agências pagantes em 6 meses após lançamento | 10 |

## 11. Riscos, dependências e decisões do Charles

| Decisão ou risco | Por que importa | Sugestão |
|---|---|---|
| **Escopo: interno, produto ou arquivar** | O `AGENTS.md` bloqueia capacidades novas sem essa decisão | Interno por 3 meses, com medição |
| Separar do REA | 95% do código é engenharia reversa, com custo de CI e risco jurídico | Separar se virar produto |
| Engenharia reversa de terceiros | Termos de uso e leis de software; a FUSE já usou o REA para estudar o Canva | Proibir no PIE e revisar o caso do Fuse Studio |
| Nome e domínio | Identidade própria | Prova de Código (livre nos dois domínios em 13/12/2026) |
| Dependência de agentes de IA para corrigir | O handoff depende de Codex/Claude do usuário | Manter o PIE útil mesmo sem agente (laudo) |

## 12. Fontes

Consultadas em 13/12/2026, salvo indicação.
- Stack Overflow Developer Survey 2025, seção IA (cópia de 12/12/2026): https://survey.stackoverflow.co/2025/ai
- CodeRabbit, preços: https://www.coderabbit.ai/pricing
- Greptile, preços: https://www.greptile.com/pricing
- SonarQube Cloud, planos: https://www.sonarsource.com/plans-and-pricing/
- CodeScene, preços: https://codescene.com/pricing
- REA (upstream): https://github.com/morluto/rea
- Disponibilidade de domínios: ferramenta Hostinger `domains_availability_check`, 13/12/2026
- Documentos do repositório: `AGENTS.md`, `README_PIE.md`, `docs/PIE_MASTER_PLAN.md`, `docs/blueprint/01_VISAO_PRODUTO_E_ESCOPO.md`, `docs/PIE_UPSTREAM_DIFF.md`, `docs/SECURITY_VALIDATION_REPORT.md`
