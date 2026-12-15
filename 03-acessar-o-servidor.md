# 3. Acessar o servidor

[Anterior: escolher o sistema](02-escolher-o-sistema.md) | [Início](README.md) | [Próximo: segurança](04-seguranca.md)

Nos exemplos, troque `SEU_IP` pelo IP que aparece no painel, em **VPS > Manage > Overview**.

## Jeito mais fácil: pelo navegador

1. No painel, abra **VPS > Manage**.
2. Clique em **Web Console**.
3. Uma aba abre com o terminal, normalmente já conectado.

Se pedir login, o usuário costuma ser `root`. **A senha não aparece enquanto você digita**, e isso é normal. Use uma aba por vez, no computador.

## Pelo terminal do seu computador (SSH)

No Mac e no Linux, abra o Terminal. No Windows, abra o PowerShell.

```bash
ssh root@SEU_IP
```

Na primeira vez, digite `yes` para confirmar e depois a senha.

Assim que entrar, atualize o sistema (Ubuntu e Debian):

```bash
apt update && apt upgrade -y
```

## Entrar sem senha, com chave SSH (recomendado)

A chave é um par de arquivos: a **pública** vai para o servidor e a **privada** fica só no seu computador. É mais segura que senha.

**1. Crie a chave no seu computador:**

```bash
ssh-keygen -t ed25519
```

Aperte Enter para aceitar o local sugerido. Se ele avisar que já existe uma chave ali, responda `n` e use a que você já tem.

**2. Mostre a chave pública:**

```bash
# Mac e Linux
cat ~/.ssh/id_ed25519.pub
```

```powershell
# Windows
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub
```

**3. Cadastre no painel:** em **Settings > SSH keys > Add SSH key**, cole a linha inteira.

**4. Teste** em uma janela nova: `ssh root@SEU_IP`.

> Compartilhe apenas o arquivo que termina em `.pub`. O outro é a sua chave privada e não sai do seu computador.

## Enviar e baixar arquivos (SFTP)

Instale o FileZilla, o WinSCP (Windows) ou o Cyberduck e conecte com:

| Campo | Valor |
|---|---|
| Protocolo | SFTP |
| Servidor | o IP da VPS |
| Usuário | `root` |
| Senha | a senha de root, ou a sua chave SSH |
| Porta | `22` |

## Esqueci a senha

O painel não mostra a senha atual, mas deixa criar outra em **Settings > Root password**. Quando a ação aparecer como **Success** em **Backups & Monitoring > Latest Actions**, a senha nova já vale.

## Entrar no painel instalado no servidor

Se você escolheu um sistema com painel, use o botão **Manage Panel** em Overview ou abra o endereço direto:

| Painel | Endereço | Usuário |
|---|---|---|
| CyberPanel | `https://SEU_IP:8090` | `admin` |
| WHM | `https://SEU_IP:2087` | `root` |
| cPanel | `https://SEU_IP:2083` | o que você criou no WHM |
| Plesk | `https://SEU_IP:8443` | `root` |
| Webmin e Virtualmin | `https://SEU_IP:10000` | `root` |
| Webuzo | `http://SEU_IP:2004` | `root` |
| CentOS Web Panel | `https://SEU_IP:2031` | `root` |
| VestaCP | `https://SEU_IP:8083` | `root` |
| Game Panel | `http://SEU_IP:8080` | aparece no painel da Hostinger |

O navegador pode avisar que a conexão não é segura, porque o acesso é pelo IP, sem certificado. Confira se o IP é mesmo o seu antes de continuar.

### Recuperar o acesso ao painel

Conecte por SSH e rode o comando do seu painel, trocando `NOVA_SENHA`:

```bash
# CyberPanel
/usr/bin/adminPass 'NOVA_SENHA'

# HestiaCP e VestaCP
v-change-user-password admin 'NOVA_SENHA'

# DirectAdmin
echo 'admin:NOVA_SENHA' | chpasswd
```

## Artigos oficiais (em inglês)

- [Conectar por SSH](https://www.hostinger.com/support/5723772-how-to-connect-to-your-vps-via-ssh-at-hostinger/)
- [Web Console](https://www.hostinger.com/support/how-to-use-the-web-console-in-hostinger/)
- [Chaves SSH](https://www.hostinger.com/support/4792364-how-to-use-ssh-keys-at-hostinger-vps/)
- [Conectar por SFTP](https://www.hostinger.com/support/8868611-how-to-connect-to-vps-using-sftp-at-hostinger/)
- [Trocar a senha de acesso](https://www.hostinger.com/support/8942826-how-to-change-your-vps-ssh-password-at-hostinger/)
- [Entrar no painel instalado](https://www.hostinger.com/support/5577900-how-to-log-in-to-your-vps-at-hostinger/)
- [Recuperar o acesso ao painel](https://www.hostinger.com/support/6484943-how-to-reset-login-credentials-on-vps-at-hostinger/)
