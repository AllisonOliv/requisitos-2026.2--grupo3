# Protótipos — ConectaGlobal

Entregável 3 da P2: wireframes e protótipo navegável.

## Protótipo navegável

🔗 **<https://claude.ai/artifact/YWu2SeGgJhB7pZkKEp7Lqm>**

Treze telas navegáveis, com os dois perfis principais (estudante e equipe do NEI) e troca de perfil no cabeçalho. Cada tela exibe o identificador do caso de uso que ela realiza.

O protótipo é interativo: os filtros de oportunidade (país, área, modalidade, prazo e benefício) filtram de fato, e a autoavaliação de elegibilidade calcula o resultado a partir dos dados informados, demonstrando a regra RN-04 — o resultado é indicativo e **não impede** o registro da candidatura.

Os critérios de elegibilidade são dados de cada oportunidade, e não constantes do protótipo: o texto exibido na tela de detalhe, os campos do formulário de autoavaliação e o cálculo do resultado são todos gerados a partir da mesma lista de critérios, de modo que oportunidades diferentes pedem informações diferentes e nunca divergem entre a tela e o cálculo (RN-02, RN-03).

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

## Identidade visual

A paleta e a tipografia reproduzem as do site da Diretoria de Relações Internacionais / NEI da Unifor (`unifor.br/dri/inicial`):

| Cor | Hex | Uso no protótipo |
|---|---|---|
| Azul institucional | `#033DC3` | Cabeçalho e barra de navegação |
| Navy | `#141C69` | Pílula do menu, cartões de indicadores, rodapé |
| Azul claro | `#3A97FC` | Destaques, barras de dados e borda superior dos cartões |
| Laranja | `#C2670B` | Ação principal, mesmo papel do único botão de ação do site |

Tipografia: **Open Sans**, nos pesos 400, 600, 700 e 800 — a mesma do site institucional.

O cabeçalho usa o logotipo oficial da Unifor na versão horizontal negativa, própria para fundo escuro, embutido no HTML a partir do arquivo em [`marca/unifor-logo-horizontal-negative.svg`](marca/unifor-logo-horizontal-negative.svg). Ao lado dele ficam a marca do ConectaGlobal e a identificação do Núcleo de Estratégias Internacionais.

Uma diferença deliberada em relação ao site: no site o azul ocupa o fundo de toda a página. Num sistema de uso contínuo isso reduz a legibilidade e elimina a hierarquia visual, porque nada se destaca quando tudo é azul. Aqui o azul institucional fica na moldura (cabeçalho, navegação e rodapé) e a área de trabalho usa fundo claro, preservando a identidade sem prejudicar a leitura.

O painel de indicadores do CDU-09 reproduz a estrutura do painel **METAS** acompanhado pelo NEI: número grande com rótulo descritivo abaixo.

As situações de candidatura usam cor, ponto e palavra ao mesmo tempo, para não depender apenas de cor na identificação do estado.

## Observações

Protótipo de baixa fidelidade, com dados fictícios, sem servidor, sem persistência e sem autenticação real. Destina-se a validar fluxo e estrutura de informação, não aparência final nem desempenho.

As telas cobrem os casos de uso essenciais e importantes. Os casos de uso de prioridade desejável do módulo colaborativo estão representados em nível de navegação, sem detalhamento de cada atividade.
