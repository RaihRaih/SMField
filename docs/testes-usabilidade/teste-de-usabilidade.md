# Relatório de Teste de Usabilidade — SMField

**UNA Contagem · Curso de Sistemas de Informação**
**SMField – Monitoramento Inteligente de Riscos Agrícolas por Talhão**

**Disciplina:** Gestão e Qualidade de Software · **Docente:** Rafaela Moreira

**Integrantes:** Arthur Henrique da Silva, Brener Luciano Alves Couto, João Vitor Aguiar Paixão, Raissa Kethlen Maia Rodrigues e Tayná Mariana Silva Vieira

Contagem – MG, 2026

> ⚠️ **Limitação:** os resultados são exploratórios e **não podem ser utilizados para validações reais** do produto. Documento complementar ao [`plano-de-teste.md`](plano-de-teste.md).

# 1. Resumo executivo

Este relatório registra e analisa o teste de usabilidade do protótipo SMField, sistema de apoio ao monitoramento de riscos agrícolas por talhão. O teste foi realizado com três participantes de fora do grupo, com níveis diferentes de familiaridade com tecnologia e com o tema agrícola: uma pessoa leiga no assunto, uma com experiência média e uma da área de TI.

O resultado mostrou que a facilidade de uso variou conforme o conhecimento prévio do participante. Rafael e Alef utilizaram o protótipo com tranquilidade: Rafael, que tem curso técnico em informática, não conhece lavouras e recebeu uma explicação da integrante Tayná, e Alef, que cursa Sistemas de Informação, testou remotamente. Keciane, que tem ensino médio e não tem familiaridade com o tema e pouco conhecimento com tecnologia, teve muita dificuldade e só conseguiu concluir com o auxílio da integrante Raissa. A principal conclusão é que a dificuldade está mais ligada à linguagem técnica e à falta de explicações do que ao funcionamento da interface.

Apesar disso, os três acharam a ideia interessante e entenderam que o painel mostra a probabilidade de risco com base nos dados informados. Os principais pontos de atenção foram a compreensão dos indicadores ambientais, a visibilidade dos alertas, a transparência dos critérios do índice e a clareza sobre a atualização dos dados. Como a amostra é pequena, nenhum participante pertence ao público-alvo e o protótipo usa dados de demonstração (propriedades e talhões fictícios, com clima real do INMET), os resultados devem ser considerados exploratórios.

# 2. Objetivo do teste

| **Item**      | **Descrição**                                                                                                                                                                                                                                                                                              |
|---------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Objetivo**  | Verificar se pessoas com perfis diferentes conseguem usar o protótipo do SMField para consultar o risco por talhão, entender o índice e acompanhar alertas, histórico e dados do clima.                                                                                                                    |
| **Hipóteses** | H1: o painel e a classificação de risco são compreendidos sem treinamento. H2: os fatores do índice ajudam a interpretar o resultado. H3: termos técnicos agrícolas e ambientais dificultam o uso por quem não conhece o tema.                                                                             |
| **Escopo**    | Painel de acompanhamento; classificação de risco e fatores do índice; histórico e alertas; dados meteorológicos do INMET; análise de compatibilidade climática de culturas. Propriedades, talhões e ocorrências são fictícios (marcados \[DEMO\]); o clima é real, do INMET; a umidade do solo é simulada. |

Este relatório é o documento próprio de usabilidade previsto no plano de teste do projeto (docs/testes/plano-de-teste.md). Ele complementa os testes unitários, os cenários BDD e os roteiros manuais RT-01 a RT-08, que verificam as regras e os fluxos do sistema. Na seção 6, cada tarefa indica a seção do sistema e o requisito correspondente.

# 3. Contexto do sistema

O SMField é uma proposta de sistema de informação voltada a pequenos e médios produtores rurais, consultorias agronômicas, cooperativas e profissionais de assistência técnica. Seu propósito é reunir informações ambientais e apresentá-las por talhão, apoiando a priorização de áreas que necessitam de atenção e o planejamento agrícola.

O protótipo avaliado demonstra cadastro, índice de risco com justificativas, painel, alertas na tela, histórico, importação de dados meteorológicos de 634 estações do INMET e análise de compatibilidade climática para culturas. Integrações completas com APIs, dados de solo e satélite e o aplicativo móvel fazem parte da evolução proposta e não foram consideradas funcionalidades plenamente implementadas neste teste.

# 4. Participantes

