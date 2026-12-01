# Especificação de Requisitos Funcionais

## Caso de Uso (CDU) — ConectaGlobal

**CDU-13 — Consultar Recursos de Integração** · Módulo: M04 — Módulo Colaborativo

## Histórico de Versões

| Data | Versão | Descrição | Autor |
| --- | --- | --- | --- |
| 26/11/2026 | 1.0 | Especificação do caso de uso CDU-13 conforme template LAPIS de 16 seções. | Equipe do projeto |

---

### 1. Nome do Caso de Uso
Consultar Recursos de Integração.

### 2. Objetivo
Permitir que o estudante estrangeiro recebido consulte orientações e atividades de integração.

### 3. Tipo
Concreto.

### 4. Atores
- **Primário:** AT-05 — Estudante estrangeiro recebido.
- **Secundário:** Não se aplica.

### 5. Precondições
Existem informações de integração disponíveis.

### 6. Fluxo Principal
- **P1.** O estudante estrangeiro acessa a área de integração.
- **P2.** O sistema apresenta orientações e atividades disponíveis.
- **P3.** O estudante seleciona um conteúdo.
- **P4.** O sistema apresenta as informações correspondentes.

### 7. Fluxos Alternativos
- **A1. Sem conteúdo disponível**
  - A1.1. O sistema informa que não há conteúdo publicado no momento.

### 8. Fluxos de Exceção
- **E1. Falha ao carregar conteúdo**
  - E1.1. O sistema informa a indisponibilidade temporária.

### 9. Pós-condições
Informações de integração consultadas.

### 10. Requisitos Não Funcionais
RNF-03, RNF-12, RNF-13, RNF-15.

### 11. Ponto de Extensão
Não se aplica.

### 12. Frequência de Utilização
Média, especialmente no período de chegada.

### 13. Interface Visual
A definir na etapa de protótipo.

### 14. Observações
Relaciona RF-20.

### 15. Referências
NEC-07; F-14; EV-06.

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
- [ ] Regras de negócio referenciadas nas observações.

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

- [ ] Conteúdos e responsáveis definidos.
