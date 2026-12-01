# Especificação de Requisitos Funcionais

## Caso de Uso (CDU) — ConectaGlobal

**CDU-08 — Gerenciar Notificações** · Módulo: M02 — Módulo de Gestão (NEI)

## Histórico de Versões

| Data | Versão | Descrição | Autor |
| --- | --- | --- | --- |
| 26/11/2026 | 1.0 | Especificação do caso de uso CDU-08 conforme template LAPIS de 16 seções. | Equipe do projeto |

---

### 1. Nome do Caso de Uso
Gerenciar Notificações.

### 2. Objetivo
Permitir que o sistema disponibilize avisos relacionados a prazos, pendências e mudanças de situação.

### 3. Tipo
Concreto.

### 4. Atores
- **Primário:** AT-02 — Equipe do NEI, para configuração/gestão de eventos quando autorizada.
- **Secundário:** AT-01 — Estudante, como destinatário das notificações.

### 5. Precondições
Existem eventos relevantes configurados para gerar notificação.

### 6. Fluxo Principal
- **P1.** Ocorre um evento configurado, como prazo próximo, pendência ou mudança de situação.
- **P2.** O sistema identifica os usuários relacionados ao evento.
- **P3.** O sistema prepara a notificação com as informações permitidas.
- **P4.** O sistema disponibiliza a notificação ao destinatário.
- **P5.** O destinatário consulta o aviso.

### 7. Fluxos Alternativos
- **A1. Destinatário sem notificação pendente**
  - A1.1. O sistema apresenta a área de notificações sem novos avisos.

### 8. Fluxos de Exceção
- **E1. Falha na geração**
  - E1.1. O sistema registra a falha para tratamento, sem indicar envio concluído.

### 9. Pós-condições
A notificação fica disponível quando gerada com sucesso.

### 10. Requisitos Não Funcionais
RNF-07, RNF-09, RNF-11.

### 11. Ponto de Extensão
Não se aplica.

### 12. Frequência de Utilização
Média; depende dos eventos cadastrados.

### 13. Interface Visual
A definir na etapa de protótipo.

### 14. Observações
Canais e prazos de envio precisam ser definidos na P2. Relaciona RF-13 e RN-17.

### 15. Referências
NEC-04; F-10.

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

- [ ] Canais e tempos definidos.
