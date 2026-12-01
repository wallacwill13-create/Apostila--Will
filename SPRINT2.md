# Sprint 2 — Desenvolvimento, integração e revisão do website

**Curso:** Técnico em Informática para Internet — IFSP Câmpus Caraguatatuba  
**Componentes curriculares:** CARDEVS e CARPJI1  
**Público:** estudantes de 15 a 17 anos  
**Pontuação:** 100 pontos

## Objetivo da Sprint

Nesta sprint, a equipe dará continuidade ao website estático desenvolvido com HTML e CSS. O trabalho será organizado por Issues e branches, com commits frequentes, Pull Requests (PRs), revisão de código entre colegas e integração das alterações à branch principal (`main`).

Ao final, o grupo deverá ter um website integrado e funcional, com as contribuições registradas no GitHub e o acompanhamento da sprint atualizado no Ecad.

## Resultados esperados

- Organizar o trabalho da equipe por meio de Issues e do quadro do projeto.
- Atualizar a cópia local do repositório e manter a branch `main` sincronizada.
- Desenvolver uma parte do website em uma branch própria.
- Registrar o desenvolvimento com commits claros.
- Abrir um Pull Request e participar de uma revisão de código.
- Integrar as alterações, resolver eventuais conflitos e testar o website.
- Registrar as evidências solicitadas no Ecad.

---

## Atividade 1 — Sincronização, organização e Planning da Sprint 2

**Valor: 20 pontos**

Antes de iniciar o desenvolvimento, cada integrante deve atualizar o repositório local e organizar as tarefas.

### 1.1 Atualize a branch principal

Abra o terminal na pasta do projeto e execute:

```bash
git checkout main
git pull origin main
```

O primeiro comando muda para a branch `main`. O segundo baixa e integra as atualizações disponíveis no GitHub.

### 1.2 Organize as branches antigas

Verifique as branches do projeto. Exclua branches locais antigas somente quando as alterações já tiverem sido integradas e não houver trabalho pendente nelas.

Para listar as branches locais:

```bash
git branch
```

Para excluir uma branch local já integrada:

```bash
git branch -d nome-da-branch
```

Não utilize a exclusão forçada para apagar uma branch com trabalho não integrado. Em caso de dúvida, converse com a equipe antes de excluir.

### 1.3 Escolha e atualize sua Issue

- Acesse a aba **Issues** do repositório.
- Leia as tarefas disponíveis e escolha uma Issue que ainda não esteja atribuída a outra pessoa.
- Combine com a equipe para evitar que duas pessoas desenvolvam a mesma tarefa.
- Atribua a Issue a si mesmo, quando essa opção estiver disponível.
- Mova o cartão correspondente para **In Progress** no quadro do projeto.

**Evidência:** Issue identificada e cartão atualizado no quadro.

---

## Atividade 2 — Desenvolvimento modular e commits

**Valor: 30 pontos**

Cada integrante deverá desenvolver sua parte do website em uma branch própria, criada a partir da versão atualizada de `main`.

### 2.1 Crie sua branch

Primeiro, confirme que está na `main` atualizada. Depois, crie e acesse uma branch com um nome curto e descritivo:

```bash
git checkout main
git pull origin main
git checkout -b feature/nome-da-tarefa
```

Exemplos de nomes:

- `feature/menu-navegacao`
- `feature/pagina-contato`
- `feature/secao-sobre`

### 2.2 Desenvolva sua tarefa

- Consulte a descrição e os critérios de conclusão da Issue.
- Edite os arquivos HTML e CSS necessários.
- Mantenha a estrutura do projeto organizada.
- Utilize nomes de arquivos, classes e identificadores que sejam claros.
- Verifique se sua página ou componente funciona e mantém consistência visual com o restante do website.
- Combine com a equipe a integração de menus, links, estilos e demais elementos compartilhados.

### 2.3 Registre o desenvolvimento com commits

Faça pelo menos dois commits significativos, preferencialmente separando a estrutura HTML dos estilos CSS.

Exemplo:

```bash
git status
git add caminho/da-pagina.html
git commit -m "Adiciona estrutura HTML da página"

git add caminho/do-estilo.css
git commit -m "Adiciona estilos da página"
```

Os comandos `git status` e `git add` ajudam a conferir e selecionar os arquivos que serão registrados. Use mensagens que expliquem o que foi alterado.

### 2.4 Envie sua branch ao GitHub

```bash
git push -u origin nome-da-branch
```

Substitua `nome-da-branch` pelo nome real da sua branch.

**Evidências:** branch publicada no GitHub e histórico com pelo menos dois commits relacionados à tarefa.

---

## Atividade 3 — Pull Request e Code Review

**Valor: 30 pontos**

Quando a implementação estiver pronta para ser compartilhada, solicite sua integração à branch `main` por meio de um Pull Request.

### 3.1 Abra um Draft Pull Request

- Acesse o repositório no GitHub.
- Abra a aba **Pull requests** e clique em **New pull request**.
- Selecione `main` como branch de destino (*base*) e sua branch de trabalho como origem (*compare*).
- Crie o PR inicialmente como **Draft** enquanto ainda estiver trabalhando.

### 3.2 Preencha a descrição do PR

A descrição deve apresentar:

1. **Resumo:** o que foi desenvolvido.
2. **Alterações:** quais arquivos, páginas ou componentes foram modificados.
3. **Evidência visual:** inclua uma captura de tela do resultado no navegador.
4. **Issue relacionada:** utilize a palavra-chave `Closes #N`, substituindo `N` pelo número da Issue.

