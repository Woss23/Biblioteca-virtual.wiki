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