| **ID** | **Perfil**                                                                            | **Experiência**                   | **Contexto**                                    | **Observações**                                                                                                                            |
|--------|---------------------------------------------------------------------------------------|-----------------------------------|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| **P1** | Keciane, mãe da integrante Raissa Rodrigues. Ensino médio completo.                   | Leiga                             | Presencial, no dispositivo da integrante Raissa | Teve muita dificuldade por não conhecer o assunto e não ter formação em tecnologia. Concluiu com o auxílio da integrante Raissa.           |
| **P2** | Rafael, colega de trabalho da integrante Tayná Mariana. Curso técnico em informática. | Média (técnico em informática)    | Presencial, no dispositivo da integrante Tayná  | Usou o sistema com tranquilidade pela formação em informática, mas não tem conhecimento de lavoura. A integrante Tayná explicou o sistema. |
| **P3** | Alef, colega do integrante Brener Luciano. Cursa Sistemas de Informação.              | Avançada (Sistemas de Informação) | Remoto, no próprio dispositivo                  | Usou o sistema com tranquilidade pela formação em Sistemas de Informação. Precisou instalar o protótipo seguindo o README.                 |

Os três participantes são externos ao grupo, o que reduz o viés de quem conhece o sistema por dentro. Por outro lado, nenhum é produtor rural ou técnico agrícola, portanto não representam o público-alvo do SMField.

# 5. Ambiente e preparação

| **Item**           | **Descrição**                                                                                                                                                                                                                                                                                                                                                               |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Dispositivo**    | P1: dispositivo da integrante Raissa. P2: dispositivo da integrante Tayná. P3: dispositivo do próprio participante. Os aparelhos de Raissa e Tayná estavam em ótimas condições e já tinham as versões do projeto instaladas. O de Alef exigiu a instalação do protótipo conforme o README. Tipo de aparelho: notebook/PC, pois o protótipo é uma aplicação desktop em Java. |
| **Ambiente**       | Presencial para P1 e P2; remoto para P3.                                                                                                                                                                                                                                                                                                                                    |
| **Versão testada** | Branch main do repositório (Java 21), executada com mvn compile exec:java ou java -jar target/smfield.jar, conforme o README.                                                                                                                                                                                                                                               |
| **Gravação**       | Sem gravação de tela. O registro foi feito por anotações dos integrantes e pelo questionário pós-teste.                                                                                                                                                                                                                                                                     |
| **Evidências**     | Anotações das sessões, questionário pós-teste (seção 7.3) e capturas de tela do protótipo (pasta docs/evidencias/usabilidade/).                                                                                                                                                                                                                                             |

# 6. Tarefas do teste

O roteiro tem cinco tarefas baseadas em ações reais de uso, cada uma com critério de sucesso e tempo alvo para comparação. O roteiro serve de referência para os próximos ciclos de teste.

| **ID** | **Descrição**                                                                                              | **Critério de sucesso**                                        | **Tempo alvo** | **Prioridade** |
|--------|------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------|----------------|----------------|
| **T1** | Encontrar no painel o talhão com maior risco. (Seção Dashboard · RF-07)                                    | Diz o nome do talhão e se o risco é baixo, médio ou alto.      | 2 min          | Alta           |
| **T2** | Descobrir por que esse talhão recebeu essa classificação. (Seção Consulta de risco · RF-08)                | Aponta ao menos dois fatores que influenciam o índice.         | 3 min          | Alta           |
| **T3** | Localizar um alerta e o histórico do talhão. (Seção Histórico e alertas · RF-11 e RF-12)                   | Encontra o alerta e identifica a data de um registro anterior. | 3 min          | Média          |
| **T4** | Consultar dados meteorológicos do INMET de uma estação. (Seção Dados reais (INMET) · RF-13)                | Localiza a estação e informa a data dos dados.                 | 4 min          | Média          |
| **T5** | Verificar se uma cultura é compatível com a localidade. (Seção Compatibilidade de culturas · módulo extra) | Informa o resultado da compatibilidade climática.              | 4 min          | Baixa          |

# 7. Resultados

## 7.1 Visão geral

| **Participante** | **Tempo total** | **Nota de facilidade (1 a 5)** | **Resumo**                                            |
|------------------|-----------------|--------------------------------|-------------------------------------------------------|
| **P1 (Keciane)** | 20 min          | 3                              | Muita dificuldade; concluiu com auxílio da Raissa.    |
| **P2 (Rafael)**  | 15 min          | 5                              | Tranquilo; Tayná explicou o sistema.                  |
| **P3 (Alef)**    | 15 min          | 5                              | Tranquilo; testou remotamente no próprio dispositivo. |

*Os tempos correspondem à sessão inteira de cada participante, e não a cada tarefa. A nota de facilidade (1 a 5) é a percepção relatada por cada participante.*

## 7.2 Resultado por participante

Legenda de status: Concluiu, Concluiu com ajuda, Não concluiu. O status por tarefa não foi registrado individualmente durante os testes, portanto o resultado é apresentado por participante, de forma geral.

