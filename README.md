# UC11
Testes e melhorias 

RF

Os requisitos funcionais são aquilo que o sistema deve fazer.

Exemplos em um sistema de entregas:

cadastrar usuário
fazer login
cadastrar pedido
registrar saída para entrega
atualizar status da entrega
consultar histórico de entregas

RNF

o sistema deve carregar rápido
os dados devem estar seguros
a senha deve ser criptografada
o sistema deve funcionar em computador e celular
a aplicação deve ter boa usabilidade
o sistema deve estar disponível 24 horas por dia

Teste de Cadastro de Usuário

Cadastro com dados válidos
Campo nome vazio
E-mail inválido
Senha muito curta
E-mail já cadastrado
Campos vazios
Cadastro com espaços em branco no início e fim dos campos
Nome com caracteres especiais (ex: @, #, %)
Nome com números
Nome muito longo (ex: mais de 100 caracteres)
E-mail com letras maiúsculas
E-mail com domínio inválido
E-mail com espaços
Senha contendo apenas números
Senha contendo apenas letras
Senha com caracteres especiais
Senha extremamente longa
Confirmação de senha diferente da senha
Cadastro com todos os campos preenchidos, mas com formato incorreto
Cadastro repetido rapidamente várias vezes (teste de spam)
Cadastro com campos parcialmente preenchidos
Cadastro após sessão expirada
Cadastro com conexão lenta ou instável
Cadastro utilizando dados copiados e colados
Cadastro com emojis nos campos
Cadastro com caracteres SQL (teste de segurança – ex: ' OR 1=1)
Cadastro com múltiplos cliques no botão “Cadastrar”
Cadastro com navegador desatualizado
Cadastro em dispositivos diferentes (mobile vs desktop)

Teste do movimento de entrega

Registrar saída para entrega
Finalizar entrega com sucesso
Tentativa de entrega não realizada
Atualização incorreta de status
Consulta do histórico da entrega
Registro com data e hora
Atualização de status fora da ordem correta
Registro de entrega com localização incorreta
Registro de entrega sem conexão com internet
Atualização de status duplicada
Mudança de status muito rápida em sequência
Registro de entrega com data manual alterada
Entrega marcada como concluída sem pedido vinculado
Cancelamento de entrega em andamento
Reabertura de entrega já finalizada
Registro de entrega por usuário não autorizado
Atualização simultânea por dois usuários diferentes
Falha ao salvar movimentação no banco
Registro com GPS desativado
Alteração de status com sistema em manutenção
Consulta de entrega inexistente
Atualização de entrega com dados incompletos
Registro de tentativa de entrega múltiplas vezes
Alteração de status com atraso grande de tempo
Sincronização de dados após ficar offline
Atualização feita em dispositivo diferente (app vs sistema web)
Registro de entrega com erro no servidor
Alteração de status com sessão expirada
Movimentação de entrega com erro de horário (fuso/tempo)
