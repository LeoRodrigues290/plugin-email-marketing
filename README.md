# WP Leads Mailer

[Português](README.pt-BR.md)

A WordPress plugin that sends news posts by e-mail to groups of clients.

## The problem

A company publishes news on its site, but its clients do not visit the site every week. Sending the same e-mail by hand to a long list takes time, and nobody knows which messages failed.

This plugin sends the selected posts in small batches and shows the progress of each campaign.

## How it works

```mermaid
flowchart LR
    A[Import clients from CSV] --> B[Choose a group and the posts]
    B --> C[(Send queue)]
    C --> D[WP-Cron: 15 e-mails per batch]
    D --> E[SMTP server]
    D --> F[Progress and failures]
```

- **Clients:** add them by hand or import a CSV file. A client with the same e-mail is updated, not duplicated.
- **Campaigns:** choose a group or some clients, then choose the posts.
- **Sending:** each batch has 15 e-mails, with 60 seconds between batches. A failed e-mail gets one more try.
- **Limits:** up to 2 active campaigns at the same time.
- **Audit log:** saves who created a campaign or changed the SMTP settings, and when.

## Requirements

- WordPress 6.0+ and PHP 7.4+
- Sodium or OpenSSL
- An SMTP account
- A post type called `noticia` with published posts

## Installation

The plugin interface is in Portuguese.

1. Copy this folder to `wp-content/plugins` and activate the plugin.
2. Set the site logo in the WordPress theme. The e-mails use it, and the footer shows the site name.
3. Open **Leads > Configurações**, enter the SMTP data and test the connection.
4. Add or import the clients in **Clientes**.
5. Create the campaign in **Leads > Novo Envio**.

To use another logo or add a banner, return the file path in a filter:

```php
add_filter( 'wplm_logo_path', fn() => WP_CONTENT_DIR . '/uploads/email-logo.png' );
add_filter( 'wplm_banner_path', fn() => WP_CONTENT_DIR . '/uploads/email-banner.png' );
```

## CSV format

The columns must be in this order: `id, nome, empresa, email, whatsapp, grupo, endereco, telefone, ramal`. Only `nome` is required, but a client without an e-mail does not receive campaigns.

## Security

- The SMTP password is encrypted with Sodium, or with OpenSSL if Sodium is not available. The key comes from the WordPress salts.
- Only users with the `wplm_manage` capability can create campaigns.
- The public WordPress REST API does not list clients or groups.

## Limitations

- E-mails do not have an unsubscribe link. Send only to people who agreed to receive them.
- WP-Cron runs when the site has visits. On a site with few visits, use a real cron job.
- If the WordPress salts change, enter the SMTP password again.
- There are no automated tests.

## Author

Built by [Inky Digital](https://inkydigital.com.br).
