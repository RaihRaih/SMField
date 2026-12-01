# 🧪✅ Plano de Teste — SMField

### 📋 Convenções e status

| Item | Padrão ✅ |
|---|---|
| 🏷️ ID do teste | **RT-XX** (ex.: RT-01, RT-02...) |
| 📌 Status | 🟡 Planejado • 🔵 Em execução • 🟢 Passou • 🔴 Falhou • ⚫ Bloqueado |
| ⭐ Prioridade | 🔥 Alta • ⚠️ Média • 🟦 Baixa |
| 📎 Evidência | Print / log / vídeo / link do PR/Issue |

---

### 🆔📖 Identificação e contexto

| Campo | Preencher ✍️ |
|---|---|
| 🧩 Nome do projeto | SMField — Sistema de Monitoramento Inteligente e Análise de Riscos Agrícolas |
| 📝 Objetivo do sistema (resumo) | Cadastrar propriedades e talhões, registrar indicadores ambientais (umidade do solo, temperatura, umidade do ar e chuva), calcular um índice de risco de 0 a 100 com justificativa e priorizar os talhões que precisam de atenção. Também importa clima real do INMET e avalia a compatibilidade de culturas com o clima do município. |
| 🎯 Público-alvo | Pequenos e médios produtores rurais e técnicos/consultores agrícolas |
| 💻 Plataforma/Tipo (console/web/mobile/API) | Desktop (Java Swing), com persistência local em arquivos JSON. Um módulo de linha de comando da Sprint 1 continua no projeto. |
| 🔗 Repositório | https://github.com/RaihRaih/SMField |
| 👥 Time/Grupo | Arthur, Brener, João, Raissa e Tayná — Professora: Rafaela |

---

### 🎯🧪 Objetivo do teste

| Item | Descrição 🗒️ |
|---|---|
| ✅ Objetivo geral | Verificar que as regras de negócio (validações, cálculo e classificação do risco, histórico, alertas, importação do INMET e compatibilidade) funcionam conforme os requisitos RF-01 a RF-13, que os fluxos principais funcionam de ponta a ponta na interface e que entradas inválidas e valores-limite são tratados com mensagens claras. |
| 📊 Metas de cobertura (se aplicável) | ≥ 80 % de cobertura de linhas nos pacotes de regra (`service` e `domain`), verificada automaticamente pelo JaCoCo no `mvn verify` (o build falha abaixo da meta). Mínimo de 5 cenários BDD automatizados e 5 roteiros manuais com evidência. |

---

### 📦📌 Escopo

| Categoria | ✅ Em escopo | 🚫 Fora de escopo |
|---|---|---|
| 🧩 Funcionalidades | RF-01 a RF-13 (cadastros, indicadores, risco, painel, consulta, edição/exclusão de talhão, ocorrências, histórico, alertas, importação do INMET) e o módulo extra de compatibilidade de culturas | Funcionalidades previstas apenas na proposta de inovação (coleta automática por API, satélite, análise de solo, aplicativo móvel) |
| 🧠 Regras de negócio | Penalidades e pesos do índice, faixas de classificação (0–33, 34–66, 67–100), "não calculado" com dado ausente, validações de faixa e de formato, não duplicação na importação | Validação agronômica das faixas de referência (são hipóteses acadêmicas) |
| 🔌 Integrações | Leitura da base real do INMET incluída no projeto (634 estações, jan–out/2026) | Conexão em tempo real com a API do INMET ou outros serviços |
| 🗃️ Dados | Gravação e leitura dos arquivos JSON; persistência ao fechar e reabrir; dados de demonstração | Banco de dados, múltiplos usuários, sincronização |
| 🧑‍💻 Não-funcionais (usabilidade etc.) | Mensagens de erro compreensíveis; teste de usabilidade com 3 participantes | Desempenho com grandes volumes, segurança, acessibilidade formal |

---

### 🧰🖥️ Ambiente e ferramentas

