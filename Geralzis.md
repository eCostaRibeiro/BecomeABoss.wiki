#geralzis
[curso de git da codecademy](https://www.codecademy.com/learn/learn-git)  
[tutorial/documentação do git pt-Br](https://git-scm.com/book/pt-br/v1/Primeiros-passos)

# Verbetes


* *repositório* - diretório superMegaBlaster que o serve pra rastrear os estados dos arquivos e sub-diretórios, criando assim a rastreabilidade para o controle de versões.

* *stagin area* - é onde os arquivos são adicionados como arquivos criados/modificados prontos para a confirmação [commit] de seus últimos estados estáveis

* *origin* - é o atalho referente ao repositório remoto

* *commit* - é a confirmação de operações realizadas em uma branch, é um snapshot do estado dos arquivos

* *branch* - é um fluxo/caminho para a realização das atividades

* *HEAD* - é um ponteiro para o último snapshot do projeto dentro de uma branch específica

* *SHA* - chave hash utilizada para identificar unicamente cada commit

***

# Comandos

### Config
* **git config --global user.name "user_name"** - *seta o nome do autor no sistema*
* **git config --global user.email email @ email.com** - *seta o email do autor no sistema*

### Workflow
* **git init** - *inicializa um novo repositório GIT*
* **git status** - *inspeciona os conteúdos do diretório local e da staging area*
* **git add** - *adiciona arquivos do diretório local para a staging area*
* **git diff** - *mostra a diferença entre arquivos seja no diretório local ou na staging area*
* **git commit** - *confirma uma alteração no(s) estado(s) de arquivo(s) e diretório(s) e "salvam" esse estado no repositório*
* **git log** - *exibe o histórico de commits realizados em uma branch*

### Backtrack
* **git checkout HEAD <file_name>** - *descarta alterações em um arquivo do diretório local*
* **git reset HEAD** - *descarta alterações na stagin area*
* **git reset SHA** - *descarta alterações de no log de commit*

### Branching
* **git checkout <branch_name>** - *troca o fluxo de trabalho para outro branch*
* **git branch** - *lista os branches no repositório*
* **git branch <branch_branch>** - *cria uma nova branch*
* **git branch -d <branch_name>** - *deleta uma branch*

### Collaborating
* **git clone <url_do_projeto.git>** - *clona um repositório remoto para um repositório local*
* **git remote -v** - *lista os endereços remotos do projeto Git*
* **git fetch** - *faz o download dos últimos arquivos de uma branch remota para uma branch local*
* **git merge <branch_name>** - *faz a fusão dos arquivos de uma branch alvo para a branch ativa*
* **git push origin <branch_branch>** - *manda o ultimo commit do repositório local para o repositório remoto*

