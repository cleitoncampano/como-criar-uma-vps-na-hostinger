# 8. Manutenção

[Anterior: backups](07-backups-e-snapshots.md) | [Início](README.md) | [Próximo: problemas comuns](09-problemas-comuns.md)

## Rotina simples

| Quando | O que fazer |
|---|---|
| Toda semana | Atualizar o sistema e olhar o consumo no painel |
| Todo mês | Conferir backup, espaço em disco e verificador de malware |
| Antes de mudar algo | Criar um snapshot |

## Ver o consumo

Em **Backups & Monitoring > Server Usage** há gráficos de processador, memória, disco e tráfego. Os horários estão em GMT+0: para o horário de Brasília, tire 3 horas.

Pico de vez em quando é normal. Preocupe-se quando o gráfico fica alto o tempo todo.

## Disco cheio

```bash
# Quanto sobra
df -h

# Quais pastas ocupam mais
du -sh /* 2>/dev/null | sort -rh | head -20

# Registros (logs) costumam ser os culpados
du -sh /var/log/* | sort -rh | head -10
```

Descubra o que é antes de apagar.

## Memória no limite

O **SWAP** usa um pedaço do disco como memória reserva. É mais lento que a memória de verdade, mas ajuda o servidor a não derrubar programas em um pico.

Veja se já existe com `swapon --show`. Se não aparecer nada, crie 2 GB:

```bash
fallocate -l 2G /swapfile
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab
```

Para o sistema só usar essa reserva quando precisar de verdade:

```bash
echo 'vm.swappiness=10' > /etc/sysctl.d/99-swap.conf
sysctl --system
```

Confira com `free -h`. Se o SWAP vive cheio, o servidor precisa de mais memória.

## Servidor lento: os créditos de CPU

Todos os planos de VPS funcionam com **créditos de CPU**. Pense em uma bateria:

- usando **menos de 30%** do processador, ela carrega;
- usando **mais de 30%**, ela gasta;
- cheia, aguenta cerca de **3 horas seguidas a 100%**;
- vazia, o servidor cai para **20% da capacidade** até recarregar um pouco.

Ou seja, a VPS pode ficar lenta mesmo sem o gráfico bater em 100%. A volta é automática quando o uso baixa. Não há nada para ligar ou desligar.

Para descobrir quem está gastando, rode `top` (saia com a tecla `q`). Programa desconhecido usando muito processador pode ser invasão: veja o [capítulo 9](09-problemas-comuns.md#o-servidor-foi-invadido).

## Subir de plano

Em **VPS**, clique nos três pontos ao lado do servidor e em **Upgrade**.

- Leva até 10 minutos, e arquivos e configurações continuam iguais.
- Não dá para comprar só memória ou só disco. Muda o plano inteiro.
- O KVM 8 é o maior. Acima dele, só com mais de uma VPS.

Suba de plano quando o consumo alto for constante, depois de descartar programa travado ou invasão.

## Enviar e-mail pelo servidor

A Hostinger **não bloqueia a porta 25**, mas limita o envio a **5 e-mails por minuto**. Para confirmação de compra, recuperação de senha ou campanha, prefira um serviço próprio de envio. Além do limite, e-mail saindo direto de uma VPS cai mais fácil no spam.

Se a porta 25 não funcionar, olhe primeiro as regras do seu firewall.

## Artigos oficiais (em inglês)

- [Ver o uso de recursos](https://www.hostinger.com/support/4725768-how-to-check-vps-resources-usage-at-hostinger/)
- [Configurar SWAP](https://www.hostinger.com/support/8124185-how-to-set-up-swap-on-hostinger-vps/)
- [Créditos de CPU](https://www.hostinger.com/support/how-cpu-credits-work-on-hostinger-vps/)
- [Subir de plano](https://www.hostinger.com/support/1583229-how-to-upgrade-a-vps-server-at-hostinger/)
- [Porta 25 e envio de e-mail](https://www.hostinger.com/support/7854530-is-smtp-port-25-blocked-on-hostinger-vps/)
