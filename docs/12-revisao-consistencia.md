# Revisão de Consistência — Alinhamento entre UML e Requisitos

**Projeto:** ConectaGlobal — Sistema de Gestão de Oportunidades Internacionais  
**Disciplina:** Requisitos e Modelagem de Sistemas — Unifor 2026.2 — Grupo 3  
**Entregável:** P2, item 2 — Revisão de consistência (alinhamento entre UML e requisitos)

## Histórico de versões

| Data | Versão | Descrição | Autor |
|---|---|---|---|
| 30/11/2026 | 1.0 | Verificação de consistência entre requisitos, casos de uso, regras de negócio, backlog e diagramas UML. | Equipe do projeto |

---

## 1. Objetivo e método

Verificar se os artefatos do projeto descrevem o mesmo sistema, sem elemento órfão nem contradição entre eles. A verificação percorre a cadeia de rastreabilidade nos dois sentidos:

```
NEC  →  F  →  RF  →  CDU  →  diagrama UML
               ↘ RN        ↘ US
```

Foram aplicadas treze regras. Cada uma é uma pergunta objetiva cuja resposta pode ser conferida nos arquivos do repositório. A verificação é executada sobre os próprios arquivos, não sobre uma leitura manual.

**Escopo verificado:** 24 requisitos funcionais, 18 casos de uso, 20 regras de negócio, 22 histórias de backlog, 9 necessidades e 19 funcionalidades do catálogo, contra os diagramas de casos de uso, componentes e implantação.

## 2. Resultado das verificações

| # | Regra verificada | Resultado | Ocorrências |
|---|---|---|---|
| V-01 | Todo requisito funcional tem ao menos um caso de uso que o realiza | ✅ Conforme | — |
| V-02 | Todo requisito funcional deriva de uma necessidade identificada | ✅ Conforme | — |
| V-03 | Todo caso de uso referencia ao menos um requisito funcional | ✅ Conforme | — |
| V-04 | Todo caso de uso especificado aparece no diagrama de casos de uso | ✅ Conforme | — |
| V-05 | Todo caso de uso do diagrama possui especificação escrita | ✅ Conforme | — |
| V-06 | Todo requisito funcional é coberto por alguma história do backlog | ✅ Conforme | — |
| V-07 | Toda história do backlog referencia um requisito funcional | ✅ Conforme | — |
| V-08 | Toda regra de negócio está vinculada a requisito funcional | ✅ Conforme | — |
| V-09 | Toda funcionalidade do catálogo da Visão aponta para um caso de uso | ✅ Conforme | — |

Quatro verificações adicionais, sobre reciprocidade e coerência interna:

| # | Regra verificada | Resultado |
|---|---|---|
| V-10 | A referência RF→CDU é recíproca: o caso de uso citado pelo requisito também cita o requisito | ✅ Conforme |
| V-11 | A prioridade do backlog corresponde à prioridade do requisito funcional | ✅ Conforme |
| V-12 | Toda regra citada por um caso de uso também relaciona esse caso de uso | ✅ Conforme |
| V-13 | Todo caso de uso citado por uma regra também relaciona essa regra | ✅ Conforme |

**Casos de uso sem regra de negócio associada:** CDU-10, CDU-13. São casos de consulta a conteúdo informativo, sem condição de negócio que os restrinja além dos requisitos não funcionais de acesso e disponibilidade. A ausência é deliberada, não omissão.

**Regras de negócio sem caso de uso associado:** nenhuma.

**Atores:** os sete atores do diagrama de casos de uso (AT-01, AT-02, AT-03, AT-04, AT-05, AT-06, AT-07) são exatamente os sete atores referenciados nas especificações. Nenhum ator sobra no diagrama nem falta nele.

> **Conclusão:** as treze verificações não encontraram inconsistências. Cada requisito funcional é realizado por um caso de uso, está representado no diagrama e tem história correspondente no backlog; cada elemento do diagrama tem especificação escrita.

## 3. Matriz de rastreabilidade — requisito funcional × caso de uso × backlog