Exemplo de estrutura:

```text
## Resumo
Desenvolvimento da seção de contato do website.

## Alterações
- Criação da estrutura HTML.
- Aplicação dos estilos CSS.

## Evidência
[Insira uma captura de tela da página.]

Closes #N
```

### 3.3 Solicite a revisão

Quando a tarefa estiver pronta para avaliação, clique em **Ready for review**.

Combine com outro integrante para revisar seu PR. Cada estudante também deverá revisar o PR de um colega.

### 3.4 Faça o Code Review

Na aba **Files changed**:

- Leia as alterações com atenção.
- Verifique a organização e a clareza do HTML e do CSS.
- Observe possíveis problemas de navegação, apresentação ou funcionamento.
- Registre pelo menos um comentário construtivo, indicando algo que está adequado ou sugerindo uma melhoria específica.
- Responda aos comentários recebidos e faça os ajustes necessários.

Comentários devem ser respeitosos, objetivos e relacionados ao código. O objetivo é melhorar o projeto em conjunto.

**Evidências:** PR com descrição completa, captura de tela e vínculo com a Issue; revisão realizada em PR de colega, com pelo menos um comentário construtivo.

---

## Atividade 4 — Integração, verificação e registro no Ecad

**Valor: 20 pontos**

Depois da revisão e dos ajustes, a equipe deverá integrar as contribuições e verificar o funcionamento do website.

### 4.1 Atualize sua branch com a versão mais recente da main

Antes de concluir a integração, atualize a `main` local e incorpore essas alterações à sua branch de trabalho:

```bash
git checkout main
git pull origin main
git checkout feature/sua-branch
git merge main
```

Substitua `feature/sua-branch` pelo nome da sua branch.

Se houver conflitos:

1. Leia as indicações do Git para identificar os arquivos em conflito.
2. Abra os arquivos indicados e, com a equipe quando necessário, escolha como combinar as alterações.
3. Remova os marcadores de conflito e confira se o conteúdo final está correto.
4. Salve os arquivos e marque-os como resolvidos:

```bash
git add caminho/do/arquivo-resolvido
git commit -m "Resolve conflitos com a main"
```

5. Envie as atualizações:

```bash
git push
```

Não apague alterações de colegas sem conversar com a equipe. Se não souber como resolver um conflito, peça ajuda antes de continuar.

### 4.2 Teste e finalize o Pull Request

- Verifique novamente sua página ou componente no navegador.
- Teste links, menu, navegação e apresentação em conjunto com as demais partes do website.
- Confira se o PR está atualizado e se os comentários da revisão foram tratados.
- Solicite a aprovação conforme o fluxo combinado pela equipe.
- Após a aprovação, realize o merge do PR para `main`, conforme as permissões e orientações do projeto.
- Exclua a branch remota pelo GitHub somente depois de confirmar que o PR foi integrado.

### 4.3 Atualize a versão local de todos os integrantes

Depois da integração, cada integrante deve atualizar sua cópia local:

```bash
git checkout main
git pull origin main
```

Abra o website e faça uma verificação final. A equipe deve confirmar que as contribuições estão integradas e que o site continua funcionando.

### 4.4 Registre a entrega no Ecad

A pessoa responsável pela entrega da equipe deverá publicar no Ecad:

- O link do repositório GitHub.
- Uma captura de tela do quadro do projeto, mostrando o andamento das Issues.
- As evidências adicionais solicitadas pelo docente.

Todos os integrantes devem conferir se suas Issues, PRs e contribuições estão registrados corretamente.

**Evidências:** PR aprovado e integrado, website testado com a versão atualizada de `main`, link do repositório e captura do quadro publicados no Ecad.

---

## Rubrica de avaliação

| Critério | O que será observado | Pontuação |
|---|---|---:|
| Sincronização, organização e Planning | Atualização da `main`, organização segura das branches e escolha/atualização da Issue | 20 |
| Desenvolvimento modular e commits | Branch própria, implementação HTML/CSS e pelo menos dois commits significativos | 30 |
| Pull Request e Code Review | PR bem descrito, captura de tela, Issue vinculada e revisão construtiva de colega | 30 |
| Integração, verificação e Ecad | Atualização e integração das branches, testes, merge e registro das evidências | 20 |
| **Total** | | **100** |

## Checklist de entrega da equipe

- [ ] Todos atualizaram a branch `main` local.
- [ ] As Issues foram distribuídas sem duplicidade e atualizadas no quadro.
- [ ] Cada integrante desenvolveu sua tarefa em uma branch própria.
- [ ] Cada integrante realizou pelo menos dois commits significativos.
- [ ] As branches foram enviadas ao GitHub.
- [ ] Os Pull Requests apresentam resumo, captura de tela e referência à Issue.
- [ ] Cada estudante participou de pelo menos uma revisão de código.
- [ ] Os comentários de revisão foram considerados e tratados.
- [ ] As alterações foram integradas à `main` após aprovação.
- [ ] Todos atualizaram a `main` local e testaram o website.
- [ ] O link do repositório e a captura do quadro foram publicados no Ecad.

## Reflexão individual

Ao concluir a Sprint 2, responda:

1. Qual foi sua contribuição para o website nesta sprint?
2. Como a utilização de branches, commits e Pull Requests ajudou a organizar o trabalho?
3. Que melhoria ou aprendizado surgiu durante o Code Review?
4. Qual dificuldade técnica você encontrou e como buscou resolvê-la?
5. O que sua equipe pode melhorar na próxima sprint?
