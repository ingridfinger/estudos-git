# Aula 03 — GitHub Issues e Projects 🎀

> 🌷 Aprendendo a registrar tarefas, organizar atividades e acompanhar o andamento de projetos utilizando GitHub Issues e Projects.

---

## 🩷 1. Introdução ao gerenciamento de projetos

Durante o desenvolvimento de um software, é comum surgirem tarefas, erros, melhorias e novas funcionalidades que precisam ser organizadas e acompanhadas.

O GitHub oferece ferramentas que ajudam nesse processo:

- **GitHub Issues:** permite registrar e acompanhar tarefas, problemas e melhorias.
- **GitHub Projects:** permite organizar e visualizar várias tarefas em um mesmo projeto.

Essas ferramentas facilitam a colaboração entre desenvolvedores, ajudam a distribuir responsabilidades e permitem acompanhar o progresso do trabalho.

## 🧩 2. O que são GitHub Issues?

As **Issues** são registros utilizados para documentar atividades que precisam ser realizadas em um repositório.

Podem representar:

- 🐛 **Bugs:** erros ou comportamentos inesperados no sistema.
- ✨ **Features:** novas funcionalidades.
- 🔧 **Improvements:** melhorias em funcionalidades existentes.
- 📋 **Tasks:** tarefas gerais que precisam ser executadas.

Uma Issue funciona como um registro individual de uma atividade, permitindo que os participantes acompanhem sua descrição, responsáveis, comentários e andamento.

### 2.1. Principais elementos de uma Issue

| Elemento | Função |
| :--- | :--- |
| **Title** | Identifica a tarefa por meio de um título. |
| **Description** | Apresenta os detalhes e as informações da atividade. |
| **Assignees** | Define quem será responsável pela tarefa. |
| **Labels** | Classifica e organiza as Issues por categorias. |
| **Milestones** | Agrupa Issues relacionadas a um objetivo ou entrega. |
| **Comments** | Permite discussões e atualizações sobre a atividade. |

### 2.2. Labels (Etiquetas)

As Labels são utilizadas para categorizar e identificar Issues.

Alguns exemplos:

| Label | Utilização |
| :--- | :--- |
| `bug` | Identifica erros no sistema. |
| `enhancement` | Indica melhorias ou aprimoramentos. |
| `documentation` | Relaciona-se à documentação. |
| `help wanted` | Indica que ajuda é bem-vinda. |
| `good first issue` | Sinaliza tarefas adequadas para iniciantes. |

As etiquetas facilitam a organização e permitem filtrar Issues por categoria.

### 2.3. Milestones (Marcos)

Um Milestone permite agrupar Issues relacionadas a um objetivo ou entrega específica.

Por exemplo, em um projeto que possui como objetivo lançar a versão 1.0 de um sistema, podemos criar um Milestone chamado `Versão 1.0` e associar a ele todas as tarefas necessárias para essa entrega.

Dessa forma, conseguimos acompanhar o progresso do conjunto de atividades.

## 🔗 3. Relacionando Issues, Branches e Pull Requests

Uma das funcionalidades interessantes do GitHub é a possibilidade de conectar Issues ao fluxo de desenvolvimento.

Imagine que identificamos um erro na validação de e-mail de um sistema.

Podemos organizar o trabalho da seguinte maneira:

1. **Issue:** registramos o problema que precisa ser corrigido.
2. **Branch:** criamos uma branch para desenvolver a correção.
3. **Pull Request:** enviamos as alterações para revisão e integração.
4. **Fechamento da Issue:** após a integração da correção, a Issue pode ser fechada.

### 3.1. Fechamento automático de Issues

O GitHub permite fechar Issues automaticamente quando um Pull Request é integrado à branch padrão do repositório, utilizando palavras-chave específicas.

Exemplos:

```text
Closes #12
Fixes #12
Resolves #12
```

O número representa o identificador da Issue que será fechada.

Também existem variações dessas palavras-chave, como `close`, `fix` e `resolve`.

Esse recurso conecta o registro do problema à alteração que o resolveu, facilitando o acompanhamento do histórico de desenvolvimento.

## 📂 4. O que são GitHub Projects?

O **GitHub Projects** é uma ferramenta de gerenciamento que permite organizar, acompanhar e visualizar várias tarefas de um projeto.

Enquanto uma Issue representa uma atividade individual, um Project permite reunir diversas atividades e acompanhar o progresso geral do trabalho.

O GitHub Projects oferece diferentes formas de visualizar as informações.

### 4.1. Table (Tabela)

Organiza as tarefas em linhas e colunas, de maneira semelhante a uma planilha.

É útil para visualizar várias informações ao mesmo tempo, como título, responsável, status e prioridade.

### 4.2. Board (Quadro)

Apresenta as tarefas em colunas, geralmente separadas por status.

É semelhante a um quadro Kanban, permitindo acompanhar visualmente o andamento das atividades.

Exemplo:

| Todo | In Progress | Done |
| :--- | :--- | :--- |
| Criar cadastro | Corrigir login | Atualizar documentação |
| Implementar busca | | |

