![](https://github.com/BeholderDEV/nya-chan/blob/master/img/casoDeUso.png?raw=true) 

## UC.01 - Navegar Pelas Boards
### Cenário Principal
1. Sistemas apresenta as _threads_ em destaque e as _tags_ disponíveis
* Usuário escolhe uma _tag_ e acessa a sua respectiva _board_
* Sistema exibe as _threads_ disponíveis da _board_
* Usuário escolhe uma _thread_ da _board_
* Sistema exibe os _posts_ da _thread_

### Cenário Alternativo
* No passo 2, o usuário pode escolher uma _thread_ em destaque e ir para o passo 5

## UC.02 - Criar _Thread_
### Cenário Principal
1. Usuário seleciona o botão __New Thread__ existente no cabeçalho do sistema
* Sistema apresenta uma _modal_ para o usuário com os seguintes campos: Subject; Comment; área para _upload_ de arquivos; seleção de _tags_; e validação de _captcha_
* Usuário obrigatoriamente preenche as _tags_, o _captcha_ e realiza o _upload_ de um arquivo ou o preenchimento de um dos campos de texto (Subject, Comment)
* Usuário seleciona o botão __Post__
* Sistema adiciona a _thread_ criada ao grupo de _threads_ ativas nas _tags_ selecionadas

### Cenário Alternativo
* No passo 3 ou 4, o usuário seleciona o botão __Close__ ou aberta fora do modal, o que faz com que o sistema feche o _modal_ sem realizar a criação da _thread_

### Cenário de Exceção
* No passo 4, o usuário seleciona o botão __Post__ sem ter preenchido corretamente algum dos campos obrigatórios. O sistema exibe um alerta nos campos que não foram preenchidos corretamente

## UC.03 - Responder Thread
### Cenário Principal
1. Usuário seleciona o botão __Responder Thread__ existente no cabeçalho do sistema ou no post inicial da _thread_
* Sistema exibe um _modal_ para o usuário com os seguintes campos: Name; Comment; área para _upload_ de arquivos; e validação de _captcha_
* Usuário obrigatoriamente preenche o _captcha_ e realiza o _upload_ de um arquivo ou o preenchimento do campo Comment
* Usuário seleciona o botão __Post__
* Sistema adiciona o novo comentário à _thread_

### Cenário Alternativo
* No passo 1, o usuário seleciona diretamente o id de um comentário existente, passando para o passo 2 com o id do comentário selecionado já preenchido dentro do campo Comment do modal

### Cenário de Exceção
* No passo 4, o usuário seleciona o botão __Post__ sem ter preenchido corretamente algum dos campos obrigatórios. O sistema exibe um alerta nos campos que não foram preenchidos corretamente

## UC.04 - Baixar Arquivos de uma _Thread_
### Cenário Principal
1. Usuário sobrepõe o ponteiro do mouse sob o arquivo que deseja baixar
* Sistema exibe um ícone de _download_ no canto inferior direito do arquivo
* Usuário clica no ícone
* Sistema envia o arquivo no formato original caso seja um arquivo, ou em formato __.zip__ caso seja um lote de arquivos 

### Cenário de Exceção
* No passo 4, o sistema envia uma mensagem de erro caso o arquivo já tenha sido deletado

## UC.05 - Alterar CSS
### Cenário Principal
1. Usuário seleciona o botão __Opções__ no cabeçalho do sistema ou o ícone __Alterar CSS__ existente no perfil de usuário
* Sistema exibe um modal com campo de texto para inserir o código CSS
* Usuário preenche o campo
* Usuário seleciona o botão __Save__
* Sistema adiciona o CSS inserido às páginas do sistema

### Cenário Alternativo
* No passo 3 ou 4, o usuário seleciona o botão __Close__ ou aberta fora do modal, o que faz com que o sistema feche o _modal_ sem realizar a criação da _thread_

## UC.06 - Denunciar Postagens
### Cenário Principal
1. Usuário seleciona o ícone ao lado do id do _post_
* Sistema exibe um modal com campo de _captcha_
* Usuário soluciona o _captcha_
* Usuário seleciona o botão __Report__
* Sistema notifica os administradores e salva a denúncia na lista de denúncias
 
### Cenário Alternativo
* No passo 3 ou 4, o usuário seleciona o botão __Close__ ou aberta fora do modal, o que faz com que o sistema feche o _modal_ sem realizar a criação da _thread_

### Cenário de Exceção
* No passo 4, o usuário seleciona o botão __Report__ sem ter preenchido corretamente o _captcha_. O sistema exibe um alerta de erro

## UC.07 - Cadastrar
### Cenário Principal
1. Usuário seleciona o botão __Sign Up__ no cabeçalho do sistema
* Sistema exibe um _modal_ com os seguintes campos para serem preenchidos: Login, Password, e-mail e área para realizar o _upload_ de imagem de perfil
* Usuário preenche os campos e opcionalmente escolhe e realiza o _upload_ da imagem de perfil
* Usuário seleciona o botão __Enter__
* Sistema valida os campos preenchidos e efetua o cadastro

### Cenário Alternativo
* No passo 3 ou 4, o usuário seleciona o botão __Close__ ou aberta fora do modal, o que faz com que o sistema feche o _modal_ sem realizar o cadastro de usuário

### Cenário de Exceção
* No passo 4, o usuário seleciona o botão __Enter__ sem ter preenchido corretamente os campos. O sistema exibe um alerta de erro

## UC.08 - Alterar Configurações 

__(Mais opções de configurações precisam ser elaboradas)__

### Cenário Principal
1. Usuário cadastrado clica em seu nome de usuário no cabeçalho do sistema para acessar seu perfil
* Sistema exibe a pagina de perfil
* Usuário aperta o ícone de alteração de configurações
* Sistema exibe uma tela para alteração de configurações, incluindo alteração de senha e nome de usuário.
* Usuário preenche os campos que deseja alterar
* Usuário clica no botão __alterar__
* Sistema valida as alterações realizadas

### Cenário de Exceção
* No passo 6, o usuário cadastrado seleciona o botão __Alterar__ sem ter preenchido corretamente os campos. O sistema exibe um alerta de erro

## UC.09 - Marcar _Threads_ para Visualização
### Cenário Principal
1. Usuário cadastrado localiza a _thread_ que deseja marcar
* Usuário cadastrado aperta no ícone de __Marcar para Visualização__ na postagem inicial da _thread_
* Sistema adiciona a _thread_ na lista de _threads_ visualizadas do usuário cadastrado

### Cenário Alternativo
1. Usuário cria uma _thread
* Sistema adiciona a _thread_ na lista de _threads_ visualizadas do usuário cadastrado

## UC.10 - Gerenciar Notificações
### Cenário Principal
1. Usuário cadastrado clica em seu nome de usuário no cabeçalho do sistema para acessar seu perfil
* Sistema exibe a pagina de perfil
* Usuário cadastrado seleciona o ícone __Gerenciar Notificações__
* Sistema exibe uma tela com opções de retirar _threads_ marcadas de sua lista ou apenas silenciar o envio de notificações de determinada _thread_
* Usuário cadastrado seleciona a _thread_ da lista e a opção que deseja efetuar
* Sistema salva a alteração realizada

## UC.11 - Receber Notificações
### Cenário Principal
1. Sistema verifica que uma das _threads_ na lista de _threads_ para visualização do usuário cadastrado recebeu uma nova postagem
* Sistema envia uma notificação para o cabeçalho do usuário cadastrado contendo a informação de qual _thread_ recebeu uma nova postagem, a hora da postagem e um link para a postagem na _thread_. 
* Usuário cadastrado verifica a notificação em seu cabeçalho, tendo a opção de deletar ou permitir que a notificação permaneça na lista de notificações

### Cenário Alternativo
* No passo 2, caso já exista uma notificação da mesma _thread_ na lista de notificações do usuário cadastrado, o sistema não envia a nova notificação

### Cenário de Exceção
* Após o passo 3, o usuário cadastrado que tentar acessar o link de uma postagem da notificação para uma _thread_ fechada que já foi deletada do sistema, receberá uma tela com mensagem de ___thread_ não existente__


## UC.12 - Deletar postagens
### Cenário Principal
1. Administrador localiza a _thread_ com as postagens que deseja deletar
* Administrador seleciona as postagens clicando no ícone __Select Post__
* Administrador aperta o botão __Delete Post__ localizado no rodapé da _thread_ 
* Sistema deleta as mensagens do servidor

### Cenário Alternativo
* No passo 2, o administrador seleciona a postagem inicial da _thread_, o que faz com que a _thread_ inteira seja deletada do servidor

## UC.13 - Banir Usuários
### Cenário Principal
1. Administrador localiza alguma postagem do usuário que deseja banir
* Administrador seleciona o ícone __Banir Usuário__ localizado no topo da postagem
* Sistema exibe uma tela para que seja selecionado o tempo de banimento
* Administrador escolhe dentro das seguintes opções: 1 dia; 1 semana; 1 ano; Eternamente 
* Administrador clica no botão __Confirm__
* Sistema bane o usuário pelo IP, inserindo-o na lista de IPs banidos e assim o impedindo de realizar novas postagens dentro do tempo de banimento
* Sistema exibe uma mensagem de banimento no topo da postagem que foi selecionada

### Cenário de Exceção
No passo 5, o administrador seleciona o botão __Confirm__ sem ter selecionado o tempo de banimento, o que faz com que o sistema envie uma mensagem de erro informando que o tempo precisa ser selecionado

## UC.14 - Gerenciar _Tags_
### Cenário Principal
1. Administrador localiza a _thread_ que deseja alterar as _tags_
* Administrador seleciona o ícone __Change Tags__ localizada na postagem inicial da _thread_
* Sistema exibe uma área ao lado da postagem com opções de _tags_ para selecionar
* Administrador seleciona as _tags_ que considera adequadas para a determinada _thread_
* Administrador seleciona o botão __Confim__
* Sistema altera as _tags_ da postagem inicial para as novas _tags_ escolhidas pelo administrador
