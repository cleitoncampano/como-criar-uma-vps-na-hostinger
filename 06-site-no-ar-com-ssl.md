# 6. Site no ar com SSL

[Anterior: domínio e DNS](05-dominio-e-dns.md) | [Início](README.md) | [Próximo: backups](07-backups-e-snapshots.md)

O **SSL** é o cadeado do navegador (`https://`). Há opção gratuita, emitida pela Let's Encrypt, que se renova sozinha quando bem configurada.

## Antes de começar

- O domínio já aponta para a VPS ([capítulo 5](05-dominio-e-dns.md)).
- As portas 80 e 443 estão liberadas no firewall ([capítulo 4](04-seguranca.md)).

## Qual caminho seguir

| O que está instalado | Como ativar o SSL |
|---|---|
| Docker | Traefik |
| CyberPanel, CloudPanel, HestiaCP, Webmin | Pela opção de SSL do próprio painel |
| Coolify, Dokploy, Easypanel | Na tela de domínio do aplicativo |
| Ubuntu puro com Nginx ou Apache | Certbot |

### Com Docker: Traefik

O Traefik recebe as visitas, manda cada domínio para o aplicativo certo e cuida do certificado. No painel da Hostinger, abra o **catálogo do Docker**, escolha **Traefik** e siga a tela.

### Com Ubuntu puro: Nginx e Certbot

**1. Instale o servidor de sites e crie a pasta:**

```bash
apt update
apt install nginx -y
mkdir -p /var/www/seudominio.com.br
```

Envie os arquivos do site para essa pasta por SFTP. O arquivo principal precisa se chamar `index.html`.

**2. Diga ao Nginx qual domínio atender:**

```bash
nano /etc/nginx/sites-available/seudominio.com.br
```

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name seudominio.com.br www.seudominio.com.br;
    root /var/www/seudominio.com.br;
    index index.html;
}
```

**3. Ative:**

```bash
ln -s /etc/nginx/sites-available/seudominio.com.br /etc/nginx/sites-enabled/
nginx -t && systemctl reload nginx
```

Abra `http://seudominio.com.br`. O site precisa aparecer antes de seguir.

**4. Instale o Certbot.** A Hostinger orienta instalar por Python, porque o `snapd` não é suportado nas VPS dela:

```bash
apt install python3 python3-venv libaugeas0 -y
python3 -m venv /opt/certbot/
/opt/certbot/bin/pip install --upgrade pip
/opt/certbot/bin/pip install certbot certbot-nginx
ln -s /opt/certbot/bin/certbot /usr/bin/certbot
```

Se usa Apache, troque `certbot-nginx` por `certbot-apache`.

**5. Emita o certificado:**

```bash
certbot --nginx -d seudominio.com.br -d www.seudominio.com.br
```

No Apache, use `--apache`.

**6. Ligue a renovação automática.** O certificado vale 90 dias. Este comando agenda a conferência duas vezes por dia:

```bash
echo '17 3,15 * * * root /opt/certbot/bin/certbot renew -q' > /etc/cron.d/certbot-renovar
certbot renew --dry-run
```

A segunda linha só simula. Se terminar sem erro, a renovação está funcionando.

## Conferir

- Abra o site em uma janela anônima e veja se aparece `https://`.
- Para uma análise completa, use o teste gratuito do [SSL Labs](https://www.ssllabs.com/ssltest/).

## Bom saber

- Não tente emitir enquanto o domínio ainda está propagando. O certificado pode sair errado ou nem sair.
- O certificado é do domínio, não do IP. Abrir o servidor pelo IP continua mostrando aviso, e isso é normal.
- Se você comprou um certificado, siga as instruções de quem vendeu.

## Artigos oficiais (em inglês)

- [Instalar SSL](https://www.hostinger.com/support/6360129-how-to-install-ssl-on-vps-at-hostinger/)
- [SSL com Certbot](https://www.hostinger.com/support/6865487-how-to-install-ssl-on-vps-using-certbot-at-hostinger/)
