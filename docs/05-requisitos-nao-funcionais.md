# Especificação de Requisitos Não Funcionais — ConectaGlobal

## Histórico de versões

| Data | Versão | Descrição | Autor |
|---|---|---|---|
| 26/11/2026 | 1.1 | Reorganização pelas categorias do template LAPIS; métricas não confirmadas marcadas como pendentes. | Equipe do projeto |
| 26/11/2026 | 1.2 | Recuperação do requisito de internacionalização (idioma da interface), que existia na versão anterior e não havia sido transposto, e inclusão do requisito de gestão de sessão associado a RF-21. | Equipe do projeto |
| 30/11/2026 | 1.3 | Alinhamento com o template LAPIS: subseções 2.1 a 2.3 e 3.1 a 3.3 criadas, internacionalização realocada para 1.6 e checklist reescrito nas subseções 4.1 a 4.4. | Equipe do projeto |

Os requisitos abaixo seguem a organização do template LAPIS. Quando não há meta técnica definida nos documentos-base, o critério permanece como **A definir na P2**, em vez de receber um número inventado.

## 1. Requisitos de Produto

### 1.1 Eficiência de desempenho

| ID | Categoria | Requisito e critério de verificação |
|---|---|---|
| RNF-01 | Comportamento temporal | Consultas de oportunidades e candidaturas devem apresentar retorno em tempo adequado ao uso. Limite numérico: A definir na P2 após definição do ambiente e carga esperada. |
| RNF-02 | Capacidade | A solução deve suportar o volume de usuários, oportunidades e candidaturas previsto para o escopo acadêmico. Limites: A definir. |

### 1.2 Flexibilidade (portabilidade)

| ID | Categoria | Requisito e critério de verificação |
|---|---|---|
| RNF-03 | Adaptabilidade | A interface deve se adaptar a navegadores modernos em desktop e dispositivos móveis; verificar por testes em larguras de tela distintas. |
| RNF-04 | Escalabilidade | A organização modular deve permitir evolução de módulos sem exigir reescrita integral da solução; verificar pela separação das responsabilidades. |

### 1.3 Confiabilidade

| ID | Categoria | Requisito e critério de verificação |
|---|---|---|
| RNF-05 | Integridade/recuperabilidade | Operações de cadastro e atualização devem preservar consistência dos registros; cenários de falha e recuperação serão especificados na P2. |
| RNF-06 | Disponibilidade | A disponibilidade esperada deverá ser definida conforme ambiente de implantação; meta percentual: A definir. |

### 1.4 Segurança

| ID | Categoria | Requisito e critério de verificação |
|---|---|---|
| RNF-07 | Confidencialidade | Dados de candidatura e documentos devem ser acessíveis apenas ao próprio candidato e a perfis autorizados; verificar por testes de autorização. |
| RNF-08 | Autenticidade | A solução deve identificar usuários antes de permitir operações restritas; método de autenticação: A definir. |
| RNF-27 | Gestão de sessão | A sessão do usuário autenticado deve ser encerrada por inatividade e no logout explícito, impedindo reuso do acesso; tempo de expiração: A definir na P2. Relacionado a RF-21. |
| RNF-09 | Auditabilidade | Alterações relevantes em oportunidades e status de candidaturas devem registrar usuário responsável, data/hora e operação; verificar histórico. |

### 1.5 Privacidade

| ID | Categoria | Requisito e critério de verificação |
|---|---|---|
| RNF-10 | Finalidade e necessidade | A solução deve solicitar e tratar apenas dados necessários às funcionalidades previstas; campos e finalidades devem ser documentados na SRS. |
| RNF-11 | Tratamento | O acesso, armazenamento, retenção e eventual compartilhamento de dados pessoais devem observar a LGPD e política a definir; verificar matriz de dados e permissões. |

### 1.6 Capacidade de interação (UX, usabilidade e acessibilidade)

| ID | Categoria | Requisito e critério de verificação |
|---|---|---|
| RNF-12 | Facilidade de aprendizado | A interface deve apresentar rótulos claros e navegação consistente; verificar por roteiro de teste com usuários. |
| RNF-13 | Inclusividade | A interface deve considerar WCAG 2.2 nível AA como referência de acessibilidade; verificar contraste, navegação por teclado, textos alternativos e estrutura semântica. |
| RNF-14 | Operabilidade | As funções principais devem estar organizadas por perfil e módulo, com mensagens claras de sucesso, erro e pendência; verificar nos fluxos do protótipo. |
| RNF-15 | Responsividade | As telas devem manter legibilidade e operação em desktop e dispositivos móveis; verificar em resoluções representativas. |
| RNF-28 | Internacionalização | A interface e os conteúdos informativos devem ser preparados para disponibilização em mais de um idioma, no mínimo português e inglês, sem exigir reescrita das telas; verificar pela externalização dos rótulos e pela existência de um mecanismo de seleção de idioma. |
| RNF-29 | Localização de dados | Datas, prazos e valores monetários devem ser apresentados em formato compatível com o idioma selecionado; verificar nas telas de oportunidades e candidaturas. |

> AT-05 (estudante estrangeiro recebido) é ator da solução e CDU-13 destina-se a estudantes recebidos. Uma interface exclusivamente em português tornaria esse caso de uso inoperante, o que torna a internacionalização parte da capacidade de interação da solução.

### 1.7 Manutenibilidade

