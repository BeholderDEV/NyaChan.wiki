## 2.1 Visão Geral
Com o objetivo de promover discussões em torno de assuntos específicos, surgiu o conceito de fóruns de internet, ou _messageboard_, ao qual através de divisões bem claras de temas visa dar acesso a seus usuários de um local para interações sociais em torno de gostos em comum. Como uma ramificação do conceito de fóruns, foram criados os chamados _imageboards_, os quais trazem como proposta uma maior ênfase de discussões em torno de imagens.

A maioria dos _imageboards_ tem sua estrutura, funcionalidades e _layout_ baseados no Futaba Channel (também conhecido como 2Chan), um _imageboard_ desenvolvido no Japão em 2001, ao qual preza pelo anonimato de seus usuários e possuí conteúdos fortemente divididos por categorias, altamente dinâmicos e de curta duração, sendo os conteúdos postados por usuários normalmente excluídos após um curto espaço de tempo conforme algumas regras impostas pelo _imageboard_. O 4Chan, um _imageboard_ popular e baseado no Futaba Channel, chega a ter cerca de 20 milhões de visitantes únicos por mês, de acordo com o criador do site, Christopher Poole.

Tendo em vista a popularidade e potencial dos _imageboards_, e que a maioria dos _imageboards_ mais populares ainda possuem um _layout_ e estilo fortemente similares ao Futaba Channel, torna-se viável o aprimoramento de tais conceitos em busca de uma abordagem mais moderna e que possa melhorar a usabilidade do usuário.

Este projeto tem como objetivo desenvolver um _imageboard_ que tenha como público-alvo tanto usuários inexperientes quanto experientes de _imageboards_ que desejam participar de discussões em torno de temas em comum em uma abordagem mais moderna do Futaba Channel. Os aprimoramentos propostos estão baseados primeiramente em mudanças do _layout_ e adição de novas funcionalidades tendo como foco um sistema de divisão de temas por _tags_, permitindo que as discussões possam ser categorizadas em mais do que um tema.

As mudanças propostas no _layout_ têm como objetivo proporcionar além da responsividade, uma usabilidade que preza pela utilização de princípios modernos de _web design_ que permitem uma maior interação entre o usuário e a interface do sistema.

A inclusão de contas para os usuários permitirá, além de portabilidade de configurações entre os ambientes nos quais os usuários acessarão o site, como a possibilidade de definir temas para a interface do site, a utilização de um sistema de notificações que tornará a utilização do sistema ainda mais dinâmica, tendo em vista a criação da possibilidade do usuário "acompanhar" o ciclo de vida de uma _thread_ automaticamente. Para os usuários não cadastrados, as funcionalidades implementadas adicionais são a possibilidade de criar _threads_ com mais de uma imagem, gerar álbuns que podem ser baixados em "lote" e alterar localmente o estilo da interface do sistema.

### Imagens
#### Futaba Channel
![](https://raw.githubusercontent.com/BeholderDEV/NyaChan/master/documentation/misc/futaba.PNG)

#### 4Chan
![](https://raw.githubusercontent.com/BeholderDEV/NyaChan/master/documentation/misc/4chan.PNG)

## 2.2 Stakeholders
* __Desenvolvedores__: Os criadores do projeto, que buscam um _imageboard_ com um _layout_ melhorado e funcionalidades novas em comparação aos existentes
* __Usuários__: Pessoas que querem participar, ler ou buscar imagens a cerca de discussões sobre temas específicos que se enquadrem dentro das [tags] (https://github.com/BeholderDEV/nya-chan/wiki/Ap%C3%AAndice#tags) de assuntos existentes

## 2.3 Usuários
__Público-alvo geral__: Pessoas que querem participar, ler ou buscar imagens a cerca de discussões sobre temas específicos que se enquadrem dentro das [tags] (https://github.com/BeholderDEV/nya-chan/wiki/Ap%C3%AAndice#tags) de assuntos existentes. Os usuário do site serão divididos em três grupos:

 * __Administrador__: Gerenciará o site com objetivo de mantê-lo em ordem e dentro das regras de uso estabelecidas
 * __Usuário anônimo__: Poderá postar threads e comentários sem restrições
 * __Usuário cadastrado__: Detém os mesmos privilégios do usuário anônimo, possuindo funcionalidades adicionais, tais como marcar _threads_ e comentários

## 2.4 Benefícios do produto
 * _Layout_ moderno e responsivo, evoluindo a concepção de _layout_ atual de _imageboards_
 * Sistema de _Tags_ para Facilitar o agrupamento de discussões em torno de determinados temas
 * Sistema de álbum e agrupamento de imagens, que permitirá a postagem de mais de uma foto por _thread_, sem poluir a pagina

## 2.5 Escopo do Produto
 * Seção com as principais abas ( _tags_ | assuntos ), ao qual serve como página inicial
 * Cada aba contará com uma página mostrando suas _threads_ ativas. As _threads_ podem ser vistas em modo catálogo, onde cada _thread_ ficará lado a lado mostrando apenas a primeira postagem de forma reduzida, ou linear, onde cada _thread_ será ordenada de maneira linear na vertical e dividida por páginas, mostrando a primeira postagem e os últimos cinco comentários.
 * Cada _Thread_ possui uma página onde o usuário poderá ver todos os comentários e discussões, assim como responder a _Thread_
 * Seção de cadastramento de usuários
 * Seção de configurações para usuários
 * Seção de gerenciamento do site para administradores

## 2.6 Limitações do produto
 * Limite de número de _threads_, tamanho de imagens e arquivos, além do número de usuários simultâneos na aplicação, visto o limite de armazenamento e memória do servidor que será utilizado
 * As _threads_ fechadas serão armazenadas por duas semanas, e depois deverão ser deletadas
 * O _software_ terá como principais navegadores suportados: Chrome(30), Firefox(25) e Opera(12)