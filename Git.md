# Git / Github

#geralzis
[curso de git da codecademy](https://www.codecademy.com/learn/learn-git)  
[tutorial/documentação do git pt-Br](https://git-scm.com/book/pt-br/v1/Primeiros-passos)

***

### Importância de usar o Git

Quando estamos trabalhando em coop a coisa que mais dá trabalho é em como manter todos os participantes do projeto com arquivos atualizados e, principalmente, em como manter o projeto funcionando mesmo com todos mexendo nele. As vezes acontencem problemas de arquivos duplicados, as vezes alguém faz porcaria e apaga o que não pode... ou ainda, apaga o que não precisa sem saber quem poderia precisar e muitas outras situações. Pra resolver esse tipo de coisa existe o Git.


##### Mas o git serve pra quê?
Na verdade o Git é um sistema de versionamento de arquivos, ou seja, ele serve para controlar as versões de um projeto como um todo. 
Sempre que colocamos um projeto dentro do monitoramento do Git, ele vai fazer uma espécie de virtualização desses arquivos. Para cada arquivo/diretório, o Git vai fazer um histórico que conterá o "estado" desses arquivos. E ainda vai permitir que você realize alterações nesses arquivos como se você estivesse usando apenas UMA instância do arquivo mas em vários ambientes. Pense que é como comer bolo de vó: toda vez que ela faz um bolo, ele vira uma instância da receita que só a vó sabe fazer, e essa instância pode ser comida tanto na casa da vó quanto na sua própria casa. Ou ainda, vc pode fazer uma marmita para comer um pedaço do bolo no trabalho, na academia... e quando o bolo acabar basta você voltar pra casa da vó e pegar outro bolo (afinal avós são notoriamente repositórios infinitos de bolos). O Git vai então nossa vó e vai nos servir os arquivos no estado (instância) que escolhermos e em cada lugar que clonarmos um repositório, teremos instâncias únicas dos arquivos, ou seja, trabalheremos sempre com UM MESMO arquivo.


##### Mas não dá pra resolver tudo usando um drive virtual?
Supostamente sim. Mas com certeza não de um jeito otimizado. E em especial, não com a liberdade que o Git te dá para manter os arquivos, ou seja, criar e editar os arquivos com tantas opções.  
Citei a cima algumas situações problemáticas que podem acontecer, mas o mais importante é que temos que ter mente que tudo pode dar errado, inclusive o drive pode deixar de funcionar (como no caso do [copy](http://www.copy.com)). Então é bom já começarmos a nos acostumar com a ideia de usar um repositório remoto para uma versão estável e trabalhar com os arquivos locamente onde vc "controla" o que acontece com eles. Mas com a segurança de que todos os participantes do projeto sempre terão TODAS as versões do projeto.


##### Tá mas e como o Git realmente funciona?
Ele realmente funciona bem! (o.O)  
Basicamente existem dois tipos de arquivos no Git os monitorados e os não monitorados.
* **arquivos não monitorados**  
*são os arquivos que não serão parte do projeto em sí, e sim arquivos de configuração local (coisas príprias do windows... temps e tals...). A forma mais segura de ignorar um arquivo é através de um arquivo de configuração do próprio Git chamdo ".gitignore". Nesse arquivo ficam contidos extensões e diretórios que serão ignorados pelo Git quando estivermos fazendo o versionamento do projeto.* [Exemplo](https://gist.github.com/BanksySan/8254dc2068658ef82389).

* **arquivos monitorados**  
*são arquivos que fazem parte do histórico que o Git salva do projeto. Esses arquivos podem estar em três estados:*
 + **Modificado**   
     *Estado onde encontram-se os arquivos novos (que não constem na lista dos ignorados) e os arquivos modificados localmente*
 + **preparados**   
     *São os arquivos que já estão prontos para a consolidação (commit) de sua versão estável*
 + **consolidados**   
     *Neste estado os arquivos já estão armazenados como versão final*

Então pra resumir o assunto de um modo geral o workflow nada mais é que:
      ![](https://git-scm.com/figures/18333fig0106-tn.png)

