# Especificação de Requisitos Funcionais

## Caso de Uso (CDU) — ConectaGlobal

**CDU-01 — Consultar Oportunidades Internacionais** · Módulo: M01 — Módulo do Estudante

## Histórico de Versões

| Data | Versão | Descrição | Autor |
| --- | --- | --- | --- |
| 26/11/2026 | 1.0 | Especificação do caso de uso CDU-01 conforme template LAPIS de 16 seções. | Equipe do projeto |

---

### 1. Nome do Caso de Uso
Consultar Oportunidades Internacionais.

### 2. Objetivo
Permitir que o estudante localize oportunidades internacionais e consulte suas informações.

### 3. Tipo
Concreto.

### 4. Atores
- **Primário:** AT-01 — Estudante.
- **Secundário:** Não se aplica.

### 5. Precondições
Existem oportunidades publicadas no sistema.

### 6. Fluxo Principal
- **P1.** O estudante acessa a área de oportunidades.
- **P2.** O sistema apresenta as oportunidades publicadas.
- **P3.** O estudante informa filtros ou seleciona uma oportunidade.
- **P4.** O sistema aplica os filtros, quando informados.
- **P5.** O sistema apresenta os resultados correspondentes.
- **P6.** O estudante seleciona uma oportunidade.
- **P7.** O sistema apresenta destino, modalidade, descrição, requisitos, prazo, benefícios e documentos cadastrados.

### 7. Fluxos Alternativos
- **A1. Nenhum filtro informado**
  - A1.1. O sistema mantém a listagem geral de oportunidades publicadas.
- **A2. Nenhum resultado encontrado**
  - A2.1. O sistema informa que não há oportunidades correspondentes aos filtros.

### 8. Fluxos de Exceção
- **E1. Falha ao carregar oportunidades**
  - E1.1. O sistema informa que não foi possível carregar os dados.
  - E1.2. O sistema permite tentar novamente.

### 9. Pós-condições
As informações da oportunidade são apresentadas ao estudante.

### 10. Requisitos Não Funcionais
RNF-01, RNF-03, RNF-12, RNF-13, RNF-15.

### 11. Ponto de Extensão
Não se aplica.

### 12. Frequência de Utilização
Alta — consulta de oportunidades é atividade central do módulo do estudante.

### 13. Interface Visual
A definir na etapa de wireframes/protótipo.

### 14. Observações
Relaciona RF-01, RF-02 e RF-03; RN-01 a RN-03.

### 15. Referências
NEC-01; F-01; F-02; AD-01; AD-02.

### 16. Checklist de Validação do Artefato (CDU)

#### 16.1 Estrutura mínima

- [x] Nome do caso de uso iniciado com verbo no infinitivo.
- [x] Objetivo claro, direto e com foco em um objetivo principal.
- [x] Tipo do caso de uso informado (concreto/abstrato).
- [x] Atores primário e secundários identificados corretamente.
- [x] Precondições registradas (ou seção marcada como "Não se aplica").
- [x] Fluxo principal completo e coerente com o objetivo.
- [x] Fluxos alternativos e de exceção definidos.
- [x] Pós-condições registradas.
- [x] Requisitos não funcionais específicos do CDU registrados.
- [x] Pontos de extensão identificados, quando existirem.
- [x] Frequência de utilização estimada.

#### 16.2 Qualidade da especificação

- [x] Passos escritos com linguagem simples e objetiva.
- [x] Ações descritas com verbos no presente do indicativo (3ª pessoa).
- [x] Alternância entre ação do ator e ação da solução está clara.
- [x] Termos sem definição confirmada estão marcados como "A definir", em vez de arbitrados.
- [x] Regras de negócio referenciadas nas observações.

#### 16.3 Consistência e rastreabilidade

- [ ] Pontos de entrada e saída dos fluxos alternativos estão explícitos.
- [x] Fluxos de exceção estão vinculados aos passos corretos da solução.
- [ ] Referências internas entre passos (retorna/segue para) estão corretas.
- [ ] Interface visual coerente com o fluxo descrito — telas em `prototipos/`, vínculo por tela a formalizar.
- [x] Referências para visão da demanda, glossário e RNF estão atualizadas.

#### 16.4 Revisão final

- [x] Não há contradições entre seções do artefato — verificado em `docs/12-revisao-consistencia.md`.
- [x] Links internos e externos foram validados.
- [x] Documento revisado por pares da equipe.
- [ ] Artefato pronto para uso em desenvolvimento e testes — depende das pendências listadas abaixo.

#### 16.5 Pendências registradas

- [ ] Mensagens e critérios de aceitação detalhados na SRS.
- [ ] Interface visual vinculada ao protótipo.
