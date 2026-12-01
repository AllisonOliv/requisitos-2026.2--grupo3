# Especificação de Requisitos Funcionais

## Caso de Uso (CDU) — ConectaGlobal

**CDU-12 — Participar de Atividades Colaborativas** · Módulo: M04 — Módulo Colaborativo

## Histórico de Versões

| Data | Versão | Descrição | Autor |
| --- | --- | --- | --- |
| 26/11/2026 | 1.0 | Especificação do caso de uso CDU-12 conforme template LAPIS de 16 seções. | Equipe do projeto |
| 30/11/2026 | 1.1 | Inclusão de RN-12 e RN-18 nas observações: publicações em fórum e espaços colaborativos passam por moderação. | Equipe do projeto |

---

### 1. Nome do Caso de Uso
Participar de Atividades Colaborativas.

### 2. Objetivo
Permitir que participantes consultem e participem de atividades Tandem, eventos e fórum.

### 3. Tipo
Concreto.

### 4. Atores
- **Primário:** AT-01 — Estudante.
- **Secundários:** AT-04 — Professor; AT-05 — Estudante estrangeiro recebido; AT-06 — Ex-intercambista, conforme atividade.

### 5. Precondições
A atividade ou espaço colaborativo está disponível.

### 6. Fluxo Principal
- **P1.** O participante acessa a área colaborativa.
- **P2.** O sistema apresenta as opções de Tandem, eventos e fórum.
- **P3.** O participante seleciona uma opção.
- **P4.** O sistema apresenta os conteúdos ou atividades disponíveis.
- **P5.** O participante seleciona a atividade ou tópico.
- **P6.** O sistema apresenta detalhes e permite participação conforme regras aplicáveis.

### 7. Fluxos Alternativos
- **A1. Consultar evento**
  - A1.1. O participante seleciona evento.
  - A1.2. O sistema apresenta data, descrição e informações disponíveis.
- **A2. Consultar tópico do fórum**
  - A2.1. O participante seleciona tópico.
  - A2.2. O sistema apresenta conteúdo e interações permitidas.

### 8. Fluxos de Exceção
- **E1. Conteúdo indisponível**
  - E1.1. O sistema informa que o conteúdo não está disponível.
- **E2. Interação não autorizada**
  - E2.1. O sistema bloqueia a ação e informa a restrição.

### 9. Pós-condições
Atividade ou conteúdo consultado; participação registrada quando aplicável.

### 10. Requisitos Não Funcionais
RNF-07, RNF-11, RNF-12, RNF-13.

### 11. Ponto de Extensão
Não se aplica.

### 12. Frequência de Utilização
Média, conforme calendário e participação.

### 13. Interface Visual
A definir na etapa de protótipo.

### 14. Observações
Relaciona RF-16 e RF-17; RN-12 e RN-18: publicações em fórum e nos espaços colaborativos ficam indisponíveis até haver decisão registrada de moderação (CDU-18). Os critérios de convivência permanecem a detalhar (PQ-07).

### 15. Referências
NEC-07; F-13; EV-06.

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

- [ ] Regras de participação e moderação definidas.
