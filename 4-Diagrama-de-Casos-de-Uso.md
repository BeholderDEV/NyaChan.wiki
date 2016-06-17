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
* Sistema apresenta um _modal_ para o usuário com os seguintes campos: Subject; Comment; área para _upload_ de arquivos; seleção de _tags_; e validação de _captcha_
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


![](https://github.com/BeholderDEV/nya-chan/blob/master/img/casoDeUso.png?raw=true) 