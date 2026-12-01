# Especificação de Requisitos Funcionais

## Caso de Uso (CDU) — ConectaGlobal

**CDU-07 — Analisar Candidaturas** · Módulo: M02 — Módulo de Gestão (NEI)

## Histórico de Versões

| Data | Versão | Descrição | Autor |
| --- | --- | --- | --- |
| 26/11/2026 | 1.0 | Especificação do caso de uso CDU-07 conforme template LAPIS de 16 seções. | Equipe do projeto |
| 30/11/2026 | 1.1 | Inclusão de RN-11 nas observações: a aprovação registrada é interna e não representa aceitação pela instituição de destino. | Equipe do projeto |

---

### 1. Nome do Caso de Uso
Analisar Candidaturas.

### 2. Objetivo
Permitir que a equipe do NEI consulte candidaturas e registre o andamento da análise.

### 3. Tipo
Concreto.

### 4. Atores
- **Primário:** AT-02 — Equipe do NEI.
- **Secundário:** AT-03 — Coordenador de curso, quando sua participação for aplicável e autorizada.

### 5. Precondições
Existem candidaturas registradas e o usuário possui permissão de consulta.

### 6. Fluxo Principal
- **P1.** A equipe do NEI acessa o painel de candidaturas.
- **P2.** O sistema apresenta candidaturas conforme as permissões do usuário.
- **P3.** O usuário seleciona uma candidatura.
- **P4.** O sistema apresenta dados e documentos autorizados.
- **P5.** O usuário registra observação ou atualiza a situação conforme as opções disponíveis.
- **P6.** O sistema registra responsável, data/hora e situação resultante.
- **P7.** O sistema confirma a atualização.

### 7. Fluxos Alternativos
- **A1. Documentação pendente**
  - A1.1. O usuário registra a pendência.
  - A1.2. O sistema associa a pendência à candidatura para consulta pelo estudante.

### 8. Fluxos de Exceção
- **E1. Acesso não autorizado**
  - E1.1. O sistema bloqueia a consulta ou alteração.
- **E2. Transição de situação inválida**
  - E2.1. O sistema não realiza a alteração e informa a inconsistência.

### 9. Pós-condições
A candidatura permanece consultável com o histórico atualizado, quando houver alteração.

### 10. Requisitos Não Funcionais
RNF-07, RNF-09, RNF-11.

### 11. Ponto de Extensão
Não se aplica.

### 12. Frequência de Utilização
Alta durante períodos de seleção.

### 13. Interface Visual
A definir na etapa de protótipo.

### 14. Observações
As situações e transições oficiais permanecem pendentes de confirmação (PQ-02). Relaciona RF-11, RF-12, RN-07, RN-10, RN-11 e RN-15. A aprovação registrada aqui é interna: não representa aceitação pela instituição de destino nem concessão de bolsa (RN-11).

### 15. Referências
NEC-04, NEC-05; F-09; EV-04.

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

- [ ] Estados/transições confirmados com o processo responsável.
