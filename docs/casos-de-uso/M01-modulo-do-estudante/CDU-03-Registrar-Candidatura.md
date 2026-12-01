# Especificação de Requisitos Funcionais

## Caso de Uso (CDU) — ConectaGlobal

**CDU-03 — Registrar Candidatura** · Módulo: M01 — Módulo do Estudante

## Histórico de Versões

| Data | Versão | Descrição | Autor |
| --- | --- | --- | --- |
| 26/11/2026 | 1.0 | Especificação do caso de uso CDU-03 conforme template LAPIS de 16 seções. | Equipe do projeto |

---

### 1. Nome do Caso de Uso
Registrar Candidatura.

### 2. Objetivo
Permitir que o estudante registre manifestação de interesse ou candidatura a uma oportunidade.

### 3. Tipo
Concreto.

### 4. Atores
- **Primário:** AT-01 — Estudante.
- **Secundário:** Não se aplica.

### 5. Precondições
O estudante está identificado no sistema e a oportunidade está publicada e dentro do prazo configurado.

### 6. Fluxo Principal
- **P1.** O estudante seleciona a oportunidade.
- **P2.** O sistema apresenta condições e documentos exigidos.
- **P3.** O estudante informa os dados solicitados e confirma a manifestação.
- **P4.** O sistema valida os campos obrigatórios.
- **P5.** O sistema verifica o prazo da oportunidade.
- **P6.** O sistema registra a candidatura vinculada ao estudante e à oportunidade.
- **P7.** O sistema apresenta confirmação e situação inicial do registro.

### 7. Fluxos Alternativos
- **A1. Dados obrigatórios ausentes**
  - A1.1. O sistema destaca os campos pendentes.
  - A1.2. O estudante complementa os dados e retorna ao P4.

### 8. Fluxos de Exceção
- **E1. Prazo encerrado**
  - E1.1. O sistema impede o envio e informa o encerramento do prazo.
- **E2. Oportunidade indisponível**
  - E2.1. O sistema informa que a oportunidade não aceita novas candidaturas.
- **E3. Falha no registro**
  - E3.1. O sistema informa que o registro não foi concluído e não apresenta confirmação de sucesso.

### 9. Pós-condições
A candidatura fica registrada e vinculada ao estudante e à oportunidade.

### 10. Requisitos Não Funcionais
RNF-05, RNF-07, RNF-09, RNF-10.

### 11. Ponto de Extensão
CDU-04 — Acompanhar Candidatura, após o registro.

### 12. Frequência de Utilização
Média — varia conforme a abertura de oportunidades.

### 13. Interface Visual
A definir na etapa de protótipo.

### 14. Observações
Relaciona RF-06 e RN-05, RN-06 e RN-09.

### 15. Referências
NEC-03; F-05; AD-02.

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

- [x] Pontos de entrada e saída dos fluxos alternativos estão explícitos.
- [x] Fluxos de exceção estão vinculados aos passos corretos da solução.
- [x] Referências internas entre passos (retorna/segue para) estão corretas.
- [ ] Interface visual coerente com o fluxo descrito — telas em `prototipos/`, vínculo por tela a formalizar.
- [x] Referências para visão da demanda, glossário e RNF estão atualizadas.

#### 16.4 Revisão final

- [x] Não há contradições entre seções do artefato — verificado em `docs/12-revisao-consistencia.md`.
- [x] Links internos e externos foram validados.
- [x] Documento revisado por pares da equipe.
- [ ] Artefato pronto para uso em desenvolvimento e testes — depende das pendências listadas abaixo.

#### 16.5 Pendências registradas

- [ ] Estados e dados obrigatórios detalhados na SRS.