| **Participante** | **Status geral**   | **Apoio recebido**                                      | **Erros**      | **Dificuldades observadas**                                | **Comentários**                                        |
|------------------|--------------------|---------------------------------------------------------|----------------|------------------------------------------------------------|--------------------------------------------------------|
| **P1 (Keciane)** | Concluiu com ajuda | Auxílio da integrante Raissa                            | Não registrado | Muita dificuldade com o tema e com a linguagem do sistema. | Dificuldade ligada à falta de conhecimento do assunto. |
| **P2 (Rafael)**  | Concluiu           | Explicação da integrante Tayná sobre o sistema          | Não registrado | Poucas; usou com tranquilidade.                            | Não conhece lavoura, mas conseguiu usar.               |
| **P3 (Alef)**    | Concluiu           | Nenhum durante o uso. Instalou o protótipo pelo README. | Não registrado | Poucas; usou com tranquilidade.                            | Testou remotamente no próprio dispositivo.             |

## 7.3 Questionário pós-teste

| **Participante** | **Facilidade (0-10)** | **Clareza (0-10)** | **Velocidade (0-10)** | **O que mais gostou**                                                                   | **O que melhoraria**                                                                  |
|------------------|-----------------------|--------------------|-----------------------|-----------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| **P1**           | 7                     | 7                  | 5                     | Parte de reclamações e de preencher informações sobre pragas (registro de ocorrências). | Indicadores mais simples e destaque nos alertas.                                      |
| **P2**           | 10                    | 9                  | 10                    | Achou tudo interessante; destacou a parte de compatibilidade como muito bacana.         | Detalhar pesos e critérios do índice; comparação entre talhões; análises por cultura. |
| **P3**           | 10                    | 9                  | 10                    | Gostou de tudo.                                                                         | Relatórios, filtros, exportação e compartilhamento; clareza na atualização dos dados. |

## 7.4 Aspectos positivos

- Todos os participantes acharam a ideia do sistema interessante, mesmo quem não conhece o tema.

- Os três entenderam que o painel mostra a probabilidade de risco com base nos dados informados.

- Os recursos de registro de ocorrências (pragas e reclamações) e de compatibilidade foram destacados como pontos fortes.

- O painel foi considerado útil para visualizar informações e acompanhar a situação.

- A classificação de risco foi compreendida pelos participantes com alguma familiaridade com sistemas.

- A apresentação dos fatores do índice ajudou a interpretar o resultado.

- O histórico e os alertas foram valorizados.

- A importação de dados meteorológicos do INMET foi destacada como recurso útil.

# 8. Achados e melhorias

| **Achado**                                                                                                                 | **Tarefa** | **Impacto** | **Frequência**         | **Prioridade** | **Ação recomendada**                                                                         |
|----------------------------------------------------------------------------------------------------------------------------|------------|-------------|------------------------|----------------|----------------------------------------------------------------------------------------------|
| Quem não conhece o tema teve muita dificuldade e precisou de ajuda; quem tem formação em tecnologia usou com tranquilidade | Geral      | Alto        | P1 (e parcialmente P2) | Alta           | Criar glossário, explicações curtas e ajuda contextual.                                      |
| Dúvidas sobre indicadores ambientais                                                                                       | T2         | Alto        | P1                     | Alta           | Usar linguagem simples e legenda em cada indicador.                                          |
| Alertas pouco destacados                                                                                                   | T3         | Médio       | P1                     | Alta           | Diferenciar risco baixo, médio e alto por cor, ícone e texto.                                |
| Dúvidas sobre atualização e organização dos dados                                                                          | T4         | Médio       | P3                     | Alta           | Mostrar data, hora e origem dos dados, com aviso de informação desatualizada.                |
| Instalação do protótipo exigiu seguir o README                                                                             | Preparação | Médio       | P3                     | Média          | Simplificar as instruções de instalação ou disponibilizar uma versão online da demonstração. |
| Pesos e critérios do índice pouco claros                                                                                   | T2         | Médio       | P2                     | Média          | Criar tela com a metodologia e a contribuição de cada indicador.                             |
| Falta de comparação, filtros e relatórios                                                                                  | T1/T3      | Baixo       | P2, P3                 | Média          | Implementar comparação entre talhões, filtros e exportação.                                  |

# 9. Análise de usabilidade

Os três participantes, inclusive Keciane, entenderam o propósito do painel: mostrar a probabilidade de risco com base nos dados. Os resultados indicam que o núcleo visual do protótipo (painel, classificação de risco e explicação dos fatores) é utilizável por quem tem familiaridade com sistemas digitais. A dificuldade de Keciane, que só concluiu com o auxílio da Raissa, não aponta, por si só, falha de navegação: ela está relacionada à falta de conhecimento do domínio agrícola e à linguagem técnica dos indicadores. Isso confirma a hipótese H3.

