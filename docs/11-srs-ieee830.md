# Especificação de Requisitos de Software (SRS) — ConectaGlobal

**Sistema de Gestão de Oportunidades Internacionais**  
Disciplina: Requisitos e Modelagem de Sistemas — Universidade de Fortaleza, 2026.2 — Grupo 3  
Documento estruturado conforme o padrão **IEEE 830-1998**, com os requisitos detalhados organizados por caso de uso.

## Histórico de versões

| Data | Versão | Descrição | Autor |
|---|---|---|---|
| 30/11/2026 | 1.0 | Especificação formal consolidada a partir dos artefatos da Sprint 1, organizada no padrão IEEE 830. | Allison de Oliveira Girão e Maria Rafaele Gomes de Araújo |

---

## Sumário

1. [Introdução](#1-introdução) — [1.1 Propósito](#11-propósito) · [1.2 Escopo](#12-escopo) · [1.3 Definições, acrônimos e abreviações](#13-definições-acrônimos-e-abreviações) · [1.4 Referências](#14-referências) · [1.5 Visão geral do documento](#15-visão-geral-do-documento)
2. [Descrição geral](#2-descrição-geral) — [2.1 Perspectiva do produto](#21-perspectiva-do-produto) · [2.2 Funções do produto](#22-funções-do-produto) · [2.3 Características dos usuários](#23-características-dos-usuários) · [2.4 Restrições](#24-restrições) · [2.5 Suposições e dependências](#25-suposições-e-dependências) · [2.6 Requisitos postergados](#26-requisitos-postergados)
3. [Requisitos específicos](#3-requisitos-específicos) — [3.1 Interfaces externas](#31-interfaces-externas) · [3.2 Requisitos funcionais por caso de uso](#32-requisitos-funcionais-por-caso-de-uso) · [3.3 Requisitos de desempenho](#33-requisitos-de-desempenho) · [3.4 Restrições de projeto](#34-restrições-de-projeto) · [3.5 Atributos do sistema](#35-atributos-do-sistema) · [3.6 Outros requisitos](#36-outros-requisitos)
4. [Apêndice A — Matriz de rastreabilidade](#apêndice-a--matriz-de-rastreabilidade)
5. [Apêndice B — Verificação de consistência](#apêndice-b--verificação-de-consistência)
6. [Apêndice C — Limitações desta especificação](#apêndice-c--limitações-desta-especificação)

---

## 1. Introdução

### 1.1 Propósito

Este documento especifica os requisitos de software do ConectaGlobal, sistema proposto para apoiar a gestão de oportunidades de mobilidade acadêmica internacional no contexto do Núcleo de Estratégias Internacionais (NEI) da Universidade de Fortaleza.

Destina-se à equipe do projeto, à banca avaliadora da disciplina e a representantes do NEI que venham a validar a proposta. Consolida, em forma de especificação, o conteúdo elicitado e modelado na etapa anterior.

Trata-se de **exercício acadêmico**. O documento não descreve um sistema existente nem constitui especificação homologada pela instituição.

### 1.2 Escopo

**Nome do produto:** ConectaGlobal — Sistema de Gestão de Oportunidades Internacionais.

O sistema reúne em um único ambiente a divulgação de oportunidades internacionais, a verificação prévia de elegibilidade pelo próprio estudante, o registro e o acompanhamento de candidaturas, a gestão dessas candidaturas pela equipe do NEI, os recursos de preparação e os recursos de pós-intercâmbio e colaboração entre participantes.

**O sistema fará:** publicar e manter oportunidades, convênios e bolsas; permitir consulta com filtros; apresentar resultado indicativo de elegibilidade; registrar candidaturas com documentos; acompanhar situação e histórico; apoiar a análise pela equipe responsável; emitir notificações; disponibilizar recursos de preparação e integração; reunir relatos, mentoria e atividades colaborativas sob moderação; produzir relatórios gerenciais.

**O sistema não fará:** tomar decisões oficiais de seleção ou concessão de bolsa; substituir a análise acadêmica de aproveitamento de créditos; representar aceitação por instituição de destino; executar processos financeiros, de emissão de documentos oficiais ou de matrícula; integrar-se a sistemas institucionais sem autorização previamente estabelecida.

**Benefício esperado:** reduzir a dispersão de informações sobre mobilidade internacional, dar ao estudante visibilidade sobre o andamento da sua candidatura e dar à equipe do NEI um registro organizado e rastreável do processo.

### 1.3 Definições, acrônimos e abreviações

| Termo | Significado |
|---|---|
| NEI | Núcleo de Estratégias Internacionais da Unifor, área responsável pela mobilidade acadêmica internacional |
| Oportunidade | Edital, programa, convênio ou chamada de mobilidade publicada no sistema |
| Manifestação de interesse | Registro inicial do estudante indicando interesse em uma oportunidade |
| Candidatura | Registro formal do estudante em uma oportunidade, com dados e documentos |
| Elegibilidade | Atendimento aos critérios cadastrados para uma oportunidade específica |
| Autoavaliação | Comparação indicativa, feita pelo estudante, entre seus dados e os critérios cadastrados |
| Portfólio digital | Conjunto de dados e documentos do estudante reaproveitáveis entre candidaturas |
| Incoming student | Estudante estrangeiro recebido pela instituição |
| RF / RNF / RN | Requisito funcional / requisito não funcional / regra de negócio |
| CDU / NEC / F | Caso de uso / necessidade identificada / funcionalidade do catálogo |
| SRS | Software Requirements Specification |

O glossário completo do projeto está em `docs/09-glossario.md`.

### 1.4 Referências

| Referência | Identificação |
|---|---|
| IEEE Std 830-1998 — Recommended Practice for Software Requirements Specifications | Padrão estrutural deste documento |
| Projeto de Extensão — Internacionalização, Requisitos e Modelagem de Sistemas (Unifor) | Documentação-base, referenciada como AD-01 |
| Propostas de Projetos de Sistemas — Internacionalização e ENADE (Unifor) | Documentação-base, referenciada como AD-02 |
| Repositório LAPIS — templates e processo da disciplina | AD-03 |
| Documento de Visão da Demanda | `docs/01-visao-da-demanda.md` |
| Análise documental e elicitação | `docs/03-analise-documental-e-elicitacao.md` |
| Especificações de casos de uso | `docs/casos-de-uso/` |
| Revisão de consistência | `docs/12-revisao-consistencia.md` |
| Diagramas UML | `uml/diagramas.md` |

### 1.5 Visão geral do documento

A seção 2 descreve o produto em termos gerais: perspectiva, funções, usuários, restrições e dependências. A seção 3 apresenta os requisitos detalhados, organizados por caso de uso e acompanhados das regras de negócio e dos requisitos não funcionais aplicáveis. A seção 4 reúne a rastreabilidade e as pendências.

---

## 2. Descrição geral

### 2.1 Perspectiva do produto

O ConectaGlobal é um produto novo e autônomo, proposto como aplicação web responsiva, sem substituir sistema existente. Não se pressupõe integração com sistema acadêmico, serviço de autenticação institucional ou plataforma de terceiros: nenhuma integração foi confirmada, e a possibilidade permanece registrada como questão aberta (PQ-05, RNF-18).

A organização lógica proposta está no diagrama de componentes (`uml/componentes.svg`) e a topologia no diagrama de implantação (`uml/implantacao.svg`). O ambiente real de hospedagem não foi definido nesta etapa (RNF-26).

### 2.2 Funções do produto

O produto organiza-se em cinco módulos:

| Módulo | Função |
|---|---|
| M01 — Estudante | Consultar oportunidades, verificar elegibilidade, manter portfólio, registrar e acompanhar candidatura, acessar recursos de preparação |
| M02 — Gestão (NEI) | Publicar e manter oportunidades, convênios e bolsas; analisar candidaturas; emitir notificações; consultar relatórios |
| M03 — Pós-intercâmbio | Compartilhar relatos, participar de mentoria, registrar aproveitamento de créditos |
| M04 — Colaborativo | Tandem de idiomas, eventos, fórum, recursos de integração para estudantes recebidos, moderação de conteúdo |
| M05 — Acesso e Administração | Acesso identificado por perfil, gestão de usuários e permissões |

O catálogo completo de funcionalidades (F-01 a F-19), com prioridade, valor e frequência, está na seção 7 da Visão da Demanda.

### 2.3 Características dos usuários

| Ator | Perfil | Frequência de uso | Conhecimento técnico esperado |
|---|---|---|---|
| AT-01 Estudante | Aluno de graduação candidato à mobilidade | Alta nos períodos de edital | Usuário comum de aplicações web |
| AT-02 Equipe do NEI | Responsável pela operação da mobilidade | Diária | Usuário comum, com conhecimento do processo |
| AT-03 Coordenador de curso | Apoia a análise acadêmica | Eventual | Usuário comum |
| AT-04 Professor | Participa de atividades colaborativas | Eventual | Usuário comum |
| AT-05 Estudante estrangeiro recebido | Incoming student em integração | Média no período de recepção | Usuário comum; pode não ler português |
| AT-06 Ex-intercambista | Compartilha relatos e atua como mentor | Eventual | Usuário comum |
| AT-07 Administrador do sistema | Gerencia contas, perfis e parâmetros | Baixa | Perfil técnico |

A presença de AT-05 entre os atores motiva os requisitos de internacionalização da interface (RNF-28 e RNF-29).

### 2.4 Restrições

| Restrição | Origem |
|---|---|
| O sistema não toma decisões oficiais de seleção nem concede bolsas | RN-04, RN-11; seção 6.2 da Visão |
| O registro de aproveitamento de créditos é informativo; a decisão é das instâncias acadêmicas | RN-20 |
| Nenhuma integração com sistema institucional está confirmada | RNF-18, PQ-05 |
| O método de autenticação não está definido; não se presume SSO institucional | RNF-08, RF-21 |
| O ambiente de hospedagem não está definido, o que mantém em aberto metas numéricas de desempenho e disponibilidade | RNF-01, RNF-02, RNF-06, RNF-26 |
| Dados pessoais e documentos têm acesso restrito ao titular e a perfis autorizados | RN-13, RN-15, RN-16, RNF-07, RNF-10 |
| Conteúdo colaborativo só é publicado após decisão registrada de moderação | RN-12, RN-18 |
| Projeto acadêmico sem validação institucional: entrevistas e homologações não foram realizadas | `docs/03`, seção 5 |

### 2.5 Suposições e dependências

- Supõe-se que as oportunidades sejam cadastradas e mantidas por equipe responsável identificada, conforme exigido por RN-01.
- Supõe-se que os critérios de elegibilidade sejam parametrizáveis por oportunidade, e não globais (RN-02, RN-03).
- Supõe-se que o estudante tenha acesso aos documentos que precisa anexar.
- O sistema depende de um mecanismo de autenticação a definir e de armazenamento de arquivos para documentos.
- Os valores de elegibilidade citados na documentação-base (matrícula ativa, 30% a 70% do curso concluído, média igual ou superior a 7,0, ausência de reprovações) são tratados como **exemplo de parametrização**, não como regra institucional vigente, conforme registrado na evidência EV-11.

### 2.6 Requisitos postergados

As questões e pendências PQ-01 a PQ-09, registradas na seção 9 da Visão da Demanda, permanecem abertas e condicionam o detalhamento de etapas futuras. Entre elas: a confirmação dos critérios de elegibilidade reais, a distinção entre manifestação de interesse e candidatura formal, a definição dos estados da candidatura, os critérios de recusa na moderação, os idiomas exigidos na interface e a possibilidade de consulta pública ao catálogo sem identificação.

---

## 3. Requisitos específicos

### 3.1 Interfaces externas

#### 3.1.1 Interfaces com o usuário

Aplicação web responsiva, operável em navegador de desktop e em dispositivo móvel (RNF-19, RNF-20). As telas estão definidas em `prototipos/wireframes/` e demonstradas no protótipo navegável.

| Característica | Definição |
|---|---|
| Telas especificadas | Consulta de oportunidades, detalhe e autoavaliação, registro de candidatura, acompanhamento, painel e análise do NEI, moderação |
| Idiomas | Português e inglês, no mínimo, com seleção de idioma (RNF-28); idiomas exigidos a confirmar (PQ-08) |
| Formatos apresentados | Datas, prazos e valores monetários conforme o idioma selecionado (RNF-29) |
| Mensagens de erro | Devem indicar o campo ou a condição não atendida, sem expor dado pessoal de terceiros nem detalhe técnico interno (RNF-07, RNF-10). No acesso, a mensagem não revela qual credencial está incorreta (CDU-15, fluxo E1) |
| Acessibilidade | Contraste, navegação por teclado e rótulos associados aos campos (RNF-21, RNF-22) |

#### 3.1.2 Interfaces de hardware

Não há requisito específico de hardware além do dispositivo do usuário.

#### 3.1.3 Interfaces de software

Nenhuma integração com sistema externo está especificada. Não se pressupõe integração com sistema acadêmico, serviço de autenticação institucional ou plataforma de terceiros. Caso alguma venha a ser autorizada, deverá ser tratada como requisito novo, com definição de origem, destino, formato e periodicidade dos dados (RNF-18, PQ-05).

#### 3.1.4 Interfaces de comunicação

Comunicação por protocolo seguro entre o dispositivo do usuário e o ambiente de aplicação, e entre os servidores de aplicação e de persistência, conforme a topologia de `uml/implantacao.svg`. Protocolos e portas específicos dependem da definição do ambiente (RNF-26).

#### 3.1.5 Dados de entrada sujeitos a validação

| Entrada | Validação |
|---|---|
| Dados de autoavaliação | Percentual do curso e média numéricos; comparação com os critérios cadastrados para a oportunidade (RN-02, RN-03) |
| Documentos da candidatura | Conjunto exigido pela oportunidade correspondente (RN-06); formato e tamanho aceitos a definir |
| Envio de candidatura | Recusado após o prazo cadastrado na oportunidade (RN-09) |
| Publicação de oportunidade | Identificação, descrição, modalidade, destino, prazo e responsável pela atualização obrigatórios (RN-01) |

### 3.2 Requisitos funcionais por caso de uso

Esta seção organiza os requisitos funcionais pelos casos de uso que os realizam, conforme solicitado. Cada caso de uso possui especificação completa, em 16 seções, no arquivo indicado.

#### M01 — Módulo do Estudante

##### CDU-01 — Consultar Oportunidades Internacionais

| | |
|---|---|
| **Requisitos funcionais** | **RF-01** — O sistema deve permitir ao estudante consultar oportunidades internacionais publicadas<br>**RF-02** — O sistema deve permitir filtrar oportunidades por país, área, duração, modalidade e prazo<br>**RF-03** — O sistema deve apresentar detalhes da oportunidade, incluindo requisitos, prazos, benefícios e documentos |
| **Atores** | AT-01 |
| **Regras de negócio** | RN-01, RN-03 |
| **Requisitos não funcionais** | RNF-01, RNF-03, RNF-12, RNF-13, RNF-15 |
| **Histórias do backlog** | US-01, US-02, US-03 |
| **Especificação completa** | [`CDU-01-Consultar-Oportunidades-Internacionais.md`](casos-de-uso/M01-modulo-do-estudante/CDU-01-Consultar-Oportunidades-Internacionais.md) |

##### CDU-02 — Verificar Elegibilidade Inicial

| | |
|---|---|
| **Requisitos funcionais** | **RF-04** — O sistema deve permitir ao estudante realizar autoavaliação inicial de elegibilidade conforme critérios cadastrados para a oportunidade |
| **Atores** | AT-01 |
| **Regras de negócio** | RN-02, RN-03, RN-04 |
| **Requisitos não funcionais** | RNF-06, RNF-07, RNF-10, RNF-12 |
| **Histórias do backlog** | US-04 |
| **Especificação completa** | [`CDU-02-Verificar-Elegibilidade-Inicial.md`](casos-de-uso/M01-modulo-do-estudante/CDU-02-Verificar-Elegibilidade-Inicial.md) |

##### CDU-03 — Registrar Candidatura

| | |
|---|---|
| **Requisitos funcionais** | **RF-06** — O sistema deve permitir ao estudante registrar manifestação de interesse ou candidatura a uma oportunidade |
| **Atores** | AT-01 |
| **Regras de negócio** | RN-05, RN-06, RN-09 |
| **Requisitos não funcionais** | RNF-05, RNF-07, RNF-09, RNF-10 |
| **Histórias do backlog** | US-06 |
| **Especificação completa** | [`CDU-03-Registrar-Candidatura.md`](casos-de-uso/M01-modulo-do-estudante/CDU-03-Registrar-Candidatura.md) |

##### CDU-04 — Acompanhar Candidatura

| | |
|---|---|
| **Requisitos funcionais** | **RF-07** — O sistema deve permitir ao estudante organizar e consultar documentos e pendências da candidatura<br>**RF-08** — O sistema deve apresentar ao estudante o status e o histórico de sua candidatura |
| **Atores** | AT-01 |
| **Regras de negócio** | RN-06, RN-07, RN-15 |
| **Requisitos não funcionais** | RNF-07, RNF-09, RNF-11, RNF-12 |
| **Histórias do backlog** | US-07 |
| **Especificação completa** | [`CDU-04-Acompanhar-Candidatura.md`](casos-de-uso/M01-modulo-do-estudante/CDU-04-Acompanhar-Candidatura.md) |

##### CDU-10 — Consultar Recursos de Preparação

| | |
|---|---|
| **Requisitos funcionais** | **RF-05** — O sistema deve disponibilizar recursos de preparação sobre idiomas, cultura e planejamento financeiro |
| **Atores** | AT-01 |
| **Regras de negócio** | Nenhuma regra específica: caso de consulta a conteúdo informativo |
| **Requisitos não funcionais** | RNF-03, RNF-12, RNF-13, RNF-15 |
| **Histórias do backlog** | US-05 |
| **Especificação completa** | [`CDU-10-Consultar-Recursos-de-Preparacao.md`](casos-de-uso/M01-modulo-do-estudante/CDU-10-Consultar-Recursos-de-Preparacao.md) |

##### CDU-16 — Manter Portfólio Digital

| | |
|---|---|
| **Requisitos funcionais** | **RF-22** — O sistema deve permitir ao estudante manter um portfólio digital com dados acadêmicos e documentos reutilizáveis entre candidaturas |
| **Atores** | AT-01 |
| **Regras de negócio** | RN-15 |
| **Requisitos não funcionais** | RNF-05, RNF-07, RNF-10, RNF-11, RNF-14 |
| **Histórias do backlog** | US-20 |
| **Especificação completa** | [`CDU-16-Manter-Portfolio-Digital.md`](casos-de-uso/M01-modulo-do-estudante/CDU-16-Manter-Portfolio-Digital.md) |


#### M02 — Módulo de Gestão (NEI)

##### CDU-05 — Gerenciar Oportunidades

| | |
|---|---|
| **Requisitos funcionais** | **RF-09** — O sistema deve permitir à equipe do NEI cadastrar, editar, publicar, suspender e encerrar oportunidades e editais |
| **Atores** | AT-02 |
| **Regras de negócio** | RN-01, RN-08, RN-13, RN-14 |
| **Requisitos não funcionais** | RNF-07, RNF-09, RNF-10 |
| **Histórias do backlog** | US-08 |
| **Especificação completa** | [`CDU-05-Gerenciar-Oportunidades.md`](casos-de-uso/M02-modulo-de-gestao-nei/CDU-05-Gerenciar-Oportunidades.md) |

##### CDU-06 — Gerenciar Convênios e Bolsas

| | |
|---|---|
| **Requisitos funcionais** | **RF-10** — O sistema deve permitir à equipe do NEI cadastrar e manter instituições parceiras, convênios e bolsas |
| **Atores** | AT-02 |
| **Regras de negócio** | RN-08, RN-14 |
| **Requisitos não funcionais** | RNF-07, RNF-09 |
| **Histórias do backlog** | US-09 |
| **Especificação completa** | [`CDU-06-Gerenciar-Convenios-e-Bolsas.md`](casos-de-uso/M02-modulo-de-gestao-nei/CDU-06-Gerenciar-Convenios-e-Bolsas.md) |

##### CDU-07 — Analisar Candidaturas

| | |
|---|---|
| **Requisitos funcionais** | **RF-11** — O sistema deve permitir à equipe do NEI consultar candidaturas recebidas<br>**RF-12** — O sistema deve permitir à equipe do NEI registrar observações e atualizar o status da candidatura |
| **Atores** | AT-02, AT-03 |
| **Regras de negócio** | RN-07, RN-10, RN-11, RN-15 |
| **Requisitos não funcionais** | RNF-07, RNF-09, RNF-11 |
| **Histórias do backlog** | US-10 |
| **Especificação completa** | [`CDU-07-Analisar-Candidaturas.md`](casos-de-uso/M02-modulo-de-gestao-nei/CDU-07-Analisar-Candidaturas.md) |

##### CDU-08 — Gerenciar Notificações

| | |
|---|---|
| **Requisitos funcionais** | **RF-13** — O sistema deve emitir notificações sobre prazos, pendências e mudanças de status |
| **Atores** | AT-01, AT-02 |
| **Regras de negócio** | RN-17 |
| **Requisitos não funcionais** | RNF-07, RNF-09, RNF-11 |
| **Histórias do backlog** | US-11 |
| **Especificação completa** | [`CDU-08-Gerenciar-Notificacoes.md`](casos-de-uso/M02-modulo-de-gestao-nei/CDU-08-Gerenciar-Notificacoes.md) |

##### CDU-09 — Consultar Relatórios Gerenciais

| | |
|---|---|
| **Requisitos funcionais** | **RF-18** — O sistema deve gerar relatórios gerenciais sobre candidaturas, perfis de interesse e destinos procurados |
| **Atores** | AT-02 |
| **Regras de negócio** | RN-16 |
| **Requisitos não funcionais** | RNF-01, RNF-07, RNF-11 |
| **Histórias do backlog** | US-12 |
| **Especificação completa** | [`CDU-09-Consultar-Relatorios-Gerenciais.md`](casos-de-uso/M02-modulo-de-gestao-nei/CDU-09-Consultar-Relatorios-Gerenciais.md) |


#### M03 — Módulo Pós-intercâmbio

##### CDU-11 — Compartilhar Relatos e Participar de Mentoria

| | |
|---|---|
| **Requisitos funcionais** | **RF-14** — O sistema deve permitir o registro e a consulta de relatos de experiência de mobilidade<br>**RF-15** — O sistema deve permitir a participação em atividades de mentoria entre estudantes e ex-intercambistas |
| **Atores** | AT-01, AT-06 |
| **Regras de negócio** | RN-12, RN-18 |
| **Requisitos não funcionais** | RNF-07, RNF-11, RNF-12, RNF-13 |
| **Histórias do backlog** | US-13, US-14 |
| **Especificação completa** | [`CDU-11-Compartilhar-Relatos-e-Participar-de-Mentoria.md`](casos-de-uso/M03-modulo-pos-intercambio/CDU-11-Compartilhar-Relatos-e-Participar-de-Mentoria.md) |

##### CDU-17 — Registrar Aproveitamento de Créditos

| | |
|---|---|
| **Requisitos funcionais** | **RF-23** — O sistema deve permitir o registro e a consulta de informações relacionadas ao aproveitamento de créditos da mobilidade realizada |
| **Atores** | AT-01, AT-02, AT-03 |
| **Regras de negócio** | RN-20 |
| **Requisitos não funcionais** | RNF-05, RNF-07, RNF-09, RNF-10, RNF-14 |
| **Histórias do backlog** | US-21 |
| **Especificação completa** | [`CDU-17-Registrar-Aproveitamento-de-Creditos.md`](casos-de-uso/M03-modulo-pos-intercambio/CDU-17-Registrar-Aproveitamento-de-Creditos.md) |


#### M04 — Módulo Colaborativo

##### CDU-12 — Participar de Atividades Colaborativas

| | |
|---|---|
| **Requisitos funcionais** | **RF-16** — O sistema deve disponibilizar espaço Tandem para troca de idiomas entre participantes<br>**RF-17** — O sistema deve permitir divulgar e consultar eventos, workshops, palestras e fórum de dúvidas |
| **Atores** | AT-01, AT-04, AT-05, AT-06 |
| **Regras de negócio** | RN-12, RN-18 |
| **Requisitos não funcionais** | RNF-07, RNF-11, RNF-12, RNF-13 |
| **Histórias do backlog** | US-15, US-16 |
| **Especificação completa** | [`CDU-12-Participar-de-Atividades-Colaborativas.md`](casos-de-uso/M04-modulo-colaborativo/CDU-12-Participar-de-Atividades-Colaborativas.md) |

##### CDU-13 — Consultar Recursos de Integração

| | |
|---|---|
| **Requisitos funcionais** | **RF-20** — O sistema deve permitir ao estudante estrangeiro recebido consultar informações e recursos de integração |
| **Atores** | AT-05 |
| **Regras de negócio** | Nenhuma regra específica: caso de consulta a conteúdo informativo |
| **Requisitos não funcionais** | RNF-03, RNF-12, RNF-13, RNF-15 |
| **Histórias do backlog** | US-17 |
| **Especificação completa** | [`CDU-13-Consultar-Recursos-de-Integracao.md`](casos-de-uso/M04-modulo-colaborativo/CDU-13-Consultar-Recursos-de-Integracao.md) |

##### CDU-18 — Moderar Conteúdo Colaborativo

| | |
|---|---|
| **Requisitos funcionais** | **RF-24** — O sistema deve permitir a um perfil autorizado analisar, aprovar, recusar ou remover conteúdo colaborativo publicado por participantes |
| **Atores** | AT-01, AT-02, AT-05, AT-06 |
| **Regras de negócio** | RN-12, RN-18 |
| **Requisitos não funcionais** | RNF-07, RNF-09, RNF-11, RNF-14, RNF-22 |
| **Histórias do backlog** | US-22 |
| **Especificação completa** | [`CDU-18-Moderar-Conteudo-Colaborativo.md`](casos-de-uso/M04-modulo-colaborativo/CDU-18-Moderar-Conteudo-Colaborativo.md) |


#### M05 — Acesso e Administração

##### CDU-15 — Acessar o Sistema

| | |
|---|---|
| **Requisitos funcionais** | **RF-21** — O sistema deve permitir que o usuário acesse o sistema de forma identificada, com perfil associado às funcionalidades autorizadas |
| **Atores** | AT-01, AT-02, AT-03, AT-04, AT-05, AT-06, AT-07 |
| **Regras de negócio** | RN-13, RN-19 |
| **Requisitos não funcionais** | RNF-07, RNF-08, RNF-09, RNF-14, RNF-27 |
| **Histórias do backlog** | US-19 |
| **Especificação completa** | [`CDU-15-Acessar-o-Sistema.md`](casos-de-uso/M05-acesso-e-administracao/CDU-15-Acessar-o-Sistema.md) |

##### CDU-14 — Gerenciar Usuários e Permissões

| | |
|---|---|
| **Requisitos funcionais** | **RF-19** — O sistema deve permitir ao administrador gerenciar usuários, perfis e permissões |
| **Atores** | AT-07 |
| **Regras de negócio** | RN-13, RN-14 |
| **Requisitos não funcionais** | RNF-07, RNF-08, RNF-09, RNF-11 |
| **Histórias do backlog** | US-18 |
| **Especificação completa** | [`CDU-14-Gerenciar-Usuarios-e-Permissoes.md`](casos-de-uso/M05-acesso-e-administracao/CDU-14-Gerenciar-Usuarios-e-Permissoes.md) |


### 3.3 Requisitos de desempenho

| ID | Requisito |
|---|---|
| RNF-01 | Comportamento temporal — Consultas de oportunidades e candidaturas devem apresentar retorno em tempo adequado ao uso. Limite numérico: A definir na P2 após definição do ambiente e carga esperada. |
| RNF-02 | Capacidade — A solução deve suportar o volume de usuários, oportunidades e candidaturas previsto para o escopo acadêmico. Limites: A definir. |

As metas numéricas dependem da definição do ambiente e da carga esperada (RNF-26) e permanecem a definir.

### 3.4 Restrições de projeto

| ID | Requisito |
|---|---|
| RNF-03 | Adaptabilidade — A interface deve se adaptar a navegadores modernos em desktop e dispositivos móveis; verificar por testes em larguras de tela distintas. |
| RNF-04 | Escalabilidade — A organização modular deve permitir evolução de módulos sem exigir reescrita integral da solução; verificar pela separação das responsabilidades. |
| RNF-18 | Interoperabilidade — Nenhuma integração externa está confirmada nesta versão. Qualquer integração futura deverá definir autorização, contrato, dados e tratamento de falhas antes de ser especificada. |
| RNF-19 | Completude funcional — As funções implementadas deverão corresponder aos requisitos aprovados e aos casos de uso relacionados; verificar matriz de rastreabilidade. |
| RNF-20 | Corretude funcional — Resultados de filtros, validações e atualizações devem corresponder aos dados e regras cadastrados; verificar por testes funcionais. |

### 3.5 Atributos do sistema

**Segurança e privacidade**

| ID | Requisito |
|---|---|
| RNF-07 | Confidencialidade — Dados de candidatura e documentos devem ser acessíveis apenas ao próprio candidato e a perfis autorizados; verificar por testes de autorização. |
| RNF-08 | Autenticidade — A solução deve identificar usuários antes de permitir operações restritas; método de autenticação: A definir. |
| RNF-27 | Gestão de sessão — A sessão do usuário autenticado deve ser encerrada por inatividade e no logout explícito, impedindo reuso do acesso; tempo de expiração: A definir na P2. Relacionado a RF-21. |
| RNF-09 | Auditabilidade — Alterações relevantes em oportunidades e status de candidaturas devem registrar usuário responsável, data/hora e operação; verificar histórico. |
| RNF-10 | Finalidade e necessidade — A solução deve solicitar e tratar apenas dados necessários às funcionalidades previstas; campos e finalidades devem ser documentados na SRS. |
| RNF-11 | Tratamento — O acesso, armazenamento, retenção e eventual compartilhamento de dados pessoais devem observar a LGPD e política a definir; verificar matriz de dados e permissões. |

**Confiabilidade e disponibilidade**

| ID | Requisito |
|---|---|
| RNF-05 | Integridade/recuperabilidade — Operações de cadastro e atualização devem preservar consistência dos registros; cenários de falha e recuperação serão especificados na P2. |
| RNF-06 | Disponibilidade — A disponibilidade esperada deverá ser definida conforme ambiente de implantação; meta percentual: A definir. |

**Usabilidade, acessibilidade e internacionalização**

| ID | Requisito |
|---|---|
| RNF-12 | Facilidade de aprendizado — A interface deve apresentar rótulos claros e navegação consistente; verificar por roteiro de teste com usuários. |
| RNF-13 | Inclusividade — A interface deve considerar WCAG 2.2 nível AA como referência de acessibilidade; verificar contraste, navegação por teclado, textos alternativos e estrutura semântica. |
| RNF-14 | Operabilidade — As funções principais devem estar organizadas por perfil e módulo, com mensagens claras de sucesso, erro e pendência; verificar nos fluxos do protótipo. |
| RNF-15 | Responsividade — As telas devem manter legibilidade e operação em desktop e dispositivos móveis; verificar em resoluções representativas. |
| RNF-28 | Internacionalização — A interface e os conteúdos informativos devem ser preparados para disponibilização em mais de um idioma, no mínimo português e inglês, sem exigir reescrita das telas; verificar pela externalização dos rótulos e pela existência de um mecanismo de seleção de idioma. |
| RNF-29 | Localização de dados — Datas, prazos e valores monetários devem ser apresentados em formato compatível com o idioma selecionado; verificar nas telas de oportunidades e candidaturas. |

**Manutenibilidade**

| ID | Requisito |
|---|---|
| RNF-16 | Modularidade — A solução deve separar responsabilidades de oportunidades, candidaturas, gestão, conteúdos e colaboração; verificar arquitetura lógica. |
| RNF-17 | Testabilidade — Requisitos funcionais devem possuir critérios de aceitação e cenários de teste rastreáveis; verificar matriz de rastreabilidade. |

**Requisitos externos e organizacionais**

| ID | Requisito |
|---|---|
| RNF-22 | Ético — Relatos, fórum, mentoria e interações devem respeitar privacidade e convivência entre participantes, sob as regras de moderação de RN-12 e RN-18; verificar pela existência de decisão registrada antes de cada publicação. |
| RNF-23 | Regulatório — Exigências institucionais ou regulatórias aplicáveis à mobilidade acadêmica devem ser levantadas com os responsáveis antes da implementação; atualmente A definir. |
| RNF-21 | Legislativo — O tratamento de dados pessoais deve observar a Lei Geral de Proteção de Dados Pessoais (LGPD), conforme aplicabilidade ao sistema e à sua operação; verificar pelas restrições de acesso de RN-13, RN-15 e RN-16 e pelos requisitos de privacidade da seção 1.5. |
| RNF-26 | Ambientais — O ambiente real de hospedagem e implantação não foi definido nesta etapa acadêmica. Enquanto não houver definição, as metas numéricas de RNF-01, RNF-02 e RNF-06 permanecem em aberto. |
| RNF-25 | Operacionais — Perfis e permissões devem estar definidos antes da implementação de operações administrativas; verificar pela correspondência entre os perfis de RN-13 e as funções de CDU-14 e CDU-15. |
| RNF-24 | Desenvolvimento — Os artefatos de requisitos devem manter versionamento e rastreabilidade no repositório do projeto; verificar pelo histórico de versões de cada artefato e pelas matrizes de `docs/12-revisao-consistencia.md`. |

A especificação completa dos 29 requisitos não funcionais, com critério de verificação de cada um, está em `docs/05-requisitos-nao-funcionais.md`.

### 3.6 Outros requisitos

#### 3.6.1 Regras de negócio aplicáveis

| RN | Regra | Requisitos | Casos de uso |
|---|---|---|---|
| RN-01 | Oportunidade possui dados essenciais | RF-09 | CDU-01, CDU-05 |
| RN-02 | Critérios pertencem à oportunidade | RF-04 | CDU-02 |
| RN-03 | Requisitos variam conforme edital | RF-03, RF-04, RF-09 | CDU-01, CDU-02 |
| RN-04 | Autoavaliação não substitui análise | RF-04 | CDU-02 |
| RN-05 | Candidatura referencia oportunidade publicada | RF-06 | CDU-03 |
| RN-06 | Candidato recebe indicação de documentos | RF-03, RF-07 | CDU-03, CDU-04 |
| RN-07 | Candidatura mantém histórico | RF-08, RF-12 | CDU-04, CDU-07 |
| RN-08 | Gestão de oportunidade é restrita | RF-09 | CDU-05, CDU-06 |
| RN-09 | Candidatura respeita prazo | RF-06 | CDU-03 |
| RN-10 | Atualização de status identifica responsável | RF-12 | CDU-07 |
| RN-11 | Indicação não garante admissão externa | RF-08 | CDU-07 |
| RN-12 | Conteúdo colaborativo respeita moderação | RF-14, RF-17 | CDU-11, CDU-12, CDU-18 |
| RN-13 | Usuário acessa funções autorizadas | RF-19 | CDU-05, CDU-14, CDU-15 |
| RN-14 | Alteração administrativa exige autorização | RF-09, RF-10, RF-19 | CDU-05, CDU-06, CDU-14 |
| RN-15 | Documentos têm acesso restrito | RF-07 | CDU-04, CDU-07, CDU-16 |
| RN-16 | Relatórios preservam privacidade | RF-18 | CDU-09 |
| RN-17 | Notificação decorre de evento relevante | RF-13 | CDU-08 |
| RN-18 | Perfil autorizado responde pela moderação | RF-14, RF-24 | CDU-11, CDU-12, CDU-18 |
| RN-19 | Operação sobre dados pessoais exige identificação | RF-21 | CDU-15 |
| RN-20 | Registro de créditos não substitui análise acadêmica | RF-23 | CDU-17 |

---

#### 3.6.2 Requisitos de base de dados

Os dados persistidos abrangem oportunidades, convênios e bolsas, candidaturas e seu histórico de situações, documentos do portfólio, registros de aproveitamento de créditos, conteúdo colaborativo e suas decisões de moderação, usuários e perfis. Documentos ficam em armazenamento de arquivos separado do banco, conforme `uml/componentes.svg`. Retenção e descarte seguem RNF-10 e RNF-11, com prazos a definir.

---

## Apêndice A — Matriz de rastreabilidade

| RF | Prioridade | NEC | CDU | US |
|---|---|---|---|---|
| RF-01 | Essencial | NEC-01 | CDU-01 | US-01 |
| RF-02 | Essencial | NEC-01 | CDU-01 | US-02 |
| RF-03 | Essencial | NEC-01 | CDU-01 | US-03 |
| RF-04 | Importante | NEC-02 | CDU-02 | US-04 |
| RF-05 | Importante | NEC-06 | CDU-10 | US-05 |
| RF-06 | Essencial | NEC-03 | CDU-03 | US-06 |
| RF-07 | Essencial | NEC-03, NEC-04 | CDU-04 | US-07 |
| RF-08 | Essencial | NEC-04 | CDU-04 | US-07 |
| RF-09 | Essencial | NEC-05 | CDU-05 | US-08 |
| RF-10 | Importante | NEC-05 | CDU-06 | US-09 |
| RF-11 | Essencial | NEC-05 | CDU-07 | US-10 |
| RF-12 | Essencial | NEC-04, NEC-05 | CDU-07 | US-10 |
| RF-13 | Importante | NEC-04 | CDU-08 | US-11 |
| RF-14 | Desejável | NEC-07 | CDU-11 | US-13 |
| RF-15 | Desejável | NEC-07 | CDU-11 | US-14 |
| RF-16 | Desejável | NEC-07 | CDU-12 | US-15 |
| RF-17 | Desejável | NEC-07 | CDU-12 | US-16 |
| RF-18 | Importante | NEC-08 | CDU-09 | US-12 |
| RF-19 | Essencial | NEC-05 | CDU-14 | US-18 |
| RF-20 | Importante | NEC-07 | CDU-13 | US-17 |
| RF-21 | Essencial | NEC-09 | CDU-15 | US-19 |
| RF-22 | Importante | NEC-03 | CDU-16 | US-20 |
| RF-23 | Importante | NEC-07 | CDU-17 | US-21 |
| RF-24 | Importante | NEC-09 | CDU-18 | US-22 |

## Apêndice B — Verificação de consistência

A consistência entre esta especificação e os diagramas UML foi verificada por onze regras objetivas, sem inconsistências remanescentes. O resultado, as matrizes completas e o registro das inconsistências corrigidas estão em [`12-revisao-consistencia.md`](12-revisao-consistencia.md).

## Apêndice C — Limitações desta especificação

- Nenhum requisito foi validado com stakeholders institucionais. Não foram realizadas entrevistas, conforme orientação para a etapa.
- Itens marcados como "A definir" dependem de decisões de etapas seguintes e estão identificados como tal, em vez de receberem valores arbitrados.
- Os fluxos descritos nos casos de uso são propostas de modelagem, não declaração de processo institucional existente.
