# Especificação de Requisitos Funcionais

## Caso de Uso (CDU) — ConectaGlobal

**CDU-11 — Compartilhar Relatos e Participar de Mentoria** · Módulo: M03 — Módulo Pós-intercâmbio

## Histórico de Versões

| Data | Versão | Descrição | Autor |
| --- | --- | --- | --- |
| 26/11/2026 | 1.0 | Especificação do caso de uso CDU-11 conforme template LAPIS de 16 seções. | Equipe do projeto |
| 30/11/2026 | 1.1 | Inclusão de RN-18 nas observações: publicação condicionada a decisão registrada de moderação. | Equipe do projeto |

---

### 1. Nome do Caso de Uso
Compartilhar Relatos e Participar de Mentoria.

### 2. Objetivo
Permitir que ex-intercambistas compartilhem experiências e apoiem estudantes interessados em mobilidade.

### 3. Tipo
Concreto.

### 4. Atores
- **Primário:** AT-06 — Ex-intercambista.
- **Secundário:** AT-01 — Estudante.

### 5. Precondições
Usuário identificado e recurso disponível.

### 6. Fluxo Principal
- **P1.** O ex-intercambista acessa a área de experiências.
- **P2.** O sistema apresenta opções de relato e mentoria.
- **P3.** O ex-intercambista seleciona compartilhar relato.
- **P4.** O sistema apresenta o formulário.
- **P5.** O ex-intercambista preenche e envia o relato.
- **P6.** O sistema encaminha o conteúdo para moderação.
- **P7.** Após aprovação, o sistema disponibiliza o relato conforme permissões.

### 7. Fluxos Alternativos
- **A1. Consultar mentores**
  - A1.1. O estudante consulta perfis disponíveis.
  - A1.2. O sistema apresenta informações permitidas para contato/solicitação.

### 8. Fluxos de Exceção
- **E1. Conteúdo não aprovado**
  - E1.1. O sistema mantém o conteúdo indisponível ao público e registra a situação.

### 9. Pós-condições
Relato encaminhado à moderação ou disponibilizado após aprovação; solicitação de mentoria registrada conforme fluxo definido.

### 10. Requisitos Não Funcionais
RNF-07, RNF-11, RNF-12, RNF-13.

### 11. Ponto de Extensão
Não se aplica.

### 12. Frequência de Utilização
Baixa a média.

### 13. Interface Visual
A definir na etapa de protótipo.

### 14. Observações
Regras de moderação e privacidade precisam ser detalhadas. Relaciona RF-14 e RF-15, RN-12 e RN-18: o conteúdo submetido permanece indisponível até haver decisão registrada de moderação (CDU-18).

### 15. Referências
NEC-07; F-12; EV-05.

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

- [ ] Regras de moderação e mentoria definidas.