| ID | Categoria | Requisito e critério de verificação |
|---|---|---|
| RNF-16 | Modularidade | A solução deve separar responsabilidades de oportunidades, candidaturas, gestão, conteúdos e colaboração; verificar arquitetura lógica. |
| RNF-17 | Testabilidade | Requisitos funcionais devem possuir critérios de aceitação e cenários de teste rastreáveis; verificar matriz de rastreabilidade. |

### 1.8 Compatibilidade

| ID | Categoria | Requisito e critério de verificação |
|---|---|---|
| RNF-18 | Interoperabilidade | Nenhuma integração externa está confirmada nesta versão. Qualquer integração futura deverá definir autorização, contrato, dados e tratamento de falhas antes de ser especificada. |

### 1.9 Segurança operacional

Não se aplica ao escopo acadêmico atual: o sistema não controla equipamentos físicos nem processos operacionais de risco. Reavaliar se o escopo mudar.

### 1.10 Adequação funcional

| ID | Categoria | Requisito e critério de verificação |
|---|---|---|
| RNF-19 | Completude funcional | As funções implementadas deverão corresponder aos requisitos aprovados e aos casos de uso relacionados; verificar matriz de rastreabilidade. |
| RNF-20 | Corretude funcional | Resultados de filtros, validações e atualizações devem corresponder aos dados e regras cadastrados; verificar por testes funcionais. |

## 2. Requisitos Externos

Derivados de fatores externos à solução e ao seu processo de desenvolvimento.

### 2.1. Ético

| ID | Categoria | Requisito e critério de verificação |
|---|---|---|
| RNF-22 | Ético | Relatos, fórum, mentoria e interações devem respeitar privacidade e convivência entre participantes, sob as regras de moderação de RN-12 e RN-18; verificar pela existência de decisão registrada antes de cada publicação. |

### 2.2. Regulatório

| ID | Categoria | Requisito e critério de verificação |
|---|---|---|
| RNF-23 | Regulatório | Exigências institucionais ou regulatórias aplicáveis à mobilidade acadêmica devem ser levantadas com os responsáveis antes da implementação; atualmente A definir. |

### 2.3. Legislativo

| ID | Categoria | Requisito e critério de verificação |
|---|---|---|
| RNF-21 | Legislativo | O tratamento de dados pessoais deve observar a Lei Geral de Proteção de Dados Pessoais (LGPD), conforme aplicabilidade ao sistema e à sua operação; verificar pelas restrições de acesso de RN-13, RN-15 e RN-16 e pelos requisitos de privacidade da seção 1.5. |


## 3. Requisitos Organizacionais

Derivados de políticas e procedimentos do cliente e do fornecedor.

### 3.1. Ambientais

| ID | Categoria | Requisito e critério de verificação |
|---|---|---|
| RNF-26 | Ambientais | O ambiente real de hospedagem e implantação não foi definido nesta etapa acadêmica. Enquanto não houver definição, as metas numéricas de RNF-01, RNF-02 e RNF-06 permanecem em aberto. |

### 3.2. Operacionais

| ID | Categoria | Requisito e critério de verificação |
|---|---|---|
| RNF-25 | Operacionais | Perfis e permissões devem estar definidos antes da implementação de operações administrativas; verificar pela correspondência entre os perfis de RN-13 e as funções de CDU-14 e CDU-15. |

### 3.3. Desenvolvimento

| ID | Categoria | Requisito e critério de verificação |
|---|---|---|
| RNF-24 | Desenvolvimento | Os artefatos de requisitos devem manter versionamento e rastreabilidade no repositório do projeto; verificar pelo histórico de versões de cada artefato e pelas matrizes de `docs/12-revisao-consistencia.md`. |


## 4. Checklist de Validação do Artefato (RNF)

### 4.1. Estrutura e escopo

- [x] O documento possui histórico de versões preenchido.
- [x] O escopo da solução está claro no documento.
- [x] Há requisitos registrados nas seções aplicáveis (produto, externos e organizacionais).
- [x] Requisitos ainda sem definição estão explicitamente marcados como "A definir", em vez de arbitrados.

### 4.2. Qualidade dos requisitos

- [x] Cada requisito está escrito de forma objetiva e acompanhado de critério de verificação.
- [ ] Cada requisito possui critério mensurável — pendente em RNF-01, RNF-02 e RNF-06, que dependem da definição do ambiente (RNF-26).
- [x] Termos sem métrica confirmada estão marcados como "A definir", em vez de descritos como "rápido" ou "seguro".
- [x] Requisitos duplicados ou conflitantes foram eliminados.

### 4.3. Conformidade e rastreabilidade

- [x] Requisitos regulatórios e legais relevantes foram registrados (RNF-21, RNF-23).
- [x] Requisitos de privacidade e segurança foram contemplados (seções 1.4 e 1.5).
- [x] Os requisitos estão alinhados com a visão da demanda, o glossário e os casos de uso.
- [x] Existe rastreabilidade dos requisitos para fontes de negócio, norma ou decisão técnica.

### 4.4. Prontidão para uso

- [ ] Os requisitos podem ser usados como base para implementação e testes — depende das metas numéricas em aberto.
- [x] Há insumos suficientes para criar critérios de aceitação dos requisitos já mensuráveis.
- [x] O documento foi revisado por pares da equipe.
- [ ] A versão está pronta para aprovação institucional — depende de validação com os responsáveis.

### 4.5. Pendências registradas

- [ ] Metas numéricas de desempenho e disponibilidade definidas.
- [ ] Política institucional de retenção e tratamento de dados confirmada.
- [ ] Ambiente real de implantação definido.
- [ ] Idiomas obrigatórios da interface confirmados com os responsáveis (PQ-08).
- [ ] Revisão e validação pelas partes interessadas realizada.
