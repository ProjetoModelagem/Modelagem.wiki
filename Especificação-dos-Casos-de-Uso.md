# Gerenciar Cadastro de Usuário

**Função:** Permitir que novos usuários se cadastrem no sistema e façam atualizações em seu perfil.

**Atores:** Usuário, Suporte

**Pré-condição:** O usuário acessou a tela de cadastro ou atualização de perfil.

**Pós-condição:** O cadastro do usuário é criado ou atualizado, e o sistema pode exigir a liberação do cadastro pelo suporte.

## Fluxo Principal

1. O usuário acessa a tela de cadastro.
2. O usuário preenche as informações solicitadas.
3. O sistema valida as informações inseridas.
4. O sistema salva o cadastro do usuário.
5. O cadastro é enviado para conferência e liberação pelo Suporte.
6. O sistema informa ao usuário que o cadastro foi realizado com sucesso.

## Fluxo Alternativo

**A1: Se o usuário optar por atualizar seu cadastro:**

1. O usuário acessa a tela de modificação de cadastro.
2. O sistema recupera as informações atuais do usuário.
3. O usuário faz as modificações desejadas.
4. O sistema valida e salva as modificações.

## Fluxo de Exceção

**E1: Se as informações do usuário não forem válidas:**

1. O sistema exibe uma mensagem de erro indicando os campos inválidos.
2. O usuário corrige as informações e tenta novamente.


# Autenticar Usuário

**Função:** Autenticar usuários no sistema, permitindo acesso seguro às funcionalidades.

**Atores:** Usuário

**Pré-condição:** O usuário possui um cadastro previamente realizado no sistema.

**Pós-condição:** O usuário é autenticado e pode acessar as funcionalidades do sistema.

## Fluxo Principal

1. O usuário acessa a tela de login.
2. O usuário insere suas credenciais (e-mail e senha).
3. O sistema valida as credenciais.
4. O sistema autentica o usuário e redireciona para a tela principal.

## Fluxo Alternativo

**A1: Se o usuário esqueceu a senha:**

1. O usuário solicita a recuperação da senha.
2. O sistema envia um e-mail com um link para redefinição de senha.
3. O usuário segue o link e redefine sua senha.
4. O usuário tenta fazer login novamente com a nova senha.

## Fluxo de Exceção

**E1: Se o usuário inserir credenciais incorretas:**

1. O sistema exibe uma mensagem de erro.
2. O sistema permite até n tentativas de login.
3. Após n tentativas malsucedidas, o sistema bloqueia o acesso do usuário.


# Recuperar e Alterar Credenciais

**Função:** Permitir que os usuários recuperem suas senhas esquecidas e alterem suas senhas atuais.

**Atores:** Usuário, Suporte

**Pré-condição:** O usuário deve estar autenticado para alterar a senha, mas não para recuperar.

**Pós-condição:** A senha do usuário é recuperada ou alterada com sucesso.

## Fluxo Principal

1. O usuário acessa a opção de "Esqueci minha senha".
2. O usuário insere o e-mail associado à sua conta.
3. O sistema envia um e-mail de recuperação.
4. O usuário segue o link no e-mail para redefinir sua senha.
5. O sistema salva a nova senha.

## Fluxo Alternativo

**A1: Se a alteração for feita pelo Suporte Técnico:**

1. O suporte técnico solicita ao usuário a confirmação da identidade.
2. O suporte técnico acessa o perfil do usuário e altera a senha conforme solicitado.

## Fluxo de Exceção

**E1: Se a nova senha não cumprir os requisitos (por exemplo, segurança):**

1. O sistema exibe uma mensagem indicando os critérios não atendidos.
2. O usuário tenta inserir uma nova senha válida.

# Gerenciar Ordens de Compra (OC)

**Função:** Permitir ao usuário realizar, modificar e cancelar ordens de compra de ações no sistema Home Broker.

**Atores:** Usuário, Sistema Home Broker, API da B3

**Pré-condição:** O usuário deve estar autenticado no sistema (login) e ter uma conta ativa. O sistema deve estar integrado com a API da B3.

**Pós-condição:** A ordem de compra é enviada para a B3 e o usuário pode consultar o status da ordem.

## Fluxo Principal

1. O usuário acessa a interface de ordens de compra no Home Broker.
2. O usuário insere os detalhes da ordem (ex: quantidade, tipo de ação, preço).
3. O sistema valida os dados e envia a ordem para a API da B3.
4. A API da B3 confirma o recebimento e o processamento da ordem.
5. O sistema registra a ordem no histórico do usuário.

## Fluxo Alternativo

**A1: Modificar Ordem de Compra**

1. O usuário seleciona uma ordem pendente e altera os detalhes antes do envio à B3.

**A2: Cancelamento da Ordem de Compra**

1. O usuário opta por cancelar uma ordem pendente.
2. O sistema verifica se a ordem ainda não foi executada.
3. O sistema envia a solicitação de cancelamento para a API da B3.

## Fluxo de Exceção

**E1: Falha na Conexão com a API da B3**

