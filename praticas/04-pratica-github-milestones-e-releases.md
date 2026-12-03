# Aula 04 — Prática: GitHub Milestones e Releases 🎀

> 🌷 Colocando em prática a organização de entregas, o acompanhamento de tarefas e a preparação de uma versão utilizando os recursos do GitHub.

---

## 🩷 1. Objetivo da prática

Nesta prática, utilizamos o repositório `pratica-github-issues-projects` para simular a preparação da primeira versão de um sistema de cadastro de usuários.

O objetivo foi criar um Milestone, associar tarefas, acompanhar o progresso e preparar uma Release utilizando a versão `v1.0.0`.

## 🌸 2. Criando o Milestone

Primeiro, acessamos o repositório e navegamos até:

**Issues → Milestones → New milestone**

Criamos um Milestone com as seguintes configurações:

| Campo | Configuração |
| :--- | :--- |
| Title | `v1.0.0` |
| Description | Primeira versão estável do sistema de cadastro de usuários. Reúne as funcionalidades iniciais e suas respectivas correções. |
| Due date | Data futura definida durante a prática. |

Após preencher os campos, clicamos em **Create milestone**.

O Milestone foi criado com sucesso.

## 🧩 3. Associando as Issues

Em seguida, associamos ao Milestone as Issues relacionadas ao desenvolvimento do sistema.

Realizamos a associação por meio do campo **Milestone**, disponível na lateral direita de cada Issue.

As tarefas ficaram organizadas da seguinte maneira:

| Issue | Descrição | Situação |
| :--- | :--- | :--- |
| #2 | Criar estrutura inicial do cadastro de usuários | Open |
| #3 | Implementar formulário de cadastro | Open |
| #4 | Validar os campos obrigatórios | Closed |

A Issue #4 já estava fechada, pois sua implementação havia sido concluída durante a prática da Aula 03.

### 📊 Acompanhando o progresso

Depois de associar as três Issues, acessamos novamente o Milestone para verificar seu indicador de progresso.

O resultado apresentado foi:

**33% concluído — 1 de 3 tarefas finalizadas.**

Isso demonstrou como o GitHub atualiza automaticamente o progresso de um Milestone de acordo com as Issues e os Pull Requests associados.

## 🔎 4. Conferindo as tarefas e os Pull Requests

Antes de preparar a versão, verificamos o estado dos recursos existentes no repositório.

Acessamos a aba **Pull Requests** e confirmamos que o PR #5, relacionado à implementação das validações dos campos obrigatórios, estava com o status:

```text
Pull request successfully merged and closed
```

Isso confirmou que as alterações haviam sido integradas à branch principal.

Também verificamos novamente as Issues:

- Issue #2: continuava aberta;
- Issue #3: continuava aberta;
- Issue #4: permanecia fechada.

Como as Issues #2 e #3 ainda estavam abertas, mantivemos o Milestone com 33% de progresso, sem fechar tarefas artificialmente.

## 🏷️ 5. Preparando a Tag da versão

Para preparar a identificação da versão `v1.0.0`, acessamos a área de Tags do repositório.

Durante a prática, encontramos a opção **Create new release**, que permite configurar a Tag durante a criação de uma Release.

Iniciamos o processo e configuramos:

| Campo | Configuração |
| :--- | :--- |
| Choose a tag | `v1.0.0` |
| Target | `main` |

Ao informar o nome da Tag, o GitHub apresentou a mensagem:

```text
Excellent! This tag will be created from the target when you publish this release.
```

Essa mensagem indicou que a Tag seria criada a partir da branch `main` quando a Release fosse publicada.

**Observação:** como salvamos a Release como rascunho, a Tag ainda não foi criada efetivamente. Sua criação ficará pendente até a publicação da Release.

## 🚀 6. Criando a Release como Draft

Depois de configurar a Tag, preparamos as informações da Release.

Utilizamos os seguintes dados:

**Release title:**

```text
v1.0.0 — Primeira versão do sistema de cadastro
```

**Description:**

```markdown
## Sobre esta versão

Primeira versão de demonstração do sistema de cadastro de usuários.

## Funcionalidades implementadas
- Validação dos campos obrigatórios.

## Próximas melhorias
- Estrutura inicial do cadastro.
- Implementação do formulário de cadastro.
```

Como as Issues #2 e #3 ainda estavam abertas, optamos por salvar a Release como **Draft**, utilizando a opção **Save draft**.

Dessa forma, conseguimos preparar a publicação sem disponibilizar oficialmente uma versão que ainda possui tarefas pendentes.

### 🔍 Conferindo o resultado

Após salvar, acessamos a área de Releases e verificamos que a publicação aparecia com o status:

```text
Draft
```

Também confirmamos que a Tag ainda não aparecia na lista, pois sua criação está vinculada à publicação da Release.

## 💗 7. Resultados da prática

Ao finalizar os exercícios, conseguimos:

- Criar o Milestone `v1.0.0`;
- Associar três Issues ao Milestone;
- Acompanhar o progresso de 33%;
- Verificar o estado de um Pull Request já integrado;
- Identificar as tarefas concluídas e pendentes;
- Configurar a Tag `v1.0.0` com destino na branch `main`;
- Preparar as informações de uma Release;
- Salvar a publicação como Draft.

A prática permitiu compreender como os recursos do GitHub podem ser utilizados em conjunto para organizar e preparar versões de um projeto.

## 📝 8. Resumo da prática

- Milestones agrupam tarefas relacionadas a uma entrega.
- Issues e Pull Requests podem ser associados a um Milestone.
- O GitHub atualiza automaticamente o progresso conforme os itens são concluídos.
- Tags identificam commits específicos do histórico do Git.
- Releases reúnem informações sobre versões do projeto.
- Uma Release pode ser salva como Draft antes de sua publicação.
- Quando uma Tag é configurada para ser criada durante a publicação, ela só é criada efetivamente quando a Release é publicada.

---
