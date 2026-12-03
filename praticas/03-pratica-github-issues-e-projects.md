# Aula 03 — Prática: GitHub Issues e Projects 🎀

> 🌷 Aplicando na prática a organização de tarefas, o acompanhamento de atividades e a colaboração utilizando GitHub Issues, Projects e Pull Requests.

---

## 🩷 1. Preparando o ambiente

Para realizar a prática, criamos um repositório privado chamado:

`pratica-github-issues-projects`

O objetivo foi simular o gerenciamento de tarefas de um sistema de cadastro de usuários, utilizando os recursos de organização e colaboração do GitHub.

Também criamos um Project chamado **Sistema de Cadastro de Usuários**, utilizando a visualização Board.

## 📋 2. Criando o GitHub Project

Na aba Projects do repositório, criamos um projeto utilizando o modelo Board.

O quadro foi organizado em três colunas:

| Coluna | Finalidade |
| :--- | :--- |
| Todo | Tarefas que ainda precisam ser realizadas. |
| In Progress | Tarefas em andamento. |
| Done | Tarefas concluídas. |

Durante a criação, habilitamos a opção de adicionar automaticamente ao Project as novas Issues criadas no repositório.

Assim, as tarefas passaram a aparecer automaticamente no quadro, inicialmente na coluna Todo.

## 📝 3. Criando e organizando Issues

Criamos Issues para representar tarefas relacionadas ao desenvolvimento do sistema.

Entre as atividades registradas, tivemos:

- **#2 — Criar estrutura inicial do cadastro de usuários**
- **#3 — Implementar formulário de cadastro**
- **#4 — Validar os campos obrigatórios**

Também praticamos a organização das Issues utilizando:

- **Assignee:** pessoa responsável pela tarefa.
- **Labels:** identificação do tipo de atividade.
- **Priority:** indicação do nível de prioridade.

### 🌸 Labels utilizadas

| Label | Finalidade |
| :--- | :--- |
| `task` | Identifica tarefas do projeto. |
| `enhancement` | Identifica melhorias ou novas funcionalidades. |

Também criamos a label `task` para classificar as atividades.

## 🎀 4. Movimentando as tarefas no Board

Depois de criar as Issues, organizamos o andamento das atividades no Board.

Movemos as Issues #2 e #3 de Todo para In Progress, enquanto a Issue #4 permaneceu inicialmente em Todo.

Essa movimentação permitiu acompanhar visualmente o progresso das tarefas.

## 🩷 5. Criando um Issue Field de prioridade

Durante a prática, conhecemos os Issue Fields, campos que podem ser definidos nas configurações da conta do GitHub.

Criamos um campo chamado:

`Prioridade`

Configuração utilizada:

- **Descrição:** Indica o nível de prioridade da tarefa.
- **Tipo:** Single select.
- **Opções:** Alta, Média e Baixa.
- **Visibilidade:** Restricted.

Depois, adicionamos o campo à visualização Table do Project e definimos as prioridades:

| Issue | Tarefa | Prioridade |
| :--- | :--- | :--- |
| #2 | Criar estrutura inicial | Alta |
| #3 | Implementar formulário | Alta |
| #4 | Validar campos obrigatórios | Média |

### 🔎 Utilizando filtros e agrupamentos

Na visualização Table, praticamos:

- **Filter:** exibir somente os itens que atendem a uma condição, como prioridade Alta.
- **Group by:** organizar os itens em grupos de acordo com um campo, como Prioridade.

Também comparamos as visualizações:

- **Board:** acompanha o andamento das tarefas por meio de colunas.
- **Table:** apresenta os itens em formato de tabela, facilitando a consulta e a organização dos campos.

## 🌷 6. Criando uma branch pelo GitHub

Para simular o desenvolvimento de uma tarefa, criamos uma branch diretamente pelo site do GitHub.

Nome utilizado:

`feature/validacao-campos`

Essa branch foi criada a partir da `main`, permitindo desenvolver a alteração separadamente da versão principal.

## 📄 7. Criando o arquivo de validação

Na branch `feature/validacao-campos`, criamos o arquivo:

`validacao.md`

Conteúdo utilizado:

```markdown
# Validação dos campos obrigatórios

## Objetivo
Garantir que os campos obrigatórios sejam preenchidos antes do cadastro.

## Regras de validação
- O nome é obrigatório.
- O e-mail é obrigatório.
- A senha é obrigatória.

## Resultado esperado
O cadastro só poderá ser concluído quando todos os campos obrigatórios estiverem preenchidos.
```

Depois, registramos a alteração por meio de um commit diretamente pela interface do GitHub.

Mensagem utilizada:

`feat: adiciona documentação das validações obrigatórias`

## 🔗 8. Criando um Pull Request

Após realizar a alteração, abrimos um Pull Request para propor a integração da branch `feature/validacao-campos` com a `main`.

O Pull Request criado foi o **#5**.

Título utilizado:

`feat: adiciona validacao dos campos obrigatorios`

Na descrição, registramos o objetivo e as alterações realizadas.

Também adicionamos a referência:

`Closes #4`

Essa expressão informa ao GitHub que a Issue #4 deve ser fechada automaticamente quando o Pull Request for integrado à branch padrão.

### 🔍 Conferindo o vínculo

Antes do merge, verificamos:

- A presença de `Closes #4` na descrição;
- A Issue #4 vinculada na seção Development;
- O arquivo `validacao.md` na aba Files changed.

O GitHub reconheceu corretamente o vínculo e informou que a integração do Pull Request poderia fechar a Issue relacionada.

## 🚀 9. Realizando o Merge

Com as informações conferidas, realizamos o merge do Pull Request #5 na branch `main`.

O GitHub apresentou a confirmação:

`Pull request successfully merged and closed`

O commit gerado durante a integração foi:

`95a8e8a`

Após a integração, a Issue #4 foi fechada automaticamente e seu cartão passou para a coluna Done no GitHub Projects.

Esse comportamento demonstrou a integração entre Issues, Pull Requests e Projects.

## 🧹 10. Removendo a branch

Depois de concluir o merge, utilizamos a opção **Delete branch** disponibilizada pelo GitHub.

Assim, removemos a branch temporária:

`feature/validacao-campos`

A alteração já estava integrada à `main`, portanto a exclusão da branch não removeu o conteúdo incorporado ao projeto.

## 📝 11. Resumo da prática

Durante a atividade, conseguimos:

- Criar um repositório privado para os exercícios.
- Criar e configurar um GitHub Project.
- Organizar tarefas por meio de Issues.
- Utilizar assignees e labels.
- Criar um Issue Field de prioridade.
- Adicionar campos à visualização Table.
- Utilizar filtros e agrupamentos.
- Acompanhar tarefas no Board.
- Criar uma branch pelo GitHub.
- Editar e registrar um arquivo diretamente pelo site.
- Criar um Pull Request.
- Vincular uma Issue utilizando `Closes #4`.
- Integrar alterações à `main`.
- Verificar o fechamento automático de uma Issue.
- Excluir uma branch após o merge.

---
