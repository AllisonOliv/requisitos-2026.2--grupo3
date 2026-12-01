# Especificação de Requisitos Funcionais

## Caso de Uso (CDU) — ConectaGlobal

**CDU-14 — Gerenciar Usuários e Permissões** · Módulo: M05 — Acesso e Administração

## Histórico de Versões

| Data | Versão | Descrição | Autor |
| --- | --- | --- | --- |
| 26/11/2026 | 1.0 | Especificação do caso de uso CDU-14 conforme template LAPIS de 16 seções. | Equipe do projeto |

---

### 1. Nome do Caso de Uso
Gerenciar Usuários e Permissões.

### 2. Objetivo
Permitir que o administrador mantenha usuários, perfis e permissões do sistema.

### 3. Tipo
Concreto.

### 4. Atores
- **Primário:** AT-07 — Administrador do sistema.
- **Secundário:** Não se aplica.

### 5. Precondições
Administrador identificado e autorizado.

### 6. Fluxo Principal
- **P1.** O administrador acessa a área de usuários.
- **P2.** O sistema apresenta os registros disponíveis.
- **P3.** O administrador seleciona um usuário ou solicita novo cadastro.
- **P4.** O administrador define ou atualiza o perfil e as permissões.
- **P5.** O sistema valida a operação.
- **P6.** O sistema registra a alteração e apresenta confirmação.

### 7. Fluxos Alternativos
- **A1. Consultar usuário**
  - A1.1. O administrador seleciona um usuário.
  - A1.2. O sistema apresenta dados permitidos.

### 8. Fluxos de Exceção
- **E1. Permissão insuficiente**
  - E1.1. O sistema bloqueia a operação.
- **E2. Dados inválidos**
  - E2.1. O sistema informa os campos a corrigir.

### 9. Pós-condições
Usuário ou permissões atualizados conforme autorização.

### 10. Requisitos Não Funcionais
RNF-07, RNF-08, RNF-09, RNF-11.

### 11. Ponto de Extensão
Não se aplica.

### 12. Frequência de Utilização
Baixa.

### 13. Interface Visual
A definir na etapa de protótipo.

### 14. Observações
Relaciona RF-19 e RN-13, RN-14.

### 15. Referências
F-15; RNF-07.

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

- [ ] Matriz definitiva de perfis e permissões definida.
