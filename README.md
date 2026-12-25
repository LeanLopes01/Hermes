# Hermes — ERP Industrial & Financeiro

ERP para Windows voltado a confecções e pequenas indústrias. Roda no próprio computador da empresa, com os dados guardados localmente.

## Recursos

- Pedidos e orçamentos
- Produção por salas, em quadro Kanban
- Catálogo de produtos com grade e ficha de materiais
- Estoque, matérias-primas com consumo por produto e entrada de notas fiscais
- Marketplace: resumo do que vendeu, do que embalar e do que imprimir
- Financeiro: contas a pagar e a receber
- Integração opcional com o Olist Tiny
- Login com conta Google e permissões por função
- Uso em rede: computador principal, computadores adicionais e celulares da equipe
- Dados criptografados e backup diário
- Atualização automática pelo próprio programa

## Requisitos

- Windows 10 ou 11 de 64 bits, com permissão de administrador para instalar
- Conta Google com acesso liberado pelo fornecedor do Hermes
- Internet para entrar, para as atualizações e para a integração com o Olist

## Download

As versões são publicadas em [Releases](https://github.com/LeanLopes01/Hermes/releases):

- `Hermes-Setup-<versão>.exe` — instalador
- `Hermes-Update-<versão>-win64.zip` — pacote usado pela atualização automática
- `SHA256SUMS.txt` — somas de verificação dos arquivos

Para instalar, baixe o `Hermes-Setup-<versão>.exe` da versão mais recente e execute. O Windows pede permissão de administrador.

O instalador pergunta como o computador será usado:

- **Computador principal:** usa o Hermes e guarda os dados da empresa
- **Computador adicional:** usa os dados de outro computador
- **Servidor dedicado:** só guarda os dados, sem abrir o programa

Os executáveis ainda não têm assinatura digital: se o Windows exibir **"O Windows protegeu o computador"**, clique em **Mais informações → Executar assim mesmo**.

## Primeiro uso

1. Peça ao fornecedor a liberação do e-mail Google de cada pessoa que vai usar o programa.
2. Instale e abra o Hermes.
3. Clique em **Entrar com Google**.

Cada conta liberada entra com a função definida pelo fornecedor. Sem uma função definida, a conta nova entra como administradora.

## Seus dados

Os dados ficam no computador principal e são preservados em atualizações e na desinstalação:

- `%PROGRAMDATA%\Hermes`, quando o Hermes foi instalado pelo instalador da versão 3.0.0
- `%LOCALAPPDATA%\Hermes`, quando veio da versão 1.0.1 pela atualização automática

O banco de dados é criptografado e o Hermes faz um backup por dia. Guarde o código mostrado no botão **Código de recuperação**: ele permite restaurar um backup em outro computador.

O Hermes envia dados anônimos de uso das telas.

## Atualização da versão 1.0.1

Na primeira abertura da 3.0.0, os dados são convertidos para o banco criptografado, com uma cópia de segurança feita antes. Depois disso, a versão 1.0.1 não abre mais esses dados.

## Licença

Software proprietário. Todos os direitos reservados. Este repositório distribui apenas as versões compiladas e não contém o código-fonte.