| RF | Descrição resumida | Prioridade | NEC | CDU | US |
|---|---|---|---|---|---|
| RF-01 | O sistema deve permitir ao estudante consultar oportunidades internacion… | Essencial | NEC-01 | CDU-01 | US-01 |
| RF-02 | O sistema deve permitir filtrar oportunidades por país, área, duração, m… | Essencial | NEC-01 | CDU-01 | US-02 |
| RF-03 | O sistema deve apresentar detalhes da oportunidade, incluindo requisitos… | Essencial | NEC-01 | CDU-01 | US-03 |
| RF-04 | O sistema deve permitir ao estudante realizar autoavaliação inicial de e… | Importante | NEC-02 | CDU-02 | US-04 |
| RF-05 | O sistema deve disponibilizar recursos de preparação sobre idiomas, cult… | Importante | NEC-06 | CDU-10 | US-05 |
| RF-06 | O sistema deve permitir ao estudante registrar manifestação de interesse… | Essencial | NEC-03 | CDU-03 | US-06 |
| RF-07 | O sistema deve permitir ao estudante organizar e consultar documentos e … | Essencial | NEC-03, NEC-04 | CDU-04 | US-07 |
| RF-08 | O sistema deve apresentar ao estudante o status e o histórico de sua can… | Essencial | NEC-04 | CDU-04 | US-07 |
| RF-09 | O sistema deve permitir à equipe do NEI cadastrar, editar, publicar, sus… | Essencial | NEC-05 | CDU-05 | US-08 |
| RF-10 | O sistema deve permitir à equipe do NEI cadastrar e manter instituições … | Importante | NEC-05 | CDU-06 | US-09 |
| RF-11 | O sistema deve permitir à equipe do NEI consultar candidaturas recebidas. | Essencial | NEC-05 | CDU-07 | US-10 |
| RF-12 | O sistema deve permitir à equipe do NEI registrar observações e atualiza… | Essencial | NEC-04, NEC-05 | CDU-07 | US-10 |
| RF-13 | O sistema deve emitir notificações sobre prazos, pendências e mudanças d… | Importante | NEC-04 | CDU-08 | US-11 |
| RF-14 | O sistema deve permitir o registro e a consulta de relatos de experiênci… | Desejável | NEC-07 | CDU-11 | US-13 |
| RF-15 | O sistema deve permitir a participação em atividades de mentoria entre e… | Desejável | NEC-07 | CDU-11 | US-14 |
| RF-16 | O sistema deve disponibilizar espaço Tandem para troca de idiomas entre … | Desejável | NEC-07 | CDU-12 | US-15 |
| RF-17 | O sistema deve permitir divulgar e consultar eventos, workshops, palestr… | Desejável | NEC-07 | CDU-12 | US-16 |
| RF-18 | O sistema deve gerar relatórios gerenciais sobre candidaturas, perfis de… | Importante | NEC-08 | CDU-09 | US-12 |
| RF-19 | O sistema deve permitir ao administrador gerenciar usuários, perfis e pe… | Essencial | NEC-05 | CDU-14 | US-18 |
| RF-20 | O sistema deve permitir ao estudante estrangeiro recebido consultar info… | Importante | NEC-07 | CDU-13 | US-17 |
| RF-21 | O sistema deve permitir que o usuário acesse o sistema de forma identifi… | Essencial | NEC-09 | CDU-15 | US-19 |
| RF-22 | O sistema deve permitir ao estudante manter um portfólio digital com dad… | Importante | NEC-03 | CDU-16 | US-20 |
| RF-23 | O sistema deve permitir o registro e a consulta de informações relaciona… | Importante | NEC-07 | CDU-17 | US-21 |
| RF-24 | O sistema deve permitir a um perfil autorizado analisar, aprovar, recusa… | Importante | NEC-09 | CDU-18 | US-22 |

## 4. Matriz de rastreabilidade — caso de uso × requisitos, regras e atores

