# Especificação de Requisitos Funcionais

## Caso de Uso (CDU) — ConectaGlobal

**CDU-05 — Gerenciar Oportunidades** · Módulo: M02 — Módulo de Gestão (NEI)

## Histórico de Versões

| Data | Versão | Descrição | Autor |
| --- | --- | --- | --- |
| 26/11/2026 | 1.0 | Especificação do caso de uso CDU-05 conforme template LAPIS de 16 seções. | Equipe do projeto |

---

### 1. Nome do Caso de Uso
Gerenciar Oportunidades.

### 2. Objetivo
Permitir que a equipe do NEI mantenha oportunidades e editais cadastrados e publicados.

### 3. Tipo
Concreto.

### 4. Atores
- **Primário:** AT-02 — Equipe do NEI.
- **Secundário:** Não se aplica.

### 5. Precondições
O usuário está identificado e possui permissão de gestão.

### 6. Fluxo Principal
- **P1.** A equipe do NEI acessa a gestão de oportunidades.
- **P2.** O sistema apresenta os registros existentes.
- **P3.** O usuário seleciona cadastrar ou editar uma oportunidade.
- **P4.** O usuário informa descrição, destino, modalidade, requisitos, documentos e prazo.
- **P5.** O sistema valida os campos obrigatórios.
- **P6.** O usuário solicita publicação ou salva a alteração.
- **P7.** O sistema registra a operação e apresenta o resultado.

### 7. Fluxos Alternativos
- **A1. Suspender oportunidade**
  - A1.1. O usuário seleciona uma oportunidade publicada e solicita suspensão.
  - A1.2. O sistema atualiza a situação.
- **A2. Encerrar oportunidade**
  - A2.1. O usuário solicita encerramento.
  - A2.2. O sistema registra a situação de encerrada.

### 8. Fluxos de Exceção
- **E1. Dados inválidos**
  - E1.1. O sistema indica os campos que precisam de correção.
- **E2. Usuário sem permissão**
  - E2.1. O sistema bloqueia a operação e informa a restrição.

### 9. Pós-condições
A oportunidade é criada ou atualizada conforme a operação autorizada.

### 10. Requisitos Não Funcionais
RNF-07, RNF-09, RNF-10.

### 11. Ponto de Extensão
Não se aplica.

### 12. Frequência de Utilização
Média — conforme abertura e atualização de oportunidades.

### 13. Interface Visual
A definir na etapa de protótipo.

### 14. Observações
Relaciona RF-09, RN-01, RN-08, RN-13 e RN-14.

### 15. Referências
NEC-05; F-07; EV-04 e EV-07.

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

- [ ] Campos e estados detalhados na SRS.
