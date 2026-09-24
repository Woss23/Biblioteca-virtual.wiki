
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/098765f1-ed5f-4c7a-9fd7-6b580d39be6c" /># ## 

Especificação de Caso de Uso

Código / Nome do Caso de Uso: UC001 – Incluir / Digitalizar obra

Ator Principal: Bibliotecário

Resumo:
O bibliotecário precisa conseguir incluir uma nova obra na biblioteca digital, cadastrando suas informações e adicionando o arquivo digitalizado para disponibilizá-la aos usuários do sistema.

Pré-condições:
O bibliotecário deve estar cadastrado e possuir acesso autorizado ao sistema.

Pós-condições:
A obra é cadastrada e armazenada na biblioteca digital, ficando disponível para consulta e leitura pelos usuários.

Fluxo Principal (Bibliotecário – Sistema)

1. Bibliotecário: Acessa a funcionalidade de incluir/digitalizar obra.
2. Sistema: Exibe o formulário para cadastro da nova obra.
3. Bibliotecário: Informa os dados da obra, como título, autor, ano de publicação e categoria.
4. Bibliotecário: Adiciona o arquivo digitalizado da obra.
5. Sistema: Verifica os dados preenchidos e o arquivo enviado.
6. Bibliotecário: Confirma a inclusão da obra.
7. Sistema: Cadastra e armazena a obra na biblioteca digital.
8. Sistema: Informa que a obra foi incluída com sucesso.

Fluxo Alternativo – CA1: Corrigir dados da obra

1. Sistema: Identifica que algum dado obrigatório não foi preenchido corretamente.
2. Sistema: Informa ao bibliotecário quais dados precisam ser corrigidos.
3. Bibliotecário: Corrige ou completa as informações.
4. Sistema: Valida novamente os dados e continua o processo de inclusão.

Fluxo de Exceção – CE1: Falha no envio do arquivo

1. Sistema: Não consegue realizar o envio ou armazenamento do arquivo digitalizado.
2. Sistema: Informa ao bibliotecário que não foi possível incluir a obra.
3. Sistema: Solicita que o bibliotecário tente enviar o arquivo novamente.
4. O caso de uso é encerrado caso o problema continue.



Especificação de Caso de Uso:

Código / Nome do Caso de Uso: UC002 – Adicionar comentário

Ator Principal: Usuário

Resumo: O usuário precisa conseguir adicionar um comentário em uma obra disponível na Biblioteca Digital.

Pré-condições: O usuário deve estar acessando uma obra disponível no sistema.

Pós-condições: O comentário é registrado no sistema e fica associado à obra selecionada.

Fluxo Principal (Usuário – Sistema):

Usuário: Acessa uma obra na Biblioteca Digital.
Sistema: Exibe as informações da obra e os recursos disponíveis.
Usuário: Seleciona a opção de adicionar comentário.
Sistema: Exibe um campo para inserir o comentário.
Usuário: Digita o comentário desejado.
Usuário: Confirma o envio do comentário.
Sistema: Verifica se o comentário foi preenchido corretamente.
Sistema: Registra o comentário na obra.
Sistema: Exibe uma mensagem informando que o comentário foi adicionado com sucesso.

Fluxo Alternativo: Caso o usuário desista de adicionar o comentário antes de enviá-lo, ele seleciona a opção de cancelar. O sistema descarta o comentário digitado e retorna para a página da obra.

Fluxo de Exceção: Caso o usuário tente enviar o comentário sem preencher o campo, o sistema informa que é necessário escrever um comentário antes de continuar.




Especificação de Caso de Uso

Código / Nome do Caso de Uso: UC003 – Salvar livro

Ator Principal: Usuário

Resumo:
O usuário precisa conseguir salvar uma obra em sua biblioteca pessoal, permitindo que o livro seja facilmente encontrado e acessado posteriormente.

Pré-condições:
O usuário deve estar cadastrado e possuir acesso ao sistema. A obra deve estar disponível na biblioteca digital.

Pós-condições:
A obra é adicionada à biblioteca pessoal do usuário, ficando disponível para acesso posterior.

Fluxo Principal (Usuário – Sistema)

1. Usuário: Acessa a Biblioteca Digital.
2. Usuário: Consulta e seleciona a obra que deseja salvar.
3. Sistema: Exibe as informações da obra e a opção de salvá-la.
4. Usuário: Seleciona a opção “Salvar livro”.
5. Sistema: Verifica se o usuário possui acesso ao sistema e se a obra está disponível.
6. Sistema: Verifica se a obra ainda não está salva na biblioteca pessoal do usuário.
7. Sistema: Adiciona a obra à biblioteca pessoal do usuário.
8. Sistema: Informa que o livro foi salvo com sucesso.

Fluxo Alternativo – CA1: Livro já salvo

