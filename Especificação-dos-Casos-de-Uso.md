# Caso de Uso: Gerenciar Cadastro de Usuário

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