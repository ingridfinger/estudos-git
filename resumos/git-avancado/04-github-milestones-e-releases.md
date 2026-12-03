# Aula 04 — GitHub Milestones e Releases 🎀

> 🌷 Aprendendo a organizar entregas, acompanhar o progresso de projetos e publicar versões utilizando os recursos do GitHub.

---

## 🩷 1. Introdução ao gerenciamento de versões

Durante o desenvolvimento de um projeto, é importante organizar as tarefas e acompanhar as alterações que fazem parte de cada entrega.

O GitHub oferece recursos que ajudam nesse processo, como **Milestones, Releases e Tags**.

Cada um possui uma finalidade:

- **Milestone:** agrupa Issues e Pull Requests relacionados a uma entrega ou objetivo.
- **Tag:** identifica um ponto específico do histórico do Git, geralmente associado a uma versão.
- **Release:** representa uma versão publicada do projeto, reunindo informações sobre as alterações realizadas.

Esses recursos podem ser utilizados em conjunto para organizar o desenvolvimento e o lançamento de novas versões.

## 🌸 2. GitHub Milestones

Um **Milestone** é utilizado para agrupar Issues e Pull Requests relacionados a um objetivo ou entrega específica.

Ele permite acompanhar o progresso das atividades necessárias para concluir uma versão ou etapa do projeto.

### Principais configurações

| Configuração | Função |
| :--- | :--- |
| `Title` | Define o nome do Milestone. |
| `Description` | Descreve o objetivo da entrega. |
| `Due date` | Define uma data prevista para conclusão. |

### Associando Issues e Pull Requests

Depois de criar um Milestone, podemos associar a ele as Issues e os Pull Requests que fazem parte daquela entrega.

O GitHub acompanha automaticamente o progresso conforme esses itens são concluídos ou permanecem abertos.

**Exemplo:**

Imagine que estamos desenvolvendo a versão `v1.0.0` de um sistema de cadastro.

Podemos criar um Milestone chamado `v1.0.0` e associar tarefas como:

- Criar a estrutura inicial do cadastro;
- Implementar o formulário;
- Validar os campos obrigatórios;
- Corrigir problemas encontrados durante os testes.

À medida que as Issues e os Pull Requests são fechados, o progresso do Milestone é atualizado.

### Encerrando um Milestone

Quando as atividades são concluídas, podemos fechar o Milestone.

É importante lembrar que fechar um Milestone não significa fechar automaticamente todas as Issues associadas a ele.

## 🩷 3. GitHub Releases

Uma **Release** representa uma versão do projeto que foi preparada para ser disponibilizada.

Ela reúne informações sobre a versão, suas alterações e, quando necessário, arquivos relacionados à distribuição.

Uma Release normalmente está associada a uma Tag do Git.

### Criando uma Release

Ao criar uma Release pelo GitHub, encontramos algumas configurações:

| Configuração | Função |
| :--- | :--- |
| `Choose a tag` | Seleciona ou cria a Tag associada à versão. |
| `Target` | Define o commit ou branch utilizado como referência. |
| `Release title` | Define o título da Release. |
| `Description` | Apresenta as alterações incluídas na versão. |
| `Attach binaries` | Permite anexar arquivos e artefatos da versão. |

### Tipos de publicação

O GitHub também permite trabalhar com diferentes estados de publicação:

- **Stable Release:** versão considerada estável.
- **Pre-release:** versão disponibilizada para testes antes da publicação estável.
- **Draft:** rascunho que ainda não foi publicado.

### Release Notes

As **Release Notes** são as notas que descrevem as alterações incluídas em uma versão.

Elas podem apresentar:

- Novas funcionalidades;
- Correções de erros;
- Melhorias de desempenho;
- Alterações incompatíveis com versões anteriores.

O GitHub também pode gerar notas automaticamente com base nas alterações entre versões, dependendo da configuração do repositório.

### Release x Tag

Embora estejam relacionadas, Tag e Release não são a mesma coisa.

| Tag | Release |
| :--- | :--- |
| Identifica um ponto do histórico do Git. | Representa uma versão publicada do projeto. |
| Está associada a um commit. | Pode estar associada a uma Tag. |
| É utilizada para marcar versões e outros pontos importantes. | Reúne informações, notas e arquivos da versão. |

## 🔢 4. Versionamento Semântico (SemVer)

O **Versionamento Semântico**, também conhecido como *Semantic Versioning* ou SemVer, é um padrão utilizado para organizar os números das versões de um projeto.

Sua estrutura é:

```text
MAJOR.MINOR.PATCH
```

Cada número representa um tipo de alteração.