1. Sistema: Identifica que a obra já está salva na biblioteca pessoal do usuário.
2. Sistema: Informa ao usuário que o livro já foi salvo anteriormente.
3. O caso de uso é encerrado.

Fluxo de Exceção – CE1: Falha ao salvar o livro

1. Sistema: Não consegue realizar o armazenamento da obra na biblioteca pessoal do usuário.
2. Sistema: Informa ao usuário que não foi possível salvar o livro.
3. Sistema: Solicita que o usuário tente realizar a operação novamente.
4. O caso de uso é encerrado caso o problema continue.




Código / Nome do Caso de Uso: UC004 – Consultar obras

Ator Principal: Usuário

Resumo:
O usuário precisa conseguir consultar as obras disponíveis na Biblioteca Digital, permitindo que ele encontre livros de seu interesse por meio de busca ou navegação pelo acervo.

Pré-condições:
O usuário deve estar cadastrado e possuir acesso ao sistema. Deve existir ao menos uma obra cadastrada na biblioteca digital.

Pós-condições:
O sistema exibe ao usuário a lista de obras correspondentes à consulta realizada.

Fluxo Principal (Usuário – Sistema)
Usuário: Acessa a Biblioteca Digital.
Usuário: Seleciona a opção "Consultar obras".
Sistema: Exibe o campo de busca e/ou a listagem geral das obras disponíveis.
Usuário: Informa o critério de busca, como título, autor ou assunto.
Sistema: Verifica se o usuário possui acesso ao sistema.
Sistema: Realiza a busca das obras que correspondem ao critério informado.
Sistema: Exibe a lista de obras encontradas, com suas informações básicas, como título, autor e capa.
Usuário: Seleciona uma obra da lista para visualizar mais detalhes.
Sistema: Exibe as informações completas da obra selecionada.
Fluxo Alternativo – CA1: Nenhuma obra encontrada
Sistema: Identifica que nenhuma obra corresponde ao critério de busca informado.
Sistema: Informa ao usuário que não foram encontrados resultados para a busca.
Sistema: Sugere que o usuário refine ou altere o critério de busca.
O caso de uso é encerrado.

Fluxo Alternativo – CA2: Consulta sem critério de busca
Usuário: Acessa a opção "Consultar obras" sem informar nenhum critério.
Sistema: Exibe a listagem completa das obras disponíveis na biblioteca digital.
O caso de uso segue a partir do passo 8 do Fluxo Principal.

Fluxo de Exceção – CE1: Falha ao consultar as obras
Sistema: Não consegue realizar a busca ou carregar a listagem de obras.
Sistema: Informa ao usuário que não foi possível concluir a consulta.
Sistema: Solicita que o usuário tente realizar a operação novamente.
O caso de uso é encerrado caso o problema continue.




 Especificação de Caso de Uso:

Código / Nome do Caso de Uso: UC005 - Remover obra

Ator Principal: Bibliotecário 

Resumo: O bibliotecário remove uma obra do acervo da Biblioteca Digital quando ela não deve mais estar disponível para consulta ou leitura.

Pré-condições:
•O bibliotecário deve estar autenticado no sistema com perfil de permissão adequado.
•A obra a ser removida deve estar cadastrada na Biblioteca Digital. JPG

Pós-condições :

A obra é removida do acervo ativo (ou desativada) e deixa de ficar disponível para
consulta e leitura pelos usuarios.
Fluxo Principal (Bibliotecário - Sistema):

Bibliotecário: Acessa a lista de obras cadastradas no sistema ou realiza uma busca pela obra desejada. JPG
2.
Sistema: Exibe os resultados da busca com as informações da obra.
3.
Bibliotecário: Seleciona a obra que deseja remover. JPG
4.
Sistema: Exibe os detalhes da obra e disponibiliza a opção de remoção/exclusão.
5.
Bibliotecário: Seleciona a opção de remover a obra. JPG
6.
Sistema: Exibe uma mensagem de confirmação para evitar exclusões acidentais. (ex.: "Tem certeza que deseja remover esta obra?").
7.
Bibliotecário: Confirma a remoção da obra.
8.
Sistema: Remove a obra do acervo.
9.
Sistema: Exibe uma mensagem informando que a obra foi removida com sucesso.

Fluxo Alternativo:

•Cancelamento da Remoção: Caso o bibliotecário desista de remover a obra na etapa de confirmação (passo 7), ele seleciona a opção de cancelar. O sistema cancela a operação, mantém a obra no acervo e retorna para a tela de detalhes da obra.

Fluxo de Exceção:

•Obra com pendências/vinculações (ex.: empréstimos ou leituras ativas): Caso o sistema detecte que a obra possui dependências ativas que impedem a exclusão imediata, o sistema exibe uma mensagem de erro informando o motivo da não exclusão e interrompe o processo sem alterar o acervo.