| CDU | Nome | RF | RN | Atores |
|---|---|---|---|---|
| CDU-01 | Consultar Oportunidades Internacionais | RF-01, RF-02, RF-03 | RN-01, RN-03 | AT-01 |
| CDU-02 | Verificar Elegibilidade Inicial | RF-04 | RN-02, RN-03, RN-04 | AT-01 |
| CDU-03 | Registrar Candidatura | RF-06 | RN-05, RN-06, RN-09 | AT-01 |
| CDU-04 | Acompanhar Candidatura | RF-07, RF-08 | RN-06, RN-07, RN-15 | AT-01 |
| CDU-05 | Gerenciar Oportunidades | RF-09 | RN-01, RN-08, RN-13, RN-14 | AT-02 |
| CDU-06 | Gerenciar Convênios e Bolsas | RF-10 | RN-08, RN-14 | AT-02 |
| CDU-07 | Analisar Candidaturas | RF-11, RF-12 | RN-07, RN-10, RN-11, RN-15 | AT-02, AT-03 |
| CDU-08 | Gerenciar Notificações | RF-13 | RN-17 | AT-01, AT-02 |
| CDU-09 | Consultar Relatórios Gerenciais | RF-18 | RN-16 | AT-02 |
| CDU-10 | Consultar Recursos de Preparação | RF-05 | — | AT-01 |
| CDU-11 | Compartilhar Relatos e Participar de Mentoria | RF-14, RF-15 | RN-12, RN-18 | AT-01, AT-06 |
| CDU-12 | Participar de Atividades Colaborativas | RF-16, RF-17 | RN-12, RN-18 | AT-01, AT-04, AT-05, AT-06 |
| CDU-13 | Consultar Recursos de Integração | RF-20 | — | AT-05 |
| CDU-14 | Gerenciar Usuários e Permissões | RF-19 | RN-13, RN-14 | AT-07 |
| CDU-15 | Acessar o Sistema | RF-21 | RN-13, RN-19 | AT-01, AT-02, AT-03, AT-04, AT-05, AT-06, AT-07 |
| CDU-16 | Manter Portfólio Digital | RF-22 | RN-15 | AT-01 |
| CDU-17 | Registrar Aproveitamento de Créditos | RF-23 | RN-20 | AT-01, AT-02, AT-03 |
| CDU-18 | Moderar Conteúdo Colaborativo | RF-24 | RN-12, RN-18 | AT-01, AT-02, AT-05, AT-06 |

## 5. Matriz de rastreabilidade — regra de negócio × requisito × caso de uso

| RN | Regra | RF | CDU |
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

## 6. Alinhamento dos diagramas com a especificação

### 6.1 Diagrama de casos de uso

Os identificadores do diagrama (`uml/casos-de-uso.svg`) são os mesmos das especificações: **CDU-01 a CDU-18**, sem renumeração. Os agrupamentos visuais correspondem aos módulos de `docs/casos-de-uso/`, com uma diferença declarada: o diagrama reúne M03 e M04 em uma faixa única ("Pós-intercâmbio e Colaboração") por legibilidade. As relações `«extend»` desenhadas correspondem aos pontos de extensão declarados na seção 11 das respectivas especificações.

### 6.2 Diagrama de componentes

Cada componente corresponde a um conjunto de requisitos funcionais, e cada dependência desenhada corresponde a uma dependência declarada em caso de uso ou regra de negócio:

| Componente | Requisitos atendidos |
|---|---|
| Autenticação e Autorização | RF-21 |
| Serviço de Oportunidades | RF-01, RF-02, RF-03, RF-09 |
| Serviço de Convênios e Bolsas | RF-10 |
| Serviço de Elegibilidade | RF-04 |
| Serviço de Candidaturas | RF-06, RF-07, RF-08, RF-11, RF-12 |
| Portfólio e Gestão de Documentos | RF-07, RF-22 |
| Aproveitamento de Créditos | RF-23 |
| Serviço de Notificações | RF-13 |
| Relatórios Gerenciais | RF-18 |
| Preparação e Conteúdos | RF-05 |
| Colaborativo e Pós-intercâmbio | RF-14, RF-15, RF-16, RF-17, RF-20 |
| Moderação de Conteúdo | RF-24 |

A dependência Moderação → Colaborativo existe porque RN-12 e RN-18 condicionam a publicação do conteúdo de CDU-11 e CDU-12 à decisão registrada em CDU-18.

### 6.3 Diagrama de implantação

A topologia não declara integração com sistema institucional, SSO ou plataforma de terceiros, em coerência com RNF-18 e com a questão aberta PQ-05. O armazenamento de arquivos separado do banco corresponde a RF-07 e RF-22. As notas do diagrama repetem as restrições registradas em RNF-01, RNF-02, RNF-06, RNF-08, RNF-26 e RNF-27.

### 6.4 Diagramas de atividades

