# Aula 02 — Estratégias de Branching e Git Flow 🎀

> 🌷 Aprendendo a organizar branches, conhecer diferentes fluxos de desenvolvimento e entender como equipes trabalham com funcionalidades, correções e versões.

---

## 🩷 1. O que é uma estratégia de branching?

Uma **estratégia de branching** define regras para organizar a criação, utilização e integração de branches em um projeto.

As branches permitem desenvolver funcionalidades e corrigir problemas sem modificar diretamente a versão principal do projeto.

As equipes utilizam essas estratégias para:

- Permitir que várias pessoas trabalhem simultaneamente;
- Evitar que alterações incompletas cheguem à versão estável;
- Organizar funcionalidades e correções;
- Facilitar revisões de código;
- Controlar a preparação de novas versões.

## 🌸 2. Padrões de nomenclatura de branches

Uma prática comum é utilizar prefixos para identificar a finalidade de cada branch.

| Prefixo    | Finalidade                                   | Exemplo                     |
| :--------- | :------------------------------------------- | :-------------------------- |
| `feature/` | Desenvolvimento de funcionalidades.          | `feature/cadastro-usuarios` |
| `bugfix/`  | Correção de erros durante o desenvolvimento. | `bugfix/validacao-email`    |
| `hotfix/`  | Correções urgentes em produção.              | `hotfix/erro-login`         |
| `release/` | Preparação de uma versão.                    | `release/1.0.0`             |

Esses prefixos são convenções utilizadas para facilitar a organização. Não são palavras reservadas do Git.

### Criando branches com esses padrões

Para criar uma branch e mudar para ela:

```bash
git switch -c feature/cadastro-usuarios
```

Para listar as branches:

```bash
git branch
```

A branch atual aparece identificada com `*`.

## 🧩 3. Conhecendo o Git Flow

O **Git Flow** é um modelo de branching que organiza o desenvolvimento utilizando branches com responsabilidades específicas.

É especialmente útil em projetos que possuem ciclos de lançamento e versões planejadas.

### Branches principais

| Branch    | Responsabilidade                                                                   |
| :-------- | :--------------------------------------------------------------------------------- |
| `main`    | Mantém o histórico das versões estáveis e lançadas.                                |
| `develop` | Reúne funcionalidades concluídas que estão sendo preparadas para a próxima versão. |

### Branches auxiliares

| Branch     | Responsabilidade                                |
| :--------- | :---------------------------------------------- |
| `feature/` | Desenvolve novas funcionalidades.               |
| `release/` | Prepara uma versão para publicação.             |
| `hotfix/`  | Corrige problemas urgentes na versão publicada. |

### 🌷 Como funciona o fluxo?

**1. Feature**

As branches `feature/` são criadas a partir da `develop`.

Após o desenvolvimento e os testes, suas alterações são integradas novamente à `develop`.

```bash
git switch develop
git switch -c feature/cadastro-usuarios
```

Após concluir a funcionalidade:

```bash
git switch develop
git merge feature/cadastro-usuarios
```

**2. Release**

Quando as funcionalidades da próxima versão estão integradas, criamos uma branch `release/` a partir da `develop`.

Ela é utilizada para realizar os ajustes finais, testes e preparação do lançamento.

Após a conclusão, suas alterações são integradas à `main` e também à `develop`.

**3. Hotfix**

Quando surge um problema urgente na versão em produção, criamos uma branch `hotfix/` a partir da `main`.

Depois de corrigir o problema, integramos a correção à `main` e à `develop`, garantindo que ela também esteja presente no desenvolvimento futuro.

### Representação simplificada

```text
main
  |
  |---------------------------|
  |                           |
release/1.0.0             hotfix/erro-login
  |                           |
  |                           |
  +----------> main <---------+
  |
  v
develop
  |
  +---- feature/cadastro
  |
  +---- feature/login
```

O Git Flow possui um fluxo mais estruturado, com branches específicas para desenvolvimento, preparação de versões e correções urgentes.

## 💗 4. Conhecendo o GitHub Flow

O **GitHub Flow** é um modelo mais simples, baseado em uma branch principal e branches curtas para cada alteração.

O fluxo geralmente funciona assim:

1. A branch `main` permanece como referência principal do projeto.
2. Criamos uma branch para uma funcionalidade ou correção.
3. Desenvolvemos e registramos as alterações com commits.
4. Enviamos a branch para o repositório remoto.
5. Abrimos um Pull Request (PR).
6. A equipe revisa e aprova as alterações.
7. Realizamos o merge na `main`.

### Representação simplificada

```text
main
  |
  v
feature/nova-funcionalidade
  |
  v
Pull Request
  |
  v
Code Review
  |
  v
Merge na main
```

O GitHub Flow costuma ser adequado para equipes que trabalham com entregas frequentes e integração contínua.

## 🩷 5. Git Flow x GitHub Flow

Embora ambos organizem o desenvolvimento por meio de branches, possuem diferenças importantes.

| Característica                      | Git Flow              | GitHub Flow               |
| :---------------------------------- | :-------------------- | :------------------------ |
| Complexidade                        | Mais estruturado.     | Mais simples.             |
| Branch principal de desenvolvimento | `develop`.            | `main`.                   |
| Branches de funcionalidades         | Sim.                  | Sim.                      |
| Branches de release                 | Sim.                  | Não são obrigatórias.     |
| Pull Requests                       | Podem ser utilizados. | Parte central do fluxo.   |
| Ciclo de versões                    | Mais definido.        | Geralmente mais contínuo. |

### Quando utilizar cada modelo?

- **Git Flow:** projetos com ciclos de lançamento definidos e necessidade de manter linhas de desenvolvimento separadas.
- **GitHub Flow:** projetos com entregas frequentes, alterações menores e revisão por Pull Request.

Nenhum modelo é obrigatório para todos os projetos. As equipes podem adaptar suas estratégias conforme as necessidades.

## 💻 6. Praticando no terminal

Para compreender o funcionamento das branches, simulamos o desenvolvimento de uma funcionalidade utilizando o GitHub Flow.

### Criando uma branch

```powershell
git switch -c feature/cadastro-usuarios
```

### Criando um arquivo de exemplo

```powershell
"Cadastro de usuarios" | Out-File cadastro.txt
```

### Registrando a alteração

```powershell
git add cadastro.txt
git commit -m "feat: adiciona cadastro de usuarios"
```

### Conferindo as branches e o histórico

```powershell
git branch
git log --oneline --graph --all
```

### Integrando a funcionalidade

```powershell
git switch main
git merge feature/cadastro-usuarios
```

Nesse exercício, simulamos a integração local. Em um fluxo real de GitHub Flow, normalmente enviaríamos a branch ao repositório remoto e abriríamos um Pull Request antes do merge.

## 📝 7. Resumo da aula

- Estratégias de branching organizam o desenvolvimento colaborativo.
- `feature/` identifica novas funcionalidades.
- `bugfix/` identifica correções durante o desenvolvimento.
- `hotfix/` identifica correções urgentes em produção.
- Git Flow utiliza `main`, `develop`, `feature`, `release` e `hotfix`.
- GitHub Flow utiliza uma branch principal e branches curtas integradas por Pull Requests.
- No Git Flow, funcionalidades são integradas inicialmente à `develop`.
- A escolha da estratégia depende das necessidades e do fluxo de trabalho do projeto.

---
