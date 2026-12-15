# 4. Segurança

[Anterior: acessar o servidor](03-acessar-o-servidor.md) | [Início](README.md) | [Próximo: domínio e DNS](05-dominio-e-dns.md)

Faça esta parte **antes** de publicar. Um servidor novo começa a receber tentativas de invasão logo depois de entrar no ar.

## 1. Firewall da Hostinger

O firewall é o porteiro: só passa o que você liberou. O da Hostinger fica fora do servidor e barra o tráfego antes de ele chegar.

1. Abra **VPS > Manage > Security > Firewall**.
2. Clique em **Add Firewall**, dê um nome e crie.
3. No menu de três pontos, clique em **Edit** e adicione estas regras, todas com a ação **accept**:

| Porta | Para que serve | Origem |
|---|---|---|
| 22 (TCP) | O seu acesso (SSH) | Qualquer lugar, ou só o seu IP se ele for fixo |
| 80 (TCP) | Site sem cadeado, usado também para emitir o SSL | Qualquer lugar |
| 443 (TCP) | Site com cadeado (HTTPS) | Qualquer lugar |

4. **Só depois de criar as regras, ative o firewall.**

> **Cuidado:** tudo o que não estiver liberado fica bloqueado. Ativar sem a regra da porta 22 deixa você para fora. Se acontecer, use **Settings > Reset firewall configuration**.

As mudanças valem em até 2 minutos. Se o seu painel usa outra porta (a 8090 do CyberPanel, por exemplo), libere também, de preferência só para o seu IP.

## 2. Entrar só com chave SSH

Faça isto depois de testar a chave do [capítulo 3](03-acessar-o-servidor.md). **Mantenha a janela atual aberta** até confirmar que consegue entrar por outra.

No Ubuntu ou Debian:

```bash
cat > /etc/ssh/sshd_config.d/00-seguranca.conf <<'FIM'
PasswordAuthentication no
PermitRootLogin prohibit-password
FIM

sshd -t && systemctl restart ssh
```

Teste em outra janela. Se não entrar, apague o arquivo pela janela que ficou aberta (ou pelo Web Console) e reinicie o SSH de novo.

## 3. Bloquear quem tenta adivinhar a senha

O Fail2Ban bloqueia o endereço que erra o login várias vezes:

```bash
apt install fail2ban -y
systemctl enable --now fail2ban
```

## 4. Verificador de malware

Em **Security > Malware Scanner**, clique em **Install**. A instalação pode levar até 60 minutos, e o painel fica travado durante esse tempo.

- **Grátis:** encontra e avisa.
- **Com licença paga:** também limpa sozinho.
- Ele olha só arquivos. Código malicioso dentro do banco de dados não é detectado.

## 5. Banco de dados fechado para a internet

Banco exposto é porta de entrada para invasão. Ele deve aceitar conexão apenas do próprio servidor (`127.0.0.1`):

| Serviço | Arquivo | Configuração |
|---|---|---|
| MySQL | `/etc/mysql/mysql.conf.d/mysqld.cnf` | `bind-address = 127.0.0.1` |
| PostgreSQL | `/etc/postgresql/VERSAO/main/postgresql.conf` | `listen_addresses = 'localhost'` |
| Redis | `/etc/redis/redis.conf` | `bind 127.0.0.1` e `protected-mode yes` |
| MongoDB | `/etc/mongod.conf` | em `net:`, `bindIp: 127.0.0.1` |
| Elasticsearch | `/etc/elasticsearch/elasticsearch.yml` | `network.host: 127.0.0.1` |
| Memcached | `/etc/memcached.conf` | `-l 127.0.0.1` |

Depois de alterar, reinicie o serviço, por exemplo `systemctl restart mysql`.

> **Usa Docker?** A porta que o Docker publica pode passar por cima do firewall interno do Ubuntu (UFW). Não publique a porta do banco: no `docker-compose.yml`, deixe o serviço sem `ports`, ou use `127.0.0.1:5432:5432`.

## 6. Ver o que está aberto

```bash
ss -tulpn
```

Endereço `127.0.0.1` só atende o próprio servidor. Já `0.0.0.0` ou `[::]` aceita conexão de fora, se o firewall deixar.

## Hábitos que protegem

- Atualize sempre: `apt update && apt upgrade -y`. Muita invasão usa falha que já tinha correção.
- Use senha longa e diferente em cada serviço, guardada em gerenciador de senhas.
- Não instale tema, plugin ou programa pirata.
- Proteja arquivos com segredos: `chmod 600 caminho/do/.env`.
- Proteja formulários do site contra robôs, para ninguém usar o seu servidor para enviar spam.

Servidor usado para spam, golpe ou ataque pode ser suspenso pela Hostinger, mesmo que o dono não saiba. Se desconfiar de invasão, vá ao [capítulo 9](09-problemas-comuns.md#o-servidor-foi-invadido).

## Artigos oficiais (em inglês)

- [Configurar o firewall](https://www.hostinger.com/support/4805502-how-to-set-up-a-firewall-at-vps/)
- [Firewall gerenciado](https://www.hostinger.com/support/8172641-how-to-use-a-managed-vps-firewall-at-hostinger/)
- [Proteger contra uso indevido](https://www.hostinger.com/support/8224050-how-to-secure-your-vps-from-abusive-activity-at-hostinger/)
- [Proteger serviços expostos](https://www.hostinger.com/support/securing-publicly-accessible-services-on-your-vps/)
- [Verificador de malware](https://www.hostinger.com/support/8450363-hostinger-vps-malware-scanner/)
