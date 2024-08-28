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

**Atores:** Usuário (Cliente)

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

**Atores:** Usuário (Cliente), Suporte Técnico

**Pré-condição:** O usuário deve estar autenticado para alterar a senha, mas não para recuperar.

**Pós-condição:** A senha do usuário é recuperada ou alterada com sucesso.

## Fluxo Principal (Recuperar Senha)

1. O usuário acessa a opção de "Esqueci minha senha".
2. O usuário insere o e-mail associado à sua conta.
3. O sistema envia um e-mail de recuperação.
4. O usuário segue o link no e-mail para redefinir sua senha.
5. O sistema salva a nova senha.

## Fluxo Principal (Alterar Senha)

1. O usuário acessa a opção de alteração de senha após login.
2. O usuário insere a senha atual e a nova senha desejada.
3. O sistema valida as credenciais e a nova senha.
4. O sistema salva a nova senha.

## Fluxo Alternativo

**A1: Se a alteração for feita pelo Suporte Técnico:**

1. O suporte técnico solicita ao usuário a confirmação da identidade.
2. O suporte técnico acessa o perfil do usuário e altera a senha conforme solicitado.

## Fluxo de Exceção

**E1: Se a nova senha não cumprir os requisitos (por exemplo, segurança):**

1. O sistema exibe uma mensagem indicando os critérios não atendidos.
2. O usuário tenta inserir uma nova senha válida.

