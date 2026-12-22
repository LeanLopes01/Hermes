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
- Conta Google com acesso liberado pelo fornecedor do Hermes
- Internet para entrar, para as atualizações e para a integração com o Olist

## Download

As versões são publicadas em [Releases](https://github.com/LeanLopes01/Hermes/releases):

- `Hermes-Setup-<versão>.exe` — instalador
- `Hermes-Update-<versão>-win64.zip` — pacote usado pela atualização automática
- `SHA256SUMS.txt` — somas de verificação dos arquivos

Para instalar, baixe o `Hermes-Setup-<versão>.exe` da versão mais recente e execute. Não é preciso ser administrador do Windows.

Os executáveis ainda não têm assinatura digital: se o Windows exibir **"O Windows protegeu o computador"**, clique em **Mais informações → Executar assim mesmo**.

## Primeiro uso

1. Peça ao fornecedor a liberação do e-mail Google de cada pessoa que vai usar o programa.
2. Instale e abra o Hermes.
3. Clique em **Entrar com Google**.

A primeira conta liberada que entrar em uma instalação será a administradora. As demais precisam também ser cadastradas pela administradora dentro do Hermes.

## Seus dados

Banco de dados, arquivos e configurações ficam em `%LOCALAPPDATA%\Hermes` e são preservados em atualizações e na desinstalação. Faça cópias de segurança dessa pasta.

## Licença

Software proprietário. Todos os direitos reservados. Este repositório distribui apenas as versões compiladas e não contém o código-fonte.
