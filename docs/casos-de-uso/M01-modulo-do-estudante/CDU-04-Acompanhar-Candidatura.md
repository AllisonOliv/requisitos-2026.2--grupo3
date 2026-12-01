# Especificação de Requisitos Funcionais

## Caso de Uso (CDU) — ConectaGlobal

**CDU-04 — Acompanhar Candidatura** · Módulo: M01 — Módulo do Estudante

## Histórico de Versões

| Data | Versão | Descrição | Autor |
| --- | --- | --- | --- |
| 26/11/2026 | 1.0 | Especificação do caso de uso CDU-04 conforme template LAPIS de 16 seções. | Equipe do projeto |

---

### 1. Nome do Caso de Uso
Acompanhar Candidatura.

### 2. Objetivo
Permitir que o estudante consulte situação, histórico e pendências de suas candidaturas.

### 3. Tipo
Concreto.

### 4. Atores
- **Primário:** AT-01 — Estudante.
- **Secundário:** Não se aplica.

### 5. Precondições
O estudante possui candidatura registrada.

### 6. Fluxo Principal
- **P1.** O estudante acessa a área de suas candidaturas.
- **P2.** O sistema apresenta as candidaturas vinculadas ao estudante.
- **P3.** O estudante seleciona uma candidatura.
- **P4.** O sistema apresenta situação atual, histórico, prazos e pendências disponíveis.
- **P5.** O estudante consulta os documentos e orientações associados.

### 7. Fluxos Alternativos
- **A1. Não há candidaturas registradas**
  - A1.1. O sistema informa que não existem candidaturas vinculadas ao estudante.

### 8. Fluxos de Exceção
- **E1. Candidatura não localizada**
  - E1.1. O sistema informa que o registro não está disponível e permite retornar à listagem.

### 9. Pós-condições
As informações autorizadas da candidatura são exibidas.

### 10. Requisitos Não Funcionais
RNF-07, RNF-09, RNF-11, RNF-12.

### 11. Ponto de Extensão
Não se aplica.

### 12. Frequência de Utilização
Alta durante o período de seleção.

### 13. Interface Visual
A definir na etapa de protótipo.

### 14. Observações
Relaciona RF-07, RF-08, RN-06, RN-07 e RN-15.

### 15. Referências
NEC-03, NEC-04; F-06.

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

- [ ] Estados oficiais da candidatura confirmados.
