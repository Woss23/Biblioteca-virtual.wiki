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