Conforme o trabalho avança, os cartões podem ser movidos entre as colunas.

### 4.3. Roadmap (Linha do tempo)

Permite visualizar tarefas e marcos em uma linha do tempo, considerando suas datas e períodos.

É útil para acompanhar prazos, entregas e planejamento das atividades.

### 4.4. Diferença entre Table, Board e Roadmap

| Visualização | Organização | Finalidade |
| :--- | :--- | :--- |
| **Table** | Linhas e colunas | Consultar e organizar informações. |
| **Board** | Cartões em colunas | Acompanhar o andamento das tarefas. |
| **Roadmap** | Linha do tempo | Visualizar prazos e entregas. |

## 🧩 5. Campos personalizados (Custom Fields)

Os **Custom Fields** permitem adicionar informações personalizadas às tarefas de um Project.

Eles ajudam a organizar os registros de acordo com as necessidades da equipe.

Alguns tipos de campos disponíveis:

| Tipo de campo | Função | Exemplo |
| :--- | :--- | :--- |
| **Text** | Armazena textos livres. | Nome do responsável. |
| **Number** | Armazena números. | Quantidade de tarefas. |
| **Date** | Registra datas. | Prazo de entrega. |
| **Single select** | Permite selecionar uma opção. | Prioridade: Alta, Média ou Baixa. |
| **Iteration** | Organiza atividades em períodos. | Sprint 1, Sprint 2. |

Esses campos permitem visualizar informações importantes sem precisar abrir cada Issue individualmente.

## 🔎 6. Filtros, ordenação e agrupamento

Quando um Project possui muitas tarefas, encontrar informações específicas pode se tornar difícil.

Para facilitar a organização, o GitHub Projects oferece recursos de filtragem, ordenação e agrupamento.

### 6.1. Filters (Filtros)

Permitem exibir apenas as tarefas que atendem a determinadas condições.

Exemplos:

- Mostrar somente tarefas com prioridade alta.
- Exibir apenas Issues atribuídas a uma pessoa.
- Visualizar somente tarefas que ainda não foram concluídas.

### 6.2. Sort (Ordenação)

Permite organizar os registros de acordo com determinado campo.

Exemplos:

- Ordenar tarefas por prioridade.
- Organizar por data de entrega.
- Ordenar alfabeticamente pelo título.

### 6.3. Group by (Agrupamento)

Permite separar os itens em grupos com base em um campo.

Por exemplo, ao agrupar por Status, as tarefas são organizadas em categorias como `Todo`, `In Progress` e `Done`.

### 6.4. Diferença entre Filters e Group by

- **Filters:** selecionam quais tarefas serão exibidas.
- **Group by:** organiza as tarefas em grupos de acordo com um campo.

Também podemos utilizar os dois recursos juntos, filtrando tarefas de prioridade alta e agrupando os resultados por status.

## ⚙️ 7. Automação no GitHub Projects

O GitHub Projects oferece recursos de automação que ajudam a reduzir atualizações manuais.

Podemos configurar comportamentos como:

- Adicionar automaticamente ao Project novas Issues de um repositório.
- Atualizar o status de uma tarefa quando uma Pull Request vinculada for integrada.
- Arquivar itens que já foram concluídos, conforme as regras configuradas.

A disponibilidade e as opções de automação podem variar de acordo com as configurações do Project.

É importante lembrar que essas ações dependem das regras de automação configuradas.

## 🌷 8. Boas práticas ao utilizar Issues e Projects

Para manter um projeto organizado, algumas práticas são importantes:

1. Criar Issues com títulos claros e descrições completas.
2. Utilizar Labels para categorizar as tarefas.
3. Definir responsáveis quando possível.
4. Manter os status atualizados.
5. Utilizar Milestones para acompanhar entregas.
6. Evitar Issues duplicadas.
7. Vincular Pull Requests às Issues correspondentes.
8. Manter o Project organizado e revisar as tarefas periodicamente.

## 📝 9. Resumo da aula

- 📋 **Issues:** registram tarefas, problemas e melhorias.
- 👤 **Assignees:** definem os responsáveis pelas tarefas.
- 🏷️ **Labels:** classificam e organizam as Issues.
- 🎯 **Milestones:** agrupam tarefas relacionadas a um objetivo ou entrega.
- 🔗 **Pull Requests:** podem ser vinculados às Issues e fechá-las automaticamente.
- 📂 **Projects:** organizam e acompanham várias tarefas.
- 📊 **Table:** apresenta as tarefas em linhas e colunas.
- 📌 **Board:** apresenta as tarefas em colunas, como um quadro Kanban.
- 🗓️ **Roadmap:** permite visualizar atividades em uma linha do tempo.
- 🧩 **Custom Fields:** adicionam informações personalizadas.
- 🔎 **Filters:** permitem filtrar tarefas.
- 📚 **Group by:** organiza tarefas em grupos.
- ⚙️ **Automations:** automatizam determinadas ações do Project.

---
