# Especificação de Requisitos Funcionais

## Caso de Uso (CDU) — ConectaGlobal

**CDU-02 — Verificar Elegibilidade Inicial** · Módulo: M01 — Módulo do Estudante

## Histórico de Versões

| Data | Versão | Descrição | Autor |
| --- | --- | --- | --- |
| 26/11/2026 | 1.0 | Especificação do caso de uso CDU-02 conforme template LAPIS de 16 seções. | Equipe do projeto |

---

### 1. Nome do Caso de Uso
Verificar Elegibilidade Inicial.

### 2. Objetivo
Permitir que o estudante compare suas informações com os critérios cadastrados para uma oportunidade.

### 3. Tipo
Concreto.

### 4. Atores
- **Primário:** AT-01 — Estudante.
- **Secundário:** Não se aplica.

### 5. Precondições
A oportunidade possui critérios de elegibilidade cadastrados.

### 6. Fluxo Principal
- **P1.** O estudante seleciona a opção de autoavaliação da oportunidade.
- **P2.** O sistema apresenta os critérios cadastrados.
- **P3.** O estudante informa os dados solicitados.
- **P4.** O sistema verifica o preenchimento dos campos necessários.
- **P5.** O sistema compara as informações com os critérios da oportunidade.
- **P6.** O sistema apresenta resultado indicativo e informa que a análise oficial depende do processo responsável.

### 7. Fluxos Alternativos
- **A1. Dados incompletos**
  - A1.1. O sistema identifica os campos pendentes.
  - A1.2. O estudante complementa os dados e retorna ao P4.

### 8. Fluxos de Exceção
- **E1. Critérios indisponíveis**
  - E1.1. O sistema informa que não é possível realizar a autoavaliação para aquela oportunidade.
- **E2. Erro de processamento**
  - E2.1. O sistema informa que não foi possível concluir a verificação.

### 9. Pós-condições
O resultado indicativo é apresentado; nenhuma aprovação oficial é registrada por este caso de uso.

### 10. Requisitos Não Funcionais
RNF-06, RNF-07, RNF-10, RNF-12.

### 11. Ponto de Extensão
Não se aplica.

### 12. Frequência de Utilização
Média — depende do interesse do estudante em cada oportunidade.

### 13. Interface Visual
A definir na etapa de protótipo.

### 14. Observações
Relaciona RF-04 e RN-02, RN-03 e RN-04.

### 15. Referências
NEC-02; F-03; AD-01.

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

- [ ] Critérios reais de cada edital confirmados.