Esse achado é relevante porque o público-alvo (produtores, cooperativas e técnicos) conhece a lavoura, mas pode ter pouca familiaridade digital. Assim, a interface precisa ser compreensível tanto para quem domina o tema e não domina tecnologia quanto o inverso. Os testes atuais cobrem perfis com apenas uma dessas características, e nenhum deles equivale ao usuário real. A usabilidade não deve ser considerada validada. Um novo ciclo de testes, após as melhorias, permitirá verificar se as dificuldades foram reduzidas.

# 10. Recomendações priorizadas

- **Prioridade alta:** dar maior destaque visual aos alertas e diferenciar claramente risco baixo, médio e alto, com cor, ícone e texto.

- **Prioridade alta:** simplificar os indicadores ambientais e incluir explicações curtas, linguagem acessível e ajuda contextual.

- **Prioridade alta:** exibir data, hora e origem da atualização dos dados, com aviso quando estiverem desatualizados.

- **Prioridade média:** apresentar os pesos e critérios do índice de risco e como cada indicador contribui para o resultado.

- **Prioridade média:** implementar comparação entre talhões e filtros para facilitar análise e priorização.

- **Prioridade média:** criar relatórios e opções de exportação e compartilhamento para usuários técnicos e cooperativas.

- **Próximo ciclo:** repetir os testes com produtores rurais e técnicos agrícolas, incluindo pessoas com diferentes níveis de familiaridade digital, registrando sucesso por tarefa, tempo, erros e comentários.

# 11. Limitações

- Apenas três participantes, o que não representa todo o público potencial.

- Nenhum participante é produtor rural ou profissional agrícola.

- O teste foi feito com o protótipo e dados de demonstração (propriedades fictícias, clima do INMET e umidade do solo simulada), fora de uma rotina agrícola real.

- Dois participantes receberam apoio de integrantes do grupo (Raissa e Tayná), o que pode ter influenciado o resultado.

- As condições de teste não foram idênticas: dois participantes testaram presencialmente em dispositivos do grupo e um testou remotamente, após instalar o protótipo.

- Não há registro formal de status, erros e tempo por tarefa; os resultados são gerais por participante.

- Integrações com solo, satélite e APIs não estão totalmente implementadas.

- Nenhuma melhoria foi aplicada após o teste, então ainda precisam ser validadas.

- As faixas de referência do índice de risco são hipóteses acadêmicas, não validadas agronomicamente, e o teste não avaliou se elas são adequadas.

# 12. Evidências

As evidências do teste são: as anotações feitas pelos integrantes durante as sessões; o questionário pós-teste (seção 7.3); as capturas de tela do protótipo, guardadas em docs/evidencias/usabilidade/; e o plano e os roteiros de teste do projeto (docs/testes/plano-de-teste.md e docs/testes/roteiros-de-teste.md).

# 13. Conclusão e decisão

| **Item**                        | **Resultado**                                                                                                                                                                                                                                                                                         |
|---------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Principais pontos positivos** | Todos acharam a ideia interessante e entenderam que o painel mostra a probabilidade de risco com base nos dados; painel e classificação de risco compreendidos por quem tinha alguma familiaridade; fatores do índice ajudam na interpretação; histórico, alertas e dados do INMET foram valorizados. |
| **Principais dificuldades**     | Usuária sem conhecimento do tema teve muita dificuldade e precisou de auxílio; indicadores técnicos sem explicação; atualização dos dados pouco clara; alertas pouco destacados.                                                                                                                      |
| **Top 3 melhorias**             | 1\) Explicar indicadores em linguagem simples. 2) Destacar alertas por nível de risco. 3) Mostrar data e origem dos dados.                                                                                                                                                                            |
| **Go/No-Go para entrega**       | Go condicional: o protótipo funciona para quem tem familiaridade, mas precisa de ajuda contextual antes de ser testado com produtores.                                                                                                                                                                |
| **Links de evidência**          | Anotações das sessões, questionário pós-teste (seção 7.3) e capturas de tela em docs/evidencias/usabilidade/; plano e roteiros de teste em docs/testes/.                                                                                                                                              |

O SMField demonstra potencial como ferramenta de apoio à decisão, mas esta avaliação é preliminar e não substitui testes com produtores rurais e profissionais de assistência técnica em contexto real de uso.

# 14. Referências

MOREIRA, Rafaela. Fundamentos de Testes. Material da disciplina Gestão e Qualidade de Software. Disponível em: https://rafaela-moreira.gitbook.io/gestao-e-qualidade-de-software/material/fundamentos-de-testes. Acesso em: 30 nov. 2026.

SMFIELD. SMField: Monitoramento Inteligente de Riscos Agrícolas por Talhão com Dados Abertos de Clima, Solo e Satélite. Artigo da avaliação A3. Documento fornecido pelo grupo, 2026. Seção 2.5 - Protótipo e validação.