| Componente | Quando incrementar |
| :--- | :--- |
| `MAJOR` | Quando ocorre uma alteração incompatível com versões anteriores. |
| `MINOR` | Quando uma nova funcionalidade compatível é adicionada. |
| `PATCH` | Quando uma correção compatível é realizada. |

### Exemplos práticos

Considere a versão:

```text
v2.3.4
```

- Uma alteração incompatível com versões anteriores pode gerar `v3.0.0`.
- Uma nova funcionalidade compatível pode gerar `v2.4.0`.
- Uma correção compatível pode gerar `v2.3.5`.

### Relação com Conventional Commits

Os Conventional Commits podem auxiliar na identificação do tipo de alteração realizada e no gerenciamento automático de versões.

| Tipo de commit | Incremento comum no SemVer |
| :--- | :--- |
| `fix` | PATCH |
| `feat` | MINOR |
| `BREAKING CHANGE` | MAJOR |

Essa relação é utilizada por ferramentas de versionamento automático, que interpretam as mensagens de commit para determinar o próximo número de versão.

## 🏷️ 5. Tags e publicação de versões

Uma **Tag** permite identificar um commit específico no histórico do Git.

Ela é muito utilizada para marcar versões importantes de um projeto.

Por exemplo, podemos criar uma Tag chamada `v1.0.0` para identificar o commit correspondente à primeira versão estável.

### Tipos de Tags

O Git possui dois tipos principais:

| Tipo | Característica |
| :--- | :--- |
| Lightweight | É uma referência simples para um commit. |
| Annotated | Armazena informações adicionais, como autor, data e mensagem. |

Para marcar versões de lançamento, é comum utilizar Tags anotadas (*Annotated Tags*), pois elas armazenam metadados sobre a publicação.

### Criando uma Tag anotada

```bash
git tag -a v1.0.0 -m "Primeira versão estável"
```

### Enviando a Tag para o GitHub

```bash
git push origin v1.0.0
```

Esse comando envia a Tag criada localmente para o repositório remoto.

Também é possível criar uma Tag diretamente pela interface do GitHub durante o processo de criação de uma Release.

### Publicando uma Release

Depois de criar e enviar a Tag, podemos acessar a área de Releases do repositório e criar uma nova publicação associada a ela.

Nesse processo, podemos informar:

- A Tag correspondente à versão;
- O título da Release;
- A descrição das alterações;
- Arquivos relacionados à distribuição, quando necessário.

O GitHub também disponibiliza arquivos compactados do código-fonte associados às Tags.

**Observação:** o GitHub não compila automaticamente qualquer projeto para gerar seus executáveis. Quando precisamos de artefatos de build, eles devem ser gerados por um processo de construção, que pode ser automatizado com ferramentas como GitHub Actions.

### 🌷 Fluxo de publicação

O processo pode ser representado assim:

```text
Milestone
    ↓
Issues e Pull Requests
    ↓
Conclusão das tarefas
    ↓
Tag no commit da versão
    ↓
Release no GitHub
    ↓
Notas e arquivos da publicação
```

## 💗 6. Boas práticas e revisão

Para manter o gerenciamento de versões organizado, algumas práticas são importantes:

- Planejar as entregas utilizando Milestones;
- Associar corretamente Issues e Pull Requests às entregas;
- Manter o histórico de commits organizado;
- Utilizar Conventional Commits;
- Seguir o padrão de versionamento semântico;
- Criar Tags para identificar versões importantes;
- Documentar as alterações nas Release Notes;
- Revisar as tarefas e os testes antes de publicar uma versão.

### Revisão dos conceitos

| Recurso | Principal finalidade |
| :--- | :--- |
| Milestone | Acompanhar o progresso de uma entrega. |
| Issue | Registrar tarefas, problemas e melhorias. |
| Pull Request | Propor e revisar alterações antes da integração. |
| Tag | Identificar um commit específico. |
| Release | Apresentar e publicar uma versão do projeto. |
| SemVer | Padronizar a numeração das versões. |
| Release Notes | Documentar as alterações de uma versão. |

## 📝 7. Resumo da aula

- Milestones permitem agrupar e acompanhar Issues e Pull Requests.
- Releases representam versões publicadas de um projeto.
- Tags identificam commits específicos no histórico do Git.
- Tags anotadas armazenam informações adicionais sobre a versão.
- SemVer utiliza a estrutura `MAJOR.MINOR.PATCH`.
- `MAJOR` representa alterações incompatíveis.
- `MINOR` representa novas funcionalidades compatíveis.
- `PATCH` representa correções compatíveis.
- Conventional Commits pode auxiliar na automação do versionamento.
- Release Notes documentam as alterações de cada publicação.

---
