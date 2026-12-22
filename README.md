# Hermes — ERP Industrial & Financeiro

ERP para Windows voltado a confecções e pequenas indústrias. Roda no próprio computador da empresa, com os dados guardados localmente.

## Recursos

- Pedidos e orçamentos
- Produção por salas, em quadro Kanban
- Catálogo de produtos com grade e ficha de materiais
- Estoque e entrada de notas fiscais
- Financeiro: contas a pagar e a receber
- Integração opcional com o Olist Tiny
- Login com conta Google e permissões por função
- Atualização automática pelo próprio programa

## Requisitos

- Windows 10 ou 11 de 64 bits
- Conta Google e um Client ID OAuth do tipo "App para computador"
- Internet para o login, para as atualizações e para a integração com o Olist

## Download

As versões são publicadas em [Releases](https://github.com/LeanLopes01/Hermes/releases):

- `Hermes-Setup-<versão>.exe` — instalador
- `Hermes-Update-<versão>-win64.zip` — pacote usado pela atualização automática
- `SHA256SUMS.txt` — somas de verificação dos arquivos

Para instalar, baixe o `Hermes-Setup-<versão>.exe` da versão mais recente e execute. Não é preciso ser administrador do Windows.

Os executáveis ainda não têm assinatura digital: se o Windows exibir **"O Windows protegeu o computador"**, clique em **Mais informações → Executar assim mesmo**.

## Primeiro uso

O login usa uma conta Google, e cada empresa cria o próprio Client ID (gratuito):

1. Abra o [Google Cloud Console](https://console.cloud.google.com/) e crie um projeto.
2. Em **Google Auth Platform**, preencha os dados do aplicativo. Se o público for "Externo" e o app estiver em teste, adicione como usuários de teste os e-mails que vão entrar.
3. Em **Clientes → Criar cliente**, escolha o tipo **App para computador** e copie o **Client ID** e a **Chave secreta**.

Depois, no Hermes:

4. Instale e abra o programa.
5. Na tela de login, clique em **Configurar acesso Google** e cole o Client ID e a chave secreta.
6. Entre com o Google. **A primeira conta que entrar será a administradora.**

## Seus dados

Banco de dados, arquivos e configurações ficam em `%LOCALAPPDATA%\Hermes` e são preservados em atualizações e na desinstalação. Faça cópias de segurança dessa pasta.

## Licença

Software proprietário. Todos os direitos reservados. Este repositório distribui apenas as versões compiladas e não contém o código-fonte.