| Item | Especificação ⚙️ |
|---|---|
| 🖥️ SO | Windows 10/11 (máquinas da equipe); Linux (execução dos roteiros automatizados na interface) |
| ☕ Linguagem/Runtime | Java 21 |
| 🧑‍💻 IDE | VS Code e NetBeans (o `pom.xml` já configura a execução pelo NetBeans) |
| 🧱 Build | Maven 3 (`mvn clean verify`) |
| ✅ Framework de testes unitários | JUnit 5 (5.10.2) |
| 🥒 BDD (se houver) | Cucumber 7.18.0, cenários em português (Gherkin `# language: pt`) |
| 🤖 CI (se houver) | Não há CI configurado; o build com testes e a verificação de cobertura (JaCoCo 0.8.11) rodam localmente |
| 🗄️ Banco/Dados (se houver) | Arquivos JSON locais (Gson 2.10.1); base do INMET em `src/main/resources/inmet/`. Os testes usam pastas temporárias (`@TempDir`) e não tocam nos dados do usuário. |

---

### 🧪🧱 Estratégia de testes (por tipo)

| Tipo de teste | 🎯 Objetivo | 📌 Escopo | 🛠️ Ferramenta | 👤 Responsável | 📎 Saída/Evidência |
|---|---|---|---|---|---|
| ✅ Unitário | Verificar cada regra isoladamente, incluindo casos de erro e limites | Classes de `domain`, `service` e `infra` | JUnit 5 + JaCoCo | Equipe | `target/surefire-reports/` e relatório `target/site/jacoco/index.html` |
| 🌐 Sistema/End-to-End | Verificar os fluxos completos na interface real, com erros e bordas | Roteiros RT-01 a RT-08 | Interface Swing; execução registrada por ferramenta de automação com captura de tela | Equipe | [`roteiros-de-teste.md`](roteiros-de-teste.md) e `docs/evidencias/` |
| 🥒 BDD | Descrever o comportamento esperado em linguagem de negócio e automatizá-lo | Cadastro, risco, painel/histórico e INMET | Cucumber + JUnit Platform | Equipe | `src/test/resources/features/` e saída do `mvn verify` |
| 🧑‍💻 Usabilidade | Avaliar facilidade de uso e compreensão do resultado com potenciais usuários | Tarefas principais com 3 participantes | Sessão moderada com tarefas e questionário | Integrante responsável pelo teste de usabilidade | Documento próprio do teste de usabilidade |

---

### 🧷🧭 Rastreabilidade (Requisitos x Testes)

