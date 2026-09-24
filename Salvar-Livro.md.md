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
