> IMPORTANTE
> vamos manter o repositório organizado de tal forma não fazermos retrabalho
> aqui no GitHub tem uma seção de [issues](https://github.com/eCostaRibeiro/BecomeABoss/issues), então sempre que estivermos desenvolvendo alguma coisa, vamos criar um issue para informar ao time a sua atividade. Depois de terminada a atividade é só fechar a trilha do issue.  (=


# passo a passo

### 1. CONFIMAR EM QUE BRANCH O DIRETÓRIO ESTÁ  
   para isso é só abrir o bash na raiz do diretório e ver o nome entre parenteses  
   ![](https://github.com/eCostaRibeiro/BecomeABoss/blob/master/NAO%20META%20MAIS%20A%20MAO%20AQUI/imgWiki001.png)

### 2. ANTES DE COMEÇAR A TRABALHAR FAZER UM PULL  
   dentro do bash aplicar o comando `$ git pull origin`



### 3. TRABALHE NORMALMENTE COMO SE NÃO EXISTISSE O GIT  
   desenvolva os projetos locais (imagens/animações/músicas) fora do repositório Git



### 4. SALVAR AS ASSETS DENTRO DA PASTA  `../becomeABoss`
   mantenhamos apenas os arquivos de projeto do COnstruct2 e assets dentro do repositório Git



### 5. ADICIONAR AS ASSETS NA LISTA DE ARQUIVOS PARA A CONSOLIDAÇÃO  
   dentro do bash usar:  

* para adicionar um arquivo: `$ git add <nome_do_arquivo.extensao>`  
* adicionar vários arquivos: `$ git add --all`



### 6. CONSOLIDAR AS ALTERAÇÕES
  depois de adicionar os arquivos na lista de alterações, use faça a consolidação dessa lista  
  `$ git commit -m "mensagem fofa sempre entre aspas duplas"`


### 7. ENVIAR AS ALTERAÇÕES PARA O REPOSITORIO REMOTO
   depois de fazer o `git commit` fazer o push, ou seja, enviar as alterações para a nuvem  
   `$ git push origin`


### 8. AVISAR PELO WHATSAPP QUE JÁ TEM INTEGRAÇÃO
   todas as alterações serão disponibilizadas nas branches individuais, para isso é preciso avisar sempre que for feito um `git push`. Lembrando que não é preciso fazer o `git push` sempre, ele deve ser feito sempre que uma asset estiver pronta para ser colocada no projeto.


***

# observações 1

* antes de começar a fazer qualquer coisa, dê sempre um `git pull` no diretório para ver se tem alguma alteração nova  
* o único arquivo que será trabalhado em coop de verdade será o arquivo de projeto do construct2  
* lembre-se sempre de só dar o `git push` nos arquivos estáveis, ou seja, uma imagem/música que já esteja pronta pra uso, ou uma alteração de mecânica do personagem/inimigo sem bugs dentro do projeto Construct  
* ser feliz

***

# observações 2
Refiz toda a estrutura do diretório de arquivos, antes tínhamos um arquivo só, só que pra termos um workflow legal quebrei o projeto em vários arquivos então o diretório possui mais coisa dentro, mas continua tendo um arquivo principal, o `become a boss.caproj`.  
Então não alterou muita coisa na verdade, só que agora podemos mexer todos ao mesmo tempo no mesmo arquivo... (=