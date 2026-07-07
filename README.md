# Aula: Colaboração em Projetos no GitHub (Fluxo 100% Web)

**Cenário:** Vocês formarão equipes para o trabalho final. Um aluno será o dono do repositório e os outros serão Colaboradores. Como não temos o Git instalado e configurado localmente com credenciais (chaves SSH ou tokens), utilizaremos o **GitHub.com** e o **GitHub.dev** (o editor web baseado em VS Code) para todo o fluxo de trabalho.

---

## 1. Configuração da Equipe: Adicionando Colaboradores
**O que é:** A funcionalidade de conceder permissão de leitura e escrita (Push) para outros usuários do GitHub em um repositório.
**Por que usar:** Por padrão, apenas o dono do repositório pode enviar alterações para ele. Os colaboradores precisam de acesso para criar branches e abrir Pull Requests.
**Quando usar:** No primeiro dia do projeto, antes de qualquer linha de código ser escrita.
**Como fazer:**
1. O Mantenedor cria o repositório no GitHub.com.
2. Acessa a aba **Settings** (Configurações) > **Collaborators** no menu lateral esquerdo.
3. Clica em **Add people**, busca pelo usuário do GitHub dos colegas e os convida.
4. Os colaboradores recebem uma notificação (por e-mail ou no sino do GitHub) e devem aceitar o convite.

📚 *Documentação:* [Inviting collaborators to a personal repository](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-access-to-your-personal-repositories/inviting-collaborators-to-a-personal-repository)

---

## 2. O Fluxo de Trabalho: Branches, GitHub.dev e Pull Requests

A regra de ouro da colaboração é: **Nunca trabalhe diretamente na branch `main`**.

### 2.1. Branches (Ramificações)
**O que é:** Uma cópia isolada do código em um determinado ponto no tempo.
**Por que usar:** Permite que múltiplas pessoas trabalhem em funcionalidades diferentes simultaneamente sem sobrescrever o código umas das outras ou quebrar a versão estável (`main`).
**Quando usar:** Sempre que for iniciar uma nova tarefa, feature ou correção de bug.
**Como fazer:**
*   **Via GitHub.com:** No canto superior esquerdo, clique no dropdown que diz `main`, digite o nome da nova branch (ex: `feature/login`) e clique em **Create branch**.
*   **Via GitHub.dev:** No canto inferior esquerdo, clique no nome da branch atual, digite o novo nome e selecione **Create new branch**.

📚 *Documentação:* [About branches](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches)

### 2.2. GitHub.dev (Editor Web) e Commits
**O que é:** O GitHub.dev é uma instância do VS Code que roda inteiramente no navegador. Um *Commit* é o ato de salvar um conjunto de alterações no histórico do repositório.
**Por que usar:** Permite editar múltiplos arquivos, usar a interface familiar do VS Code e salvar o trabalho na nuvem sem precisar clonar o repositório.
**Quando usar:** Durante o desenvolvimento diário da sua tarefa.
**Como fazer:**
1. Navegue até o repositório no GitHub.com e pressione a tecla `.` (ponto) ou troque `.com` por `.dev` na URL.
2. Edite os arquivos necessários.
3. Abra a aba **Source Control** (ícone de ramificação na barra lateral esquerda).
4. Escreva uma mensagem clara descrevendo o que foi feito (ex: "Adiciona validação de CPF no formulário").
5. Clique no botão **Commit & Push** (ou Commit, e depois Sync). Certifique-se de que você está commitando na sua *branch* e não na `main`.

