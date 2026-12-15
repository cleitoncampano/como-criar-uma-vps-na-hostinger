# 9. Problemas comuns

[Anterior: manutenção](08-manutencao.md) | [Início](README.md) | [Próximo: usar com uma IA](10-usar-com-ia.md)

## Não consigo entrar por SSH

Tente nesta ordem:

1. Abra o **Web Console** no painel. Se ele funcionar, o servidor está bem e o problema é no acesso.
2. Confira se o firewall libera a porta 22, ou use **Settings > Reset firewall configuration**.
3. Em **Settings**, use **Reset SSH**.
4. Crie uma senha de root nova em **Settings > Root password**.
5. Reinicie a VPS em **Overview > Reboot**.

**Web Console em branco?** Aperte Enter algumas vezes. Se continuar, feche, reinicie a VPS e abra de novo.

## O site não abre

| O que aparece | Causa provável | O que conferir |
|---|---|---|
| Servidor não encontrado | O domínio não aponta para a VPS | `dig +short seudominio.com.br` |
| Demora e desiste | Firewall fechado | Portas 80 e 443 |
| Conexão recusada | O servidor de sites está parado | `systemctl status nginx` |
| Erro 502 | O aplicativo por trás caiu | `docker ps` ou o registro do aplicativo |
| Aviso de conexão não segura | SSL ausente ou vencido | `certbot certificates` |

## O painel mostra "Error"

O servidor não conseguiu iniciar, em geral depois de reiniciar, reinstalar ou restaurar. As saídas, da menos para a mais drástica:

1. **Restaurar um backup:** volta ao estado daquela data.
2. **Reinstalar ou trocar o sistema:** começa do zero e **apaga tudo**.

Sem backup e com dados para salvar? Use antes o modo de emergência.

## Modo de emergência

Serve para resgatar arquivos quando o servidor não liga e não há backup.

1. Vá em **Settings > Emergency mode** e ative.
2. Espere alguns minutos.
3. Conecte com os dados de acesso que o painel mostrar, pelo FileZilla ou pelo gerenciador de arquivos.
4. Os seus arquivos estão na pasta `/mnt`. Baixe o que importa.

Ele fica ativo por até 24 horas. Não serve para recuperar dados de um plano vencido.

## O servidor foi invadido

**Sinais:** processador alto sem motivo, programa desconhecido rodando, e-mails que você não enviou, páginas estranhas no site, aviso da Hostinger.

1. **Isole.** No firewall, deixe só a porta 22, liberada apenas para o seu IP.
2. **Descubra o que houve.** Veja `top`, `ss -tulpn`, `last` e o verificador de malware.
3. **Troque todas as senhas e chaves:** root, painel, banco, site e chaves de API guardadas no servidor. Faça isso a partir de um computador limpo.
4. **Salve os seus dados**, sem trazer programas junto.
5. **Recomece limpo.** Restaure um backup de antes da invasão ou reinstale o sistema. É mais seguro do que tentar limpar, porque o invasor pode ter deixado uma porta escondida.
6. **Feche a brecha antes de voltar ao ar.** Atualize tudo, refaça o [capítulo 4](04-seguranca.md) e confira se as senhas novas continuam valendo, porque o backup traz as antigas de volta.
7. **Acompanhe** o consumo e os acessos nas semanas seguintes.

No WordPress, confira também os usuários administradores e a pasta `wp-content/mu-plugins`. São dois esconderijos que uma verificação de arquivos pode não apontar.

## Quando chamar o suporte

A Hostinger ajuda com a máquina, a rede e o painel. Para o que está instalado dentro do servidor, o painel oferece o assistente de IA da própria Hostinger.

## Artigos oficiais (em inglês)

- [Corrigir o status Error](https://www.hostinger.com/support/9453536-how-to-fix-the-status-error-on-vps-at-hostinger/)
- [Modo de emergência](https://www.hostinger.com/support/5726577-how-to-use-emergency-mode-on-your-vps-at-hostinger/)
- [O que fazer se a VPS foi invadida](https://www.hostinger.com/support/7161064-what-to-do-if-your-vps-has-been-hacked-at-hostinger/)
