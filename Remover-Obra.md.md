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
