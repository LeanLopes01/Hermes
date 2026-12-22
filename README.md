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

Se a página ainda não tiver nenhuma versão, a primeira publicação está em preparação.

## Primeiro uso

1. Instale e abra o Hermes.
2. Na tela de login, escolha **Configurar acesso Google** e informe o Client ID.
3. Entre com o Google. **A primeira conta que entrar será a administradora.**

## Seus dados

Banco de dados, arquivos e configurações ficam em `%LOCALAPPDATA%\Hermes` e são preservados em atualizações e na desinstalação. Faça cópias de segurança dessa pasta.

## Licença

Software proprietário. Todos os direitos reservados. Este repositório distribui apenas as versões compiladas e não contém o código-fonte.