1. O sistema não consegue estabelecer conexão com a API da B3.
2. O usuário é notificado sobre o erro e a operação é cancelada.

**E2: Dados Inválidos**

1. O sistema detecta dados incorretos ou incompletos na ordem.
2. O sistema exibe uma mensagem de erro e solicita correção ao usuário.


# Consultar Ordens de Compra (OC)

**Função:** Permitir ao usuário consultar o status e o histórico de suas ordens de compra.

**Atores:** Usuário, Sistema Home Broker

**Pré-condição:** O usuário deve estar autenticado e ter realizado ordens de compra previamente.

**Pós-condição:** O usuário visualiza as informações detalhadas sobre suas ordens de compra.

## Fluxo Principal

1. O usuário acessa a seção de consultas no Home Broker.
2. O usuário seleciona "Consultar Ordens de Compra".
3. O sistema recupera os dados das ordens do usuário.
4. O sistema exibe o status atual e o histórico das ordens de compra.

## Fluxo Alternativo

**A1: Filtro de Pesquisa**

1. O usuário aplica filtros para visualizar ordens específicas (ex: por data, tipo de ação, status).

## Fluxo de Exceção

**E1: Nenhuma Ordem Encontrada**

1. O sistema não encontra ordens correspondentes aos critérios de pesquisa do usuário.
2. O sistema exibe uma mensagem informando que não foram encontradas ordens.


# Integração com a B3

**Função:** Estabelecer e manter a comunicação entre o sistema Home Broker e a API da B3 para envio e consulta de ordens.

**Atores:** Sistema Home Broker, API da B3

**Pré-condição:** O sistema deve estar configurado e autenticado para se comunicar com a API da B3.

**Pós-condição:** As ordens são enviadas e processadas pela B3, e o sistema recebe atualizações sobre o status das ordens.

## Fluxo Principal

1. O sistema Home Broker envia uma ordem de compra ou venda para a API da B3.
2. A API da B3 processa a ordem e retorna o status para o sistema.
3. O sistema Home Broker atualiza o status da ordem no perfil do usuário.

## Fluxo Alternativo

**A1: Sincronização de Dados**

1. O sistema verifica e sincroniza o status das ordens entre o Home Broker e a B3.

## Fluxo de Exceção

**E1: Erro de Comunicação**

1. O sistema detecta uma falha na comunicação com a API da B3.
2. O sistema tenta reenviar a informação ou notifica o administrador para intervenção manual.


# Gerenciar Ordens de Venda (OV)

**Função:** Permitir ao usuário realizar, modificar e cancelar ordens de venda de ações no sistema Home Broker.

**Atores:** Usuário, Sistema Home Broker, API da B3

**Pré-condição:** O usuário deve estar autenticado no sistema (login) e ter uma conta ativa. O sistema deve estar integrado com a API da B3.

**Pós-condição:** A ordem de venda é enviada para a B3 e o usuário pode consultar o status da ordem.

## Fluxo Principal

1. O usuário acessa a interface de ordens de venda no Home Broker.
2. O usuário insere os detalhes da ordem (ex: quantidade, tipo de ação, preço).
3. O sistema valida os dados e envia a ordem para a API da B3.
4. A API da B3 confirma o recebimento e o processamento da ordem.
5. O sistema registra a ordem no histórico do usuário.

## Fluxo Alternativo

**A1: Modificar Ordem de Venda**

1. O usuário seleciona uma ordem pendente e altera os detalhes antes do envio à B3.

**A2: Cancelamento da Ordem de Venda**

1. O usuário opta por cancelar uma ordem pendente.
2. O sistema verifica se a ordem ainda não foi executada.
3. O sistema envia a solicitação de cancelamento para a API da B3.

## Fluxo de Exceção

**E1: Falha na Conexão com a API da B3**

1. O sistema não consegue estabelecer conexão com a API da B3.
2. O usuário é notificado sobre o erro e a operação é cancelada.

**E2: Dados Inválidos**

1. O sistema detecta dados incorretos ou incompletos na ordem.
2. O sistema exibe uma mensagem de erro e solicita correção ao usuário.

# Consultar Ordens de Venda (OV)

**Função:** Permitir ao usuário consultar o status e o histórico de suas ordens de venda.

**Atores:** Usuário, Sistema Home Broker

**Pré-condição:** O usuário deve estar autenticado e ter realizado ordens de venda previamente.

**Pós-condição:** O usuário visualiza as informações detalhadas sobre suas ordens de venda.

## Fluxo Principal

1. O usuário acessa a seção de consultas no Home Broker.
2. O usuário seleciona "Consultar Ordens de Venda".
3. O sistema recupera os dados das ordens do usuário.
4. O sistema exibe o status atual e o histórico das ordens de venda.

## Fluxo Alternativo

**A1: Filtro de Pesquisa**

1. O usuário aplica filtros para visualizar ordens específicas (ex: por data, tipo de ação, status).

## Fluxo de Exceção

**E1: Nenhuma Ordem Encontrada**

1. O sistema não encontra ordens correspondentes aos critérios de pesquisa do usuário.
2. O sistema exibe uma mensagem informando que não foram encontradas ordens.