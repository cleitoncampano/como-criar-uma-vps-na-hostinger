# 5. Domínio e DNS

[Anterior: segurança](04-seguranca.md) | [Início](README.md) | [Próximo: site no ar com SSL](06-site-no-ar-com-ssl.md)

O **DNS** é a agenda da internet: diz em qual servidor (IP) está cada domínio. Aqui você coloca o IP da sua VPS nessa agenda.

## Apontar o domínio

1. Copie o IP da VPS em **VPS > Manage > Overview**.
2. Abra o DNS do domínio, no lugar onde ele é administrado:
   - **Hostinger:** Domains > Manage > DNS / Nameservers.
   - **Outra empresa** (Registro.br, GoDaddy, Cloudflare): a área de DNS de lá. Não precisa transferir o domínio.
3. Apague os registros **A**, **AAAA** e **CNAME** antigos que tenham o nome `@` ou `www`.
4. Crie estes dois:

| Tipo | Nome | Aponta para | TTL |
|---|---|---|---|
| A | `@` | o IP da VPS | padrão |
| A | `www` | o IP da VPS | padrão |

> **Já tem site nesse domínio?** Ele sai do ar quando você troca esses registros. Anote os valores antigos antes. **Não mexa nos registros MX e TXT**, porque são eles que fazem o e-mail funcionar.

## Usar um subdomínio

Para publicar em `app.seudominio.com.br`, crie um registro **A** com o nome `app` e o IP da VPS. O site principal não é afetado, por isso é o jeito mais seguro de testar.

## Conferir

A mudança pode levar até 24 horas, mas costuma ser bem mais rápida.

```bash
# Mac e Linux
dig +short seudominio.com.br

# Windows
nslookup seudominio.com.br
```

Quando aparecer o IP da VPS, siga para o [capítulo 6](06-site-no-ar-com-ssl.md).

## Casos menos comuns

**Administrar o DNS todo pela Hostinger.** Em **VPS > Manage > DNS Manager**, adicione o domínio. Você recebe os endereços de *nameserver* para cadastrar na empresa onde comprou o domínio. Antes de trocar, copie todos os registros atuais, inclusive os de e-mail.

**DNS reverso (PTR).** Faz o caminho contrário: do IP para o domínio. Importa principalmente para quem envia e-mail pelo próprio servidor. Com o domínio já apontado, vá em **Settings > IP address > Set PTR record**.

**Nameservers próprios** (`ns1.seudominio.com.br`). Só para quem quer rodar o próprio DNS. Ficam em **Domains > DNS / Nameservers > Child nameservers**, até 4 por domínio, e cada um precisa do seu registro A. Nem toda extensão de domínio aceita.

**Trocar os resolvedores de DNS da VPS.** Fica em **Settings > Change DNS resolvers**. A Hostinger não recomenda mudar sem necessidade.

## Artigos oficiais (em inglês)

- [Apontar o domínio](https://www.hostinger.com/support/1583227-how-to-point-a-domain-to-your-vps-at-hostinger/)
- [Nameservers próprios](https://www.hostinger.com/support/1583401-how-to-create-child-nameservers-at-hostinger/)
- [DNS reverso (PTR)](https://www.hostinger.com/support/4805528-how-to-setup-reverse-dns-on-vps/)
- [Resolvedores de DNS](https://www.hostinger.com/support/5726596-how-to-change-the-dns-resolvers-on-hostinger-vps/)