📚 *Documentação:* [GitHub.dev web-based editor](https://docs.github.com/en/codespaces/the-githubdev-web-based-editor)

### 2.3. Pull Requests (PRs)
**O que é:** Um mecanismo para notificar a equipe sobre as alterações que você enviou (push) para uma branch, permitindo revisão de código e discussão antes de integrá-las à branch principal (`main`).
**Por que usar:** Garante a qualidade do código, compartilha conhecimento entre a equipe e previne que bugs cheguem à versão final.
**Quando usar:** Assim que sua feature estiver pronta e você quiser que ela faça parte do projeto principal.
**Como fazer:**
1. Após fazer o push da sua branch, o GitHub mostrará um banner amarelo no topo do repositório sugerindo **Compare & pull request**. (Ou vá na aba **Pull requests** > **New pull request**).
2. Certifique-se de que a base é `main` e a comparação é a sua `feature/login`.
3. Preencha o título e a descrição. 
4. Clique em **Create pull request**.
5. O Mantenedor (ou outro colaborador) revisa o código na aba **Files changed**, aprova, e clica em **Merge pull request**.

📚 *Documentação:* [About pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)

---

## 3. Gerenciamento de Tarefas: Issues
**O que é:** Ferramenta de rastreamento de ideias, bugs e tarefas.
**Por que usar:** Para organizar o que precisa ser feito e quem é o responsável, evitando sobreposição de trabalho.
**Quando usar:** No planejamento do projeto e sempre que um bug for descoberto.
**Como fazer:**
1. Vá na aba **Issues** > **New issue**.
2. Descreva a tarefa e use a barra lateral para atribuí-la (**Assignees**) a um colaborador específico.
3. **Dica de Ouro:** Ao abrir um Pull Request, use palavras-chave como `Fixes #4` ou `Closes #4` na descrição para que o GitHub feche a Issue automaticamente quando o PR for aceito e mesclado.

📚 *Documentação:* [About issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/about-issues)

---

## 4. Lidando com Conflitos de Merge (Merge Conflicts)
**O que é:** Um conflito ocorre quando duas branches modificam a mesma linha do mesmo arquivo (ou quando um arquivo é deletado em uma branch e modificado na outra), e o Git não sabe qual versão manter.
**Por que resolver:** O merge não pode ser concluído até que um humano decida qual código deve prevalecer.
**Quando usar:** Quando o GitHub exibir o aviso *"Can't automatically merge"* no seu Pull Request.
**Como fazer (Via Web):**
1. Na página do Pull Request, clique no botão **Resolve conflicts**.
2. O editor web abrirá os arquivos problemáticos com marcadores especiais:
   ```text
   <<<<<<< feature/login
   Código do Colaborador A
   =======
   Código da branch main (ou Colaborador B)
   >>>>>>> main
   ```
3. Apague os marcadores (`<<<`, `===`, `>>>`) e edite o texto para deixar apenas a versão correta e funcional.
4. Clique em **Mark as resolved** e depois em **Commit merge**.

📚 *Documentação:* [Resolving a merge conflict on GitHub](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/addressing-merge-conflicts/resolving-a-merge-conflict-on-github)

---

## 5. Limitações do Fluxo Web (GitHub.com / GitHub.dev) vs. CLI Local

Embora o fluxo 100% web seja viável para projetos de escopo pequeno/médio e focados em texto/código, a ausência do Git CLI (linha de comando) local e de um ambiente de execução impõe limitações técnicas que a indústria contorna usando ferramentas locais ou ambientes de nuvem mais robustos (como *GitHub Codespaces*):

1. **Ausência de Testes e Execução Local no GitHub.dev:** O GitHub.dev é apenas um editor de texto conectado ao sistema de arquivos do GitHub. Ele *não possui um terminal de execução* com Python instalado por padrão. Você não pode rodar `python main.py` ou `pytest` antes de commitar. Você está commitando "às cegas", confiando apenas na análise visual.
2. **Falta de Ferramentas Avançadas de Git:** A interface web esconde a complexidade do Git. Operações como `git rebase -i` (para limpar o histórico de commits), `git stash` (para guardar alterações temporárias), `git cherry-pick` ou `git bisect` não estão disponíveis de forma nativa e intuitiva na web.
3. **Gestão de Arquivos Binários e Pesados:** Fazer upload, download ou modificação de arquivos binários (imagens compiladas, datasets grandes, PDFs, binários de banco de dados) via interface web é lento, sujeito a *timeouts* e muitas vezes bloqueado pelos limites de tamanho de upload do navegador.
4. **Hooks de Pré-Commit:** Localmente, é comum configurar *hooks* que rodam linters (ex: `flake8`, `black`) e testes automaticamente antes de permitir um commit. No GitHub.dev, isso não ocorre nativamente, exigindo que a equipe dependa de *GitHub Actions* (CI/CD) para validar o código apenas *após* o push, o que torna o ciclo de feedback mais lento.
5. **Resolução de Conflitos Complexos:** O editor de conflitos web é funcional para conflitos simples de texto. Conflitos envolvendo renomeação de arquivos, movimentação de pastas inteiras ou binários frequentemente exigem a CLI local para serem resolvidos sem corromper o histórico.
6. **Assinatura de Commits (GPG):** A web não permite assinar criptograficamente commits com chaves GPG locais, um requisito em muitas empresas para garantir a autoria inquestionável do código.

**Conclusão Prática para o Trabalho Final:** O fluxo web exigirá **disciplina extra de testes manuais** (baixando o código em formato `.zip` ou usando um ambiente local separado apenas para rodar, sem necessariamente usar o Git nele) e **comunicação constante** (via Issues e comentários no PR) para evitar que dois alunos fiquem presos em conflitos complexos que a interface web não consiga resolver.


Abaixo está a expansão e o refinamento do material didático, abordando o fluxo híbrido proposto (Local + Web), a questão dos binários, o uso do `.gitignore` e as limitações de manipulação de histórico via interface web.

---

## 6. O Fluxo Híbrido: Testar Localmente e Commitar via Web

Como não temos o Git CLI configurado com credenciais (SSH/HTTPS) nas máquinas locais, uma alternativa comum é o **fluxo híbrido**: baixar o código, testar no VS Code local e enviar as alterações via GitHub.dev. 

### Como funciona na prática:
1. O aluno baixa o repositório (ou a branch específica) como um arquivo `.zip` através do botão **Code > Download ZIP** no GitHub.com.
2. Extrai o arquivo, cria o ambiente virtual (`python -m venv .venv`), instala as dependências e testa o código localmente.
3. Após confirmar que os testes passam, abre o **GitHub.dev** (tecla `.` no repositório).
4. Navega até a pasta correspondente e **arrasta e solta** os arquivos `.py` modificados do seu computador para o explorador de arquivos do GitHub.dev, substituindo os antigos.
5. Usa a aba de *Source Control* da web para escrever a mensagem e fazer o *Commit*.

### ⚠️ Riscos e Limitações Técnicas deste Fluxo
Embora funcione para ajustes pontuais, este método não é um fluxo Git real e apresenta riscos graves em colaboração:
*   **Perda do Grafo de Histórico:** O Git CLI local não está rastreando as mudanças. Você está essencialmente fazendo um *upload* de arquivos soltos. O Git no servidor registrará isso como uma alteração de arquivo, mas você perde a capacidade de fazer diffs estruturados locais antes do envio.
*   **O Perigo da Sobrescrita (Race Condition):** Se o seu colega der um `push` na mesma branch enquanto você estava testando localmente, o GitHub.dev não fará um *merge* automático. Ao arrastar seus arquivos e commitar, você poderá sobrescrever e destruir o trabalho do seu colega sem receber nenhum aviso de conflito.
*   **Criação de Arquivos Órfãos:** Se você renomeou um arquivo ou deletou uma pasta localmente, o GitHub.dev não saberá disso. O arquivo antigo continuará no repositório web, e você terá que lembrar de deletá-lo manualmente pela interface.

📚 *Documentação:* [Editing files in your repository](https://docs.github.com/en/repositories/working-with-files/managing-files/editing-files)

---

## 7. O Papel Crítico do `.gitignore` (e a Armadilha do Drag-and-Drop)

O arquivo `.gitignore` é um arquivo de texto simples que diz ao Git quais arquivos e pastas ele **não deve** rastrear ou enviar para o servidor. 

No nosso cenário (Python + VS Code), é obrigatório ignorar o ambiente virtual (`.venv`), arquivos de cache (`__pycache__`) e configurações locais do editor (`.vscode`).

### Como criar via Web:
1. No GitHub.com ou GitHub.dev, crie um novo arquivo na raiz do projeto chamado exatamente `.gitignore`.
2. Cole as regras de exclusão para Python.

**Exemplo de `.gitignore` para Python:**
```text
# Ambientes Virtuais
.venv/
venv/
env/

# Cache do Python
__pycache__/
*.py[cod]
*$py.class

# Configurações locais do VS Code
.vscode/
.idea/

# Variáveis de ambiente locais
.env
```

### 🚨 A Armadilha do "Arrastar e Soltar"
O Git CLI local lê o `.gitignore` e impede fisicamente que você dê `git add .venv`. 
No entanto, **o navegador web não possui essa proteção nativa de sistema de arquivos**. Se você arrastar a pasta inteira do seu projeto local para a janela do GitHub.dev, o navegador pode tentar fazer o upload de todos os arquivos, incluindo a pasta `.venv` (que contém milhares de arquivos pequenos), o que travará o navegador, estourará o limite de arquivos do GitHub e poluirá o repositório.

**Regra de Ouro do Fluxo Híbrido:** Nunca arraste pastas inteiras. Arraste **apenas** os arquivos `.py` específicos que você modificou.

📚 *Documentação:* [Ignoring files](https://docs.github.com/en/get-started/getting-started-with-git/ignoring-files)

---

## 8. A Questão dos Arquivos Binários e Pesados

É um equívoco comum achar que o GitHub gratuito não aceita binários via CLI. A regra real é baseada em tamanho e tipo de repositório:

*   **Via Git CLI (Local):** O GitHub permite arquivos de até **100 MB** sem restrições. Arquivos entre 50 MB e 100 MB geram avisos, mas são aceitos. Para arquivos maiores que 100 MB (como datasets de Machine Learning, vídeos ou binários compilados), é obrigatório o uso do **Git LFS (Large File Storage)**, que possui cota gratuita de 1 GB de armazenamento e 1 GB de banda por mês.
*   **Via GitHub.com / GitHub.dev (Web):** A interface web bloqueia o upload de arquivos maiores que 25MB.

Portanto, para o trabalho final, o repositório deve conter **apenas código-fonte, arquivos de configuração (JSON/YAML) e textos (Markdown)**. Bancos de dados SQLite (`.db`), imagens pesadas ou modelos treinados não devem ser versionados no repositório principal.

📚 *Documentação:* [Working with large files](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)

---

## 9. O que a Web "Esconde": Manipulação Avançada de Histórico

A interface do GitHub.com e o GitHub.dev são projetados para o fluxo "feliz" (escrever código -> commitar -> abrir PR -> mergear). Eles escondem deliberadamente ferramentas de manipulação de histórico que são triviais na CLI, mas que se tornam necessárias quando erros acontecem.

Abaixo estão as operações que **não podem** ser feitas (ou são extremamente difíceis) via Web/GitHub.dev:

| Operação | O que faz (CLI) | Situação de Uso | Como contornar na Web |
| :--- | :--- | :--- | :--- |
| **Reverter Commit (`git revert`)** | Cria um *novo* commit que desfaz as alterações de um commit anterior, mantendo o histórico intacto. | Você commitou um bug na `main` ou na branch da feature e precisa desfazer sem apagar o histórico. | A Web só permite "Revert" em **Pull Requests já mergeados** (cria um PR inverso). Não há botão para reverter um commit solto em uma branch aberta. |
| **Resetar (`git reset`)** | Apaga commits do histórico local e/ou remoto, como se nunca tivessem existido. | Você commitou uma senha ou arquivo `.env` por engano no último commit e precisa "voltar no tempo" antes de dar push. | **Impossível via Web.** O commit ficará para sempre no histórico (e a senha exposta). Exige CLI ou recriar o repositório. |
| **Squash / Rebase Interativo** | Junta (esmaga) vários commits pequenos e mal escritos em um único commit limpo antes de abrir o PR. | Você fez 15 commits do tipo "arrumando erro", "teste", "agora vai". | O GitHub permite *Squash and Merge* **apenas no momento em que o PR é aceito** na `main`. Você não pode limpar o histórico da sua branch aberta via web. |
| **Stash (`git stash`)** | Guarda alterações temporárias sujas (não commitadas) para limpar a área de trabalho e trocar de branch. | Precisa parar o que está fazendo para consertar um bug urgente em outra branch. | **Inexistente na Web.** O GitHub.dev não tem área de *staging* ou *stash*. Se você trocar de branch com arquivos não commitados no editor web, ele pode forçar um commit ou perder as alterações. |
| **Cherry-pick** | Copia um commit específico de uma branch e o aplica em outra. | Você resolveu um bug na branch `dev` e precisa aplicar *apenas* aquela correção na `main` agora, sem levar as outras features. | **Impossível via Web.** Exige clonar o repositório, usar a CLI e dar push. |

### Conclusão para a Equipe
O fluxo 100% Web (ou Híbrido com Drag-and-Drop) exige **prevenção extrema**. Como vocês não terão a capacidade de "voltar atrás" ou "reescrever a história" facilmente via interface gráfica:
1. Pense duas vezes antes de clicar em *Commit*.
2. Nunca commite arquivos de configuração local ou credenciais.
3. Se um erro grave de histórico ocorrer (ex: subir a pasta `.venv` inteira ou uma senha), a equipe precisará recorrer a um aluno que tenha o Git CLI instalado e configurado para "limpar" o repositório remotamente usando `git push --force`.

10. O Kit de Sobrevivência: As "Superpoderes" do Git que a Web Esconde (Preparação para o Mercado)
Embora o fluxo 100% web funcione para o "caminho feliz" do nosso projeto, no mercado de trabalho, desenvolvedores passam boa parte do tempo consertando erros, mudando de contexto e limpando bagunças. As interfaces gráficas e a web tentam esconder a complexidade do Git para facilitar a vida do iniciante, mas saber usar o terminal (CLI) para essas "válvulas de escape" é o que separa um amador de um profissional. 
Aqui estão os 5 comandos que você precisa saber que existem, para quando você estiver no seu computador pessoal ou no seu primeiro emprego:
10.1. A Troca de Contexto de Emergência: git stash

    O Cenário WebDev: Você está no meio de uma rota complexa do Flask. O código está quebrado, o servidor nem sobe. O professor passa e diz: "Me mostra como está o frontend agora". Você não pode commitar código quebrado na branch, mas não pode perder o que escreveu.
    A Limitação da Web: O GitHub.dev não tem um botão de "Stash" acessível. Se você trocar de branch com alterações não salvas no editor web, ele pode te forçar a commitar ou perder o trabalho.
    A Solução CLI: 
        git stash (Empurra a bagunça para baixo do tapete, deixando a branch limpa).
        Você mostra o frontend limpo para o professor.
        git stash pop (Traz a bagunça de volta exatamente como estava).
    Por que o mercado cobra: Em times ágeis, você troca de tarefa várias vezes ao dia. O stash evita que você polua o histórico do repositório com commits do tipo "WIP: tentando fazer essa droga funcionar".

10.2. A Máquina do Tempo Segura: git commit --amend

    O Cenário WebDev: Você fez um commit lindo: "Adiciona endpoint de login". Dois segundos depois, percebe que esqueceu de linkar o CSS no HTML ou esqueceu de subir o arquivo .env.example.
    A Limitação da Web: A web trata o commit como algo imutável. Você seria forçado a fazer um segundo commit feio: "Oops, esqueci o CSS". Isso polui o histórico do Pull Request e irrita quem vai revisar seu código.
    A Solução CLI: git add style.css seguido de git commit --amend --no-edit. Isso injeta o CSS no commit anterior como se ele estivesse lá desde o começo.
    Por que o mercado cobra: Históricos limpos são essenciais para Code Reviews profissionais. O mercado espera que você saiba "reescrever" seus commits locais antes de enviá-los para o servidor.

10.3. O Desfazer Inteligente: git reset vs git revert

    O Cenário WebDev: Um colega mergeou uma branch que destruiu os modelos do seu banco de dados Flask e você precisa voltar atrás.
    A Limitação da Web: A web tem um botão "Revert" apenas para Pull Requests já mergeados. Se você fez um commit ruim na sua branch aberta e deu push, a web não te deixa "desfazer" de forma limpa.
    A Solução CLI (Os 3 Níveis de Segurança):
        git reset --soft HEAD~1: O botão "Volte atrás, mas mantenha meu código na tela" (Move o histórico, mas deixa os arquivos prontos para um novo commit).
        git reset --hard HEAD~1: O botão "Detonar tudo". Apaga o commit E o código. (Aprenda a ter medo e respeito por ele).
        git revert <hash>: O "Desfazer Seguro". Cria um novo commit que faz exatamente o oposto do commit ruim.
    Por que o mercado cobra: Entender a diferença entre reescrever a história local (reset) e criar um novo histórico seguro para o time (revert) é pergunta clássica de entrevista técnica.

10.4. A Visão de Raio-X: git log --graph

    O Cenário WebDev: Você criou uma branch, fez 3 commits, voltou para a main, fez 1 commit, e agora não entende por que o merge está dando conflito ou onde as branches estão de verdade.
    A Limitação da Web: O GitHub.com mostra uma lista plana (flat list) de commits. O cérebro humano não consegue visualizar o "Grafo" (as linhas se dividindo e se juntando) apenas lendo uma lista vertical.
    A Solução CLI: Criar um atalho (alias) no seu computador pessoal: git config --global alias.lg "log --graph --oneline --all --decorate". Rodar git lg desenha uma árvore ASCII no terminal.
    Por que o mercado cobra: É o momento "Aha!". Quando o aluno vê as linhas ASCII se cruzando, o conceito abstrato de branches finalmente "clica" no cérebro. É assim que desenvolvedores seniores navegam por repositórios gigantes.

10.5. O Botão de Pânico Absoluto: git reflog

    O Cenário WebDev: Você roda git reset --hard achando que era --soft. O terminal limpa a tela. Três horas de backend Flask sumiram. Você entra em pânico achando que perdeu tudo.
    A Limitação da Web: A web não expõe o reflog. Se você deletar uma branch por engano ou der um reset errado, a interface diz que o código se foi para sempre.
    A Solução CLI: O Git nunca apaga nada imediatamente; ele apenas perde o ponteiro. git reflog mostra cada movimento do ponteiro HEAD, até os "deletados". git reset --hard HEAD@{2} ressuscita o código de 2 passos atrás.
    Por que o mercado cobra: Ensinar o reflog transforma o Git de uma "caixa preta assustadora que come meu dever de casa" em um "sandbox seguro onde é impossível perder trabalho permanentemente". Isso dá confiança para o junior experimentar e errar.