| Fluxo | Casos de uso percorridos | Regra que o fluxo respeita |
|---|---|---|
| Candidatura do estudante | CDU-15, CDU-01, CDU-02, CDU-16, CDU-03 | RN-04: a autoavaliação é indicativa e não impede a candidatura; RN-09: prazo |
| Gestão pelo NEI | CDU-15, CDU-05, CDU-07, CDU-08 | RN-07 e RN-10: responsável e data/hora; RN-11: limite da aprovação interna |
| Pós-intercâmbio e moderação | CDU-11, CDU-12, CDU-13, CDU-17, CDU-18 | RN-12 e RN-18: publicação condicionada à decisão de moderação |

## 7. Inconsistências corrigidas até esta versão

A verificação não encontra inconsistências na versão atual porque as que existiam foram corrigidas. Ficam registradas para rastreabilidade do processo:

| Inconsistência | Onde estava | Correção |
|---|---|---|
| Identificadores do diagrama de casos de uso (UC01–UC14) não correspondiam aos das especificações, e estavam em ordem diferente | `uml/diagramas.puml` | Diagrama reescrito com os identificadores CDU-01 a CDU-18 |
| RN-12 exigia moderação de conteúdo sem requisito funcional, ator ou caso de uso que a executasse | `docs/06` | Criados RF-24, RN-18 e CDU-18, com ator responsável |
| Portfólio digital e aproveitamento de créditos constavam do escopo da Visão sem requisito correspondente | `docs/01` seção 6.1 | Criados RF-22, RF-23, CDU-16, CDU-17 e as funcionalidades F-16 e F-18 |
| Não havia requisito de acesso identificado, embora diversos requisitos dependessem de perfil | `docs/04` | Criados RF-21, RN-19 e CDU-15 |
| Prioridades do backlog divergiam das prioridades dos requisitos em seis histórias | `docs/07` | Prioridades corrigidas e incluída tabela de equivalência entre as escalas |
| Fluxo de atividade do estudante encerrava o processo quando a autoavaliação indicava inelegibilidade, contrariando RN-04 | `uml/atividade-estudante.svg` | Fluxo refeito: a decisão de candidatar-se é do estudante |
| Fluxo de pós-intercâmbio publicava relato sem passar por moderação, contrariando RN-12 | `uml/atividade-pos-intercambio.svg` | Fluxo refeito com a etapa de moderação |
| Requisito de internacionalização da interface havia sido perdido na reorganização dos documentos | `docs/05` | Recuperado como RNF-28 e RNF-29 |
| Dezessete regras de negócio eram citadas por casos de uso sem referenciá-los de volta, e seis não apontavam nenhum caso de uso | `docs/06` | Campo "Relacionados" completado em 12 regras, tornando a referência recíproca nos dois sentidos |
| CDU-07 não citava RN-11, embora registre a aprovação interna que essa regra delimita | `docs/casos-de-uso/M02/` | Observações atualizadas, explicitando que a aprovação interna não representa aceitação pela instituição de destino |
| CDU-11 e CDU-12 publicavam conteúdo colaborativo sem citar RN-18, embora CDU-18 declare condicionar a publicação de ambos | `docs/casos-de-uso/M03/` e `M04/` | Observações atualizadas com RN-12 e RN-18 |

## 8. Limitações desta revisão

- A verificação cobre consistência **interna** entre os artefatos. Não constitui validação com stakeholders: nenhuma entrevista ou homologação institucional foi realizada.
- Itens marcados como "A definir" nos requisitos não funcionais permanecem abertos e não são tratados como inconsistência, e sim como pendência registrada.
- As questões e pendências PQ-01 a PQ-09, registradas na seção 9 da Visão da Demanda, seguem abertas e são a entrada da próxima etapa.

## 9. Documentos verificados

`docs/01-visao-da-demanda.md` · `docs/02-partes-interessadas-e-atores.md` · `docs/03-analise-documental-e-elicitacao.md` · `docs/04-requisitos-funcionais.md` · `docs/05-requisitos-nao-funcionais.md` · `docs/06-regras-de-negocio.md` · `docs/07-backlog.md` · `docs/08-casos-de-uso.md` · `docs/casos-de-uso/` (18 especificações) · `uml/casos-de-uso.svg` · `uml/componentes.svg` · `uml/implantacao.svg` · `uml/atividade-*.svg`
