# WP Leads Mailer

[English](README.md)

Plugin de WordPress que envia notícias do site por e-mail para grupos de clientes.

## O problema

A empresa publica notícias no site, mas os clientes não entram nele toda semana. Enviar o mesmo e-mail à mão para uma lista longa toma tempo, e ninguém sabe quais mensagens falharam.

O plugin envia as notícias escolhidas em lotes pequenos e mostra o andamento de cada campanha.

## Como funciona

- **Clientes:** cadastro manual ou importação de CSV. Um cliente com o mesmo e-mail é atualizado, não duplicado.
- **Campanhas:** escolha um grupo ou alguns clientes e depois as notícias.
- **Envio:** 15 e-mails por lote, com 60 segundos entre os lotes. Um e-mail que falha tem mais uma tentativa.
- **Limite:** até 2 campanhas ativas ao mesmo tempo.
- **Registro:** guarda quem criou campanha ou mudou o SMTP, e quando.

## Requisitos

- WordPress 6.0+ e PHP 7.4+
- Sodium ou OpenSSL
- Uma conta SMTP
- Um tipo de post chamado `noticia`, com posts publicados

## Instalação

1. Copie esta pasta para `wp-content/plugins` e ative o plugin.
2. Defina o logo do site no tema do WordPress. Os e-mails usam esse logo, e o rodapé mostra o nome do site. Para usar outras imagens, veja os filtros `wplm_logo_path` e `wplm_banner_path` no [README em inglês](README.md).
3. Abra **Leads > Configurações**, preencha o SMTP e teste a conexão.
4. Cadastre ou importe os clientes em **Clientes**.
5. Crie a campanha em **Leads > Novo Envio**.

## Formato do CSV

As colunas seguem esta ordem: `id, nome, empresa, email, whatsapp, grupo, endereco, telefone, ramal`. Só `nome` é obrigatório, mas um cliente sem e-mail não recebe campanhas.

## Limitações

- Os e-mails não têm link de descadastro. Envie só para quem aceitou receber.
- O WP-Cron roda quando o site recebe visitas. Em site com poucas visitas, use um cron de verdade.
- Se os salts do WordPress mudarem, digite a senha do SMTP de novo.
- Não há testes automatizados.

Feito pela [Inky Digital](https://inkydigital.com.br).
