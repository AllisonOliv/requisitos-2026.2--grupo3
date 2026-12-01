# Protótipos — ConectaGlobal

Entregável 3 da P2: wireframes e protótipo navegável.

## Protótipo navegável

🔗 **<https://claude.ai/artifact/YWu2SeGgJhB7pZkKEp7Lqm>**

Treze telas navegáveis, com os dois perfis principais (estudante e equipe do NEI) e troca de perfil no cabeçalho. Cada tela exibe o identificador do caso de uso que ela realiza.

O protótipo é interativo: os filtros de oportunidade filtram de fato, e a autoavaliação de elegibilidade calcula o resultado a partir dos dados informados, demonstrando a regra RN-04 — o resultado é indicativo e **não impede** o registro da candidatura.

O mesmo protótipo está versionado aqui em [`aplicacao-navegavel/index.html`](aplicacao-navegavel/index.html): é um arquivo HTML único, sem servidor e sem dependências externas, que abre em qualquer navegador, inclusive offline.

### Fluxo sugerido para demonstração

1. Consultar oportunidades e filtrar por país
2. Abrir uma oportunidade e verificar a elegibilidade
3. Registrar a candidatura reaproveitando documentos do portfólio
4. Trocar para o perfil Equipe do NEI
5. Analisar a candidatura e registrar a decisão

## Prints das telas

| Tela | Caso de uso | Arquivo |
|---|---|---|
| Consulta de oportunidades | CDU-01 | [`prints/oportunidades.png`](prints/oportunidades.png) |
| Autoavaliação de elegibilidade | CDU-02 | [`prints/autoavaliacao.png`](prints/autoavaliacao.png) |
| Registro de candidatura | CDU-03, CDU-16 | [`prints/candidatura.png`](prints/candidatura.png) |
| Acompanhamento de candidatura | CDU-04 | [`prints/acompanhamento.png`](prints/acompanhamento.png) |
| Painel de candidaturas | CDU-07 | [`prints/painel-nei.png`](prints/painel-nei.png) |
| Análise de candidatura | CDU-07, CDU-08 | [`prints/analise-candidatura.png`](prints/analise-candidatura.png) |
| Cadastro de oportunidade | CDU-05, CDU-06 | [`prints/cadastro-oportunidade.png`](prints/cadastro-oportunidade.png) |
| Relatórios gerenciais | CDU-09 | [`prints/relatorios.png`](prints/relatorios.png) |
| Fila de moderação | CDU-18 | [`prints/moderacao.png`](prints/moderacao.png) |

## Wireframes

Wireframes de baixa fidelidade, elaborados antes do protótipo navegável para definir a estrutura de cada tela. Trazem anotações com o caso de uso, os requisitos e as regras de negócio que cada elemento atende.

| Wireframe | Caso de uso | Requisitos e regras |
|---|---|---|
| [Consulta de oportunidades](wireframes/01-consulta-de-oportunidades.svg) | CDU-01 | RF-01, RF-02 |
| [Detalhe e autoavaliação](wireframes/02-detalhe-e-autoavaliacao.svg) | CDU-01, CDU-02 | RF-03, RF-04 · RN-02, RN-04 |
| [Registro de candidatura](wireframes/03-registro-de-candidatura.svg) | CDU-03, CDU-16 | RF-06, RF-07, RF-22 · RN-05, RN-06, RN-09 |
| [Acompanhamento de candidatura](wireframes/04-acompanhamento-de-candidatura.svg) | CDU-04 | RF-07, RF-08 · RN-07, RN-10 |
| [Painel e análise — NEI](wireframes/05-painel-e-analise-nei.svg) | CDU-07, CDU-08 | RF-11, RF-12, RF-13 · RN-08, RN-10, RN-11 |
| [Moderação de conteúdo](wireframes/06-moderacao-de-conteudo.svg) | CDU-18 | RF-24 · RN-12, RN-18 |

## Observações

Protótipo de baixa fidelidade, com dados fictícios, sem servidor, sem persistência e sem autenticação real. Destina-se a validar fluxo e estrutura de informação, não aparência final nem desempenho.

As telas cobrem os casos de uso essenciais e importantes. Os casos de uso de prioridade desejável do módulo colaborativo estão representados em nível de navegação, sem detalhamento de cada atividade.
