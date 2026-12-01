# Aula 01 — Conventional Commits 🎀

> 🌷 Aprendendo a padronizar mensagens de commit para manter o histórico de alterações organizado, claro e compreensível.

---

## 🩷 1. O que são Conventional Commits?

**Conventional Commits** é uma convenção para escrever mensagens de commit de maneira padronizada.

O objetivo é facilitar a identificação das alterações realizadas em um projeto, permitindo que desenvolvedores compreendam o histórico sem precisar analisar cada modificação individualmente.

Essa padronização também facilita a automação de tarefas, como geração de changelogs e gerenciamento de versões.

## 🧩 2. Estrutura de uma mensagem

A estrutura básica é:

```text
tipo(escopo): descrição
```

Cada parte possui uma finalidade:

| Elemento | Função |
| :--- | :--- |
| `tipo` | Identifica a natureza da alteração. |
| `escopo` | Indica a parte do projeto modificada. É opcional. |
| `descrição` | Resume o que foi realizado. |

**Exemplo:**

```text
feat(login): adiciona autenticação de usuários
```

Nesse exemplo:

- `feat`: indica uma nova funcionalidade;
- `login`: identifica a área modificada;
- `adiciona autenticação de usuários`: descreve a alteração.

## 🌸 3. Principais tipos de commit

| Tipo | Quando utilizar |
| :--- | :--- |
| `feat` | Adição de uma nova funcionalidade. |
| `fix` | Correção de um erro. |
| `docs` | Alterações na documentação. |
| `style` | Alterações de formatação que não modificam a lógica. |
| `refactor` | Reestruturação do código sem alterar seu comportamento. |
| `test` | Criação ou alteração de testes. |
| `chore` | Tarefas gerais de manutenção. |
| `perf` | Melhorias de desempenho. |
| `build` | Alterações no sistema de build ou nas dependências. |
| `ci` | Alterações nos processos de integração contínua. |

### Exemplos práticos

```text
feat: adiciona cadastro de usuários
fix: corrige validação de senha
docs: atualiza README
refactor: simplifica função de cadastro
test: adiciona testes de autenticação
ci: cria workflow para execução de testes
```

**Atenção:** `test` e `ci` não são a mesma coisa.

- `test`: refere-se aos próprios testes do projeto.
- `ci`: refere-se à configuração de processos automatizados, como workflows do GitHub Actions.

## 🩷 4. Utilizando o escopo

O escopo é opcional e indica qual parte do projeto foi modificada.

Compare:

```text
feat: adiciona autenticação
```

```text
feat(login): adiciona autenticação
```

Ambas as mensagens são válidas. A segunda apenas fornece mais contexto.

Outros exemplos:

```text
docs(readme): atualiza instruções de instalação
fix(api): corrige resposta de erro
test(usuario): adiciona testes de cadastro
```

## 📝 5. Corpo e rodapé da mensagem

Além do cabeçalho, uma mensagem de commit pode conter um corpo e um rodapé.

### Cabeçalho

Apresenta o tipo, o escopo opcional e uma descrição breve.

### Corpo (Body)

Explica com mais detalhes o que foi alterado e, quando necessário, por que a mudança foi realizada.

### Rodapé (Footer)

Pode apresentar informações adicionais, como referências a issues e alterações incompatíveis com versões anteriores.

**Exemplo completo:**

```text
feat(login): adiciona autenticação de usuários

Implementa autenticação utilizando email e senha.
Adiciona validação dos campos antes do envio.

Closes #12
```

As três partes não precisam estar presentes em todos os commits. Para alterações simples, o cabeçalho geralmente é suficiente.

## ⚠️ 6. Breaking Changes

Uma **Breaking Change** é uma alteração que quebra a compatibilidade com versões anteriores do projeto.

Podemos indicar esse tipo de mudança utilizando `!` após o tipo ou o escopo:

```text
feat(api)!: altera formato da resposta
```

Também podemos detalhar a alteração no rodapé:

```text
feat(api): altera formato da resposta

BREAKING CHANGE: o campo "nome" foi substituído por "name".
```

Esse aviso é importante porque outras partes do sistema podem depender do comportamento anterior.

## 🔢 7. Relação com Versionamento Semântico (SemVer)

Os Conventional Commits podem ser utilizados para auxiliar no gerenciamento de versões.

O Versionamento Semântico utiliza três números:

```text
MAJOR.MINOR.PATCH
```

| Tipo de alteração | Atualização de versão |
| :--- | :--- |
| `fix` | PATCH — correção de erros. |
| `feat` | MINOR — adição de funcionalidades compatíveis. |
| `BREAKING CHANGE` | MAJOR — alteração incompatível. |

Essa relação é uma convenção frequentemente utilizada por ferramentas de versionamento automático.

## 💻 8. Utilizando Conventional Commits no terminal

Para criar um commit seguindo o padrão, utilizamos normalmente:

```powershell
git add .
git commit -m "docs: adiciona resumo sobre conventional commits"
```

Também podemos incluir o corpo da mensagem utilizando outro parâmetro `-m`:

```powershell
git commit -m "feat(login): adiciona autenticação" -m "Implementa autenticação utilizando email e senha."
```

O primeiro `-m` define o cabeçalho e o segundo define o corpo.

## 🌷 9. Boas práticas

- Seja objetiva e descreva claramente a alteração.
- Utilize o tipo adequado para cada situação.
- Prefira descrições no imperativo, como `adiciona`, `corrige` e `remove`.
- Evite mensagens genéricas, como `alterações` ou `atualização`.
- Utilize o escopo quando ele ajudar a identificar a área modificada.
- Mantenha o mesmo padrão em todo o projeto.

## 📝 10. Resumo da aula

- Conventional Commits é uma convenção para padronizar mensagens.
- A estrutura básica é `tipo(escopo): descrição`.
- Os tipos identificam a natureza da alteração.
- O escopo indica a área modificada.
- O corpo fornece detalhes adicionais.
- O rodapé pode registrar referências e Breaking Changes.
- `!` indica uma alteração incompatível.
- Conventional Commits pode auxiliar na automação do versionamento.

---
