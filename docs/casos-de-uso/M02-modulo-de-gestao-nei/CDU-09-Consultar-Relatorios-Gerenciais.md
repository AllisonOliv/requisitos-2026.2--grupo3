# Especificação de Requisitos Funcionais

## Caso de Uso (CDU) — ConectaGlobal

**CDU-09 — Consultar Relatórios Gerenciais** · Módulo: M02 — Módulo de Gestão (NEI)

## Histórico de Versões

| Data | Versão | Descrição | Autor |
| --- | --- | --- | --- |
| 26/11/2026 | 1.0 | Especificação do caso de uso CDU-09 conforme template LAPIS de 16 seções. | Equipe do projeto |

---

### 1. Nome do Caso de Uso
Consultar Relatórios Gerenciais.

### 2. Objetivo
Permitir que a equipe do NEI consulte informações consolidadas sobre candidaturas, perfis e destinos procurados.

### 3. Tipo
Concreto.

### 4. Atores
- **Primário:** AT-02 — Equipe do NEI.
- **Secundário:** Não se aplica.

### 5. Precondições
Existem dados registrados e o usuário possui permissão para consultar relatórios.

### 6. Fluxo Principal
- **P1.** O usuário acessa a área de relatórios.
- **P2.** O sistema apresenta filtros disponíveis.
- **P3.** O usuário seleciona período, destino ou oportunidade, conforme filtros existentes.
- **P4.** O sistema consolida os dados autorizados.
- **P5.** O sistema apresenta o relatório.

### 7. Fluxos Alternativos
- **A1. Sem filtros**
  - A1.1. O sistema apresenta o conjunto padrão de informações permitido.

### 8. Fluxos de Exceção
- **E1. Sem dados para os filtros**
  - E1.1. O sistema informa que não foram encontrados dados.
- **E2. Acesso não autorizado**
  - E2.1. O sistema bloqueia a consulta.

### 9. Pós-condições
Relatório consultado sem alteração dos dados de origem.

### 10. Requisitos Não Funcionais
RNF-01, RNF-07, RNF-11.

### 11. Ponto de Extensão
Não se aplica.

### 12. Frequência de Utilização
Média.

### 13. Interface Visual
A definir na etapa de protótipo.

### 14. Observações
Indicadores e filtros precisam de confirmação com responsáveis. Relaciona RF-18 e RN-16.

### 15. Referências
NEC-08; F-11; EV-04.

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

- [ ] Indicadores gerenciais definidos.
