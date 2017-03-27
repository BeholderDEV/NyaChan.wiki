## 3.1 Requisitos Funcionais
 1. O _software_ deve dividir e exibir as _threads_ de acordo com suas _tags_, sendo que cada _tag_ contará com um subdomínio do site
 2. O _software_ deve exibir as _threads_ de uma _tag_ nos formatos, lista (uma _thread_ abaixo da outra) e catálogo (lado a lado), no qual o usuário poderá acessar a _thread_
 3. O _software_ deve criar uma página para cada _thread_, com seus dados (imagens e comentários) linearmente
 4. O _software_ deve contar com um sistema de busca e filtragem entre as _threads_ de cada _tag_
 5. O _software_ deve permitir o cadastro de usuário
 6. O _software_ deve permitir ao usuário cadastrado, criar uma página de perfil com suas últimas interações no site (_threads_ criadas e comentadas)
 7. O _software_ deve permitir ao usuário postar _threads_ definindo sua(s) _tag(s)_ (**obrigatório**) e [arquivo(s)](https://github.com/BeholderDEV/nya-chan/wiki/Ap%C3%AAndice#gloss%C3%A1rio) (**opcional**) inicial(is)
 8. O _software_ deve permitir o _download_ de todas os arquivos anexados ao comentário de um usuário
 9. O _software_ deve permitir ao usuário fazer comentários com texto e/ou arquivos relacionados a uma _thread_
 10. O _software_ deve conter "comandos" que quando digitados em um comentário, realizam ações sobre o texto (_spoiler_ e citação)
 11. O _software_ deve permitir citar outros comentários a partir de um identificador único (visível) de cada comentário
 12. O _software_ deve permitir ao usuário marcar uma parte do comentário ou imagem como _spoiler_, escondendo-a, e para visualizar o conteúdo é necessário ao leitor efetuar determinada ação com o mouse
 13. O _software_ deve permitir marcar parte de um comentário como citação
 14. O _software_ deve permitir ao usuário cadastrado receber notificações das _threads_ marcadas
 15. O _software_ deve permitir ao usuário modificar o tema do site
 16. O _software_ deve permitir a distinção entre usuários e usuários com poderes de administrador
 18. O _software_ deve ser capaz de interpretar a linguagem Markdown dentro de comentários de usuários
 19. O _software_ deve permitir a criação de enquetes no momento de criação de _threads_.
 20. O _software_ deve contar com um sistema de denúncia nos comentários, no qual o usuário poderá denunciar o comentário para que os administradores possam tomar providências
 21. O _software_ deve permitir ao administrador deletar postagens e _threads_
 22. O _software_ deve permitir ao administrador banir usuários
 23. O _software_ deve permitir ao administrador alterar _tags_
 24. O _software_ deve arquivar _threads_ que atingiram o limite ou foi sobreposta por novas threads
 25. O _software_ deve deletar _threads_ arquivadas que atingiram o limite de tempo de 2 semanas


## 3.2 Requisitos Não Funcionais
### Implementação
 1. O _software_ deve executar nos navegadores Chrome(30), Firefox(25), Opera(12)
 2. O _software_ deve ser desenvolvido com arquitetura em camadas (MVC)
 3. O _software_ deve ser desenvolvido utilizando somente com tecnologia _Open Source_ 
 4. O _software_ deve ter seu CSS desenvolvido utilizando o _framework_ __Bootstrap__ como base
 5. O _software_ deve ter seu banco de dados gerenciado pelo __MongoDB__
 6. O _software_ deve ter seu servidor implementado utilizando __Node.js__
 7. O _software_ deve ter sua interface implementada utilizando __AngularJS__

### Usabilidade
 1. O _software_ deve conter atalhos de teclado para as ações de usuário conforme a [tabela](https://github.com/BeholderDEV/nya-chan/wiki/Ap%C3%AAndice#tabela-de-atalhos)
 2. O _software_ deve permitir a navegação entre as _threads_ a partir da pagina de uma _thread_ através do uso de um atalho ou ao clicar no botão existente na página que realiza a troca de threads
 3. O _software_ deve colorir citações em comentários

### Segurança
 1. O _software_ deve armazenar as senhas dos usuários cadastrados, de maneira criptografada utilizando o padrão __SHA2__
 2. O _software_ deve validar as postagens dos usuários através do __reCAPTCHA__

## 3.3 Regras de Negócios
 1. O _software_ não deve permitir postagens em _threads_ fechadas
 2. O _software_ deve garantir que o usuário marque ao menos uma _tag_ ao abrir uma _thread_
 3. O _software_ não deve permitir que usuários banidos façam postagens
 4. O _software_ apenas deve permitir postagens do mesmo usuário a cada 30 segundos
 5. O usuário pode utilizar sua identificação ou postar anonimamente
 6. O _software_ deve permitir que cada _thread_ tenha exclusivamente apenas uma enquete, ao qual ficará junta a sua postagem inicial