| ID Req | Requisito/Funcionalidade | ⭐ Prioridade | 🔗 Fonte (Issue/PR) | 🧪 IDs de testes (UT/BDD/RT) | 📌 Status |
|---|---|---|---|---|---|
| RF-01 | Cadastrar, editar e excluir propriedades | Alta | PR #16 | UT-01, UT-06 / BDD-01 / RT-01, RT-03 | 🟢 Executado |
| RF-02 | Cadastrar talhões vinculados a uma propriedade | Alta | PR #16 | UT-02, UT-07 / BDD-02, BDD-03 / RT-01, RT-04, RT-05 | 🟢 Executado |
| RF-03 | Listar propriedades e consultar talhões | Média | PR #16 | UT-06, UT-07 / BDD-01 / RT-01 | 🟢 Executado |
| RF-04 | Registrar indicadores ambientais | Alta | PR #16 | UT-03, UT-08, UT-14 / BDD-07 / RT-02, RT-03, RT-04, RT-05 | 🟢 Executado |
| RF-05 | Calcular o índice de risco (0–100) | Alta | PR #16 | UT-05 / BDD-04, BDD-05 / RT-02, RT-05 | 🟢 Executado |
| RF-06 | Classificar o risco (Baixo, Médio, Alto, Não calculado) | Alta | PR #16 | UT-04, UT-05 / BDD-04 a BDD-06, BDD-08 / RT-02 | 🟢 Executado |
| RF-07 | Painel de riscos ordenado por criticidade | Alta | PR #16 | UT-09 / BDD-09 / RT-02 | 🟢 Executado |
| RF-08 | Consulta de indicadores, índice e justificativa | Alta | PR #16 | UT-05, UT-09 / BDD-04, BDD-05 / RT-02 | 🟢 Executado |
| RF-09 | Editar e excluir talhões com confirmação | Média | PR #16 | UT-07 / — / RT-08 | 🟢 Executado |
| RF-10 | Registrar ocorrências de campo | Média | PR #16 | UT-10 / — / RT-08 | 🟢 Executado |
| RF-11 | Histórico de indicadores e riscos | Média | PR #16 | UT-09, UT-13 / BDD-10 / RT-02 | 🟢 Executado |
| RF-12 | Alertas internos | Média | PR #16 | UT-09 / BDD-09, BDD-10 / RT-02 | 🟢 Executado |
| RF-13 | Importar clima real do INMET | Média | Commit 9d2c58a (PR #20) | UT-11 / BDD-11, BDD-12 / RT-06 | 🟢 Executado |
| Extra | Compatibilidade de culturas por município | Baixa | PR #16 | UT-12 / — / RT-07 | 🟢 Executado |

> 🏷️ Convenção sugerida:
>
> * ✅ **UT-XX** (teste unitário)
> * 🥒 **BDD-XX** (cenário BDD)
> * 📝 **RT-XX** (roteiro manual)

---

### 🧾🧪 Casos de teste planejados (resumo)

**Testes unitários** (cada UT é uma classe de teste; entre parênteses, quantos testes ela executa)

| ID | 🧪 Tipo | 🏷️ Título | 🔐 Pré-condição | 📥 Entrada | ✅ Resultado esperado | ⭐ Prioridade | 🤖 Automatizado? |
|---|---|---|---|---|---|---|---|
| UT-01 | ✅ Unitário | `PropriedadeTest` (9) | — | Nome e município válidos, vazios, só com espaços e com espaços extras | Propriedade criada sem espaços extras; campos vazios rejeitados, também na alteração | Alta | Sim |
| UT-02 | ✅ Unitário | `TalhaoTest` (8) | — | Área ausente, NaN ou infinita; nome e cultura vazios; sem propriedade | Dados inválidos rejeitados; alteração mantém a propriedade | Alta | Sim |
| UT-03 | ✅ Unitário | `IndicadorAmbientalTest` (8) | — | Valores dentro, no limite e fora das faixas | Valores fora de 0–100 %, −20–60 °C e 0–500 mm rejeitados | Alta | Sim |
| UT-04 | ✅ Unitário | `NivelRiscoTest` (10) | — | Índices 0, 33, 34, 66, 67, 100 e fora de 0–100 | Classificação correta em cada limite; fora da faixa rejeitado | Alta | Sim |
| UT-05 | ✅ Unitário | `RiscoServiceTest` (46) | — | Combinações de indicadores ideais, moderados, críticos e ausentes | Pontos por indicador × pesos; índice e justificativa corretos; "não calculado" com dado ausente | Alta | Sim |
| UT-06 | ✅ Unitário | `PropriedadeServiceTest` (5) | Pasta temporária | Cadastro, edição, exclusão e listagem | Operações persistidas | Alta | Sim |
| UT-07 | ✅ Unitário | `TalhaoServiceTest` (7) | Propriedade cadastrada | Cadastro, área zero ou negativa, nome duplicado, edição e exclusão com vínculos | Inválidos rejeitados; edição aplicada; exclusão remove os registros vinculados | Alta | Sim |
| UT-08 | ✅ Unitário | `IndicadorServiceTest` (8) | Talhão cadastrado | Registro completo, incompleto e com data futura | Registro salvo com risco; incompletos e data futura rejeitados | Alta | Sim |
| UT-09 | ✅ Unitário | `MonitoramentoServiceTest` (6) | Talhões com e sem indicadores | Vários registros | Painel ordenado por criticidade; histórico e alertas corretos | Alta | Sim |
| UT-10 | ✅ Unitário | `OcorrenciaServiceTest` (2) e `OcorrenciaCampoTest` (2) | Talhão cadastrado | Ocorrência com tipo e descrição | Ocorrência registrada e vinculada | Média | Sim |
| UT-11 | ✅ Unitário | `InmetServiceTest` (9) e `InmetRepositoryTest` (5) | Base do INMET | Estação, período válido, invertido e longo | Importação correta, sem duplicar; períodos inválidos rejeitados | Média | Sim |
| UT-12 | ✅ Unitário | `CompatibilidadeServiceTest` (4) | Clima do município | Município com e sem dados suficientes | Culturas compatíveis e divergências corretas | Baixa | Sim |
| UT-13 | ✅ Unitário | `JsonRepositoryTest` (10) | Pasta temporária | Gravação, leitura e arquivo inexistente | Dados preservados entre execuções | Alta | Sim |
| UT-14 | ✅ Unitário | `ConversorEntradaTest` (11) | — | "12,5", "12.5", "abc", vazio | Vírgula e ponto aceitos; texto rejeitado com mensagem | Média | Sim |
| UT-15 | ✅ Unitário | `RoteiroDemonstracaoTest` (1) e `DadosDemonstracaoServiceTest` (1) | Pasta temporária | Roteiro da Fazenda Modelo; carga de demonstração | Índices 0 e 68; demonstração carregada | Média | Sim |

Os testes `CalendarioTest`, `DadosTest`, `JsonTest`, `MainTest` e `RecomendadorTest` (23 no total) cobrem o módulo de linha de comando da Sprint 1 e continuam no build.

**Cenários BDD** (`src/test/resources/features/`)

| ID | 🧪 Tipo | 🏷️ Título | 🔐 Pré-condição | 📥 Entrada | ✅ Resultado esperado | ⭐ Prioridade | 🤖 Automatizado? |
|---|---|---|---|---|---|---|---|
| BDD-01 | 🥒 BDD | Cadastro de propriedade válida | — | Fazenda Modelo, Contagem | Propriedade armazenada e listada | Alta | Sim |
| BDD-02 | 🥒 BDD | Cadastro de talhão vinculado a uma propriedade existente | Propriedade existente | Talhão A, 12 ha, Milho | Talhão vinculado à propriedade | Alta | Sim |
| BDD-03 | 🥒 BDD | Talhão sem propriedade cadastrada é rejeitado | Nenhuma propriedade | Talhão X | Cadastro rejeitado; nenhum talhão salvo | Alta | Sim |
| BDD-04 | 🥒 BDD | Cálculo de risco baixo | Talhão cadastrado | 55 / 24 / 65 / 12 | Índice 0–33, BAIXO, "não foram identificados desvios" | Alta | Sim |
| BDD-05 | 🥒 BDD | Cálculo de risco alto | Talhão cadastrado | 15 / 41 / 15 / 0 | Índice 67–100, ALTO, justificativa com a temperatura | Alta | Sim |
| BDD-06 | 🥒 BDD | Dados insuficientes | Talhão sem todos os indicadores | Temperatura ausente | "NÃO CALCULADO" e aviso de dados insuficientes | Alta | Sim |
| BDD-07 | 🥒 BDD | Indicador inválido é rejeitado | Talhão cadastrado | Umidade do solo 150 | Rejeitado com mensagem; talhão sem registros | Alta | Sim |
| BDD-08 | 🥒 BDD | Classificação nos limites das faixas (6 exemplos) | — | Índices 0, 33, 34, 66, 67, 100 | BAIXO, BAIXO, MÉDIO, MÉDIO, ALTO, ALTO | Alta | Sim |
| BDD-09 | 🥒 BDD | Dashboard com talhões de riscos diferentes | 4 talhões, um sem indicadores | Indicadores baixo, médio e alto | Ordem por criticidade e "não calculado" por último | Alta | Sim |
| BDD-10 | 🥒 BDD | Histórico preserva medições e dados persistem após reabrir | Talhão com 2 medições | Fechar e reabrir | 2 registros; mudança BAIXO → ALTO | Alta | Sim |
| BDD-11 | 🥒 BDD | Importar uma semana de dados reais da estação de Belo Horizonte | Talhão cadastrado | A521, 01–07/10/2026 | 7 registros do INMET, solo simulado, risco calculado | Média | Sim |
| BDD-12 | 🥒 BDD | Importar o mesmo período de novo não duplica registros | Período já importado | A521, 01–07/10/2026 | Nenhum registro novo; 7 informados como já importados | Média | Sim |

São 12 cenários, que executam 17 vezes, porque o BDD-08 roda uma vez para cada um dos 6 exemplos.

**Roteiros manuais** (detalhes, resultados e evidências em [`roteiros-de-teste.md`](roteiros-de-teste.md))

| ID | 🧪 Tipo | 🏷️ Título | 🔐 Pré-condição | 📥 Entrada | ✅ Resultado esperado | ⭐ Prioridade | 🤖 Automatizado? |
|---|---|---|---|---|---|---|---|
| RT-01 | 📝 Manual — fluxo principal | Cadastro de propriedade e talhão | Sistema sem dados | Fazenda Modelo, Contagem; Talhão A, 12 ha, Milho | Cadastros salvos e listados | Alta | Não* |
| RT-02 | 📝 Manual — fluxo principal | Indicadores, risco, painel, histórico e persistência | RT-01 | Registros 55/24/65/12 e 22/36/35/0 | Índices 0 (Baixo) e 68 (Alto); histórico; dados mantidos ao reabrir | Alta | Não* |
| RT-03 | 📝 Manual — validação | Campos obrigatórios | RT-01 | Município vazio; temperatura vazia | Mensagens de campo obrigatório; nada salvo | Alta | Não* |
| RT-04 | 📝 Manual — validação | Dados em formato inválido | RT-01 | Área −5; umidade "abc"; umidade 150 | Mensagens claras; nada salvo | Média | Não* |
| RT-05 | 📝 Manual — borda | Valores-limite | Sistema sem dados | 0 / 0,01 ha; mínimos e máximos; valores logo além; data futura | Limites aceitos; valores além recusados | Média | Não* |
| RT-06 | 📝 Manual — fluxo principal | Importação do INMET | RT-01 | A521, outubro/2026; períodos inválidos | 31 dias importados, sem duplicar; erros de período | Alta | Não* |
| RT-07 | 📝 Manual — fluxo principal | Compatibilidade de culturas | Demonstração carregada | Sorriso/MT | Culturas compatíveis com divergências explicadas | Média | Não* |
| RT-08 | 📝 Manual — fluxo principal | Ocorrência e edição/exclusão de talhão | Demonstração carregada | Ocorrência; área 14,5; exclusão cancelada | Ocorrência salva; área alterada; talhão mantido | Média | Não* |

\* Roteiros de sistema executados na interface real. Para registrar evidências repetíveis, os cliques foram feitos por uma ferramenta de automação que acompanha as evidências, mas que não faz parte do build nem da suíte de testes.

---

### 🗃️🧪 Dados de teste

| ID | 🧺 Conjunto | 📝 Descrição | 🧪 Como criar | 📍 Onde armazenar | 💡 Observações |
|---|---|---|---|---|---|
| DT-01 | Roteiro da Fazenda Modelo | Fazenda Modelo (Contagem), Talhão A, 12 ha, Milho; medições 55/24/65/12 e 22/36/35/0 | Digitado na interface (RT-01 a RT-04) e criado pelos testes `RoteiroDemonstracaoTest` e BDD | Pasta de dados local do SMField (JSON) | Valores fictícios; não representam o clima real de Contagem |
| DT-02 | Valores-limite | Área 0 e 0,01 ha; mínimos (0 %, −20 °C, 0 %, 0 mm); máximos (100 %, 60 °C, 100 %, 500 mm); valores logo além de cada limite; data futura | Digitado na interface (RT-05) e nos testes `IndicadorAmbientalTest`, `TalhaoTest` e `NivelRiscoTest` | Pasta de dados temporária do roteiro | Propriedade "Sítio Teste de Limites" (fictícia) |
| DT-03 | Demonstração em polos do agronegócio | 3 propriedades [DEMO] em Sorriso/MT, Rio Verde/GO e Patrocínio/MG, com 6 talhões (um deles sem indicadores, para testar o "não calculado") | Menu **Arquivo › Carregar dados de demonstração (clima real do INMET)** | Pasta de dados local do SMField | Municípios e clima reais (INMET); propriedades e ocorrências fictícias; umidade do solo simulada |
| DT-04 | Base do INMET | 634 estações automáticas, dados diários de 01/01/2026 a 31/10/2026 | Já incluída no projeto | `src/main/resources/inmet/` | Usada no RT-06, no RT-07, nos BDD-11 e BDD-12 e no UT-11 |
| DT-05 | Dados dos testes automatizados | Propriedades, talhões e indicadores criados por cada teste | Criados no próprio teste | Pastas temporárias (`@TempDir`) | Apagadas ao fim do teste; não afetam os dados do usuário |

---

### 📈 Resumo da execução

| Tipo | Resultado | Data |
|---|---|---|
| ✅ Unitários + 🥒 BDD (`mvn clean verify`, branch `main`) | 192 testes executados, 0 falhas, 0 erros (175 unitários + 17 execuções de cenários BDD) | 30/11/2026 |
| 📊 Cobertura de linhas (JaCoCo) | `service` 99,4 % · `domain` 99,0 % · `infra` 94,7 % (meta ≥ 80 % em `service` e `domain`: atingida) | 30/11/2026 |
| 📝 Roteiros | 8 executados, 8 passaram (RT-01 a RT-08) | 17, 18 e 30/11/2026 |
| 🧑‍💻 Usabilidade | Conduzido por integrante do grupo; registrado em documento próprio | — |

A interface (`ui`) não tem testes unitários automatizados; ela é verificada pelos roteiros, com captura de tela. Por isso a cobertura total do projeto é menor que a das camadas de regra.
