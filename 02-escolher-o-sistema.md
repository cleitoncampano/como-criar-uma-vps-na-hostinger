# 2. Escolher o sistema

[Anterior: comprar](01-comprar-e-configurar.md) | [Início](README.md) | [Próximo: acessar o servidor](03-acessar-o-servidor.md)

## Escolha rápida

| O que você quer | O que escolher |
|---|---|
| Rodar n8n | Ubuntu 24.04 com n8n |
| Vários aplicativos no mesmo servidor | Ubuntu 24.04 com Docker |
| Publicar projetos por uma tela, sem muito terminal | Coolify, Dokploy ou Easypanel |
| Hospedar vários sites | CloudPanel, CyberPanel ou HestiaCP |
| Um WordPress | WordPress já instalado |
| Aprender ou controlar tudo | Ubuntu puro |

**Na dúvida, fique no Ubuntu 24.04.** É amigável para iniciantes, tem muito material de ajuda e é a versão com mais aplicativos prontos na Hostinger.

## Os tipos de instalação

- **Sistema puro (Plain OS):** vem limpo, e você instala o resto.
- **Com painel (Control Panel):** traz uma tela para administrar sites. É mais fácil para começar. cPanel, Plesk, DirectAdmin e Webuzo exigem licença paga à parte.
- **Aplicativo (Application):** já vem com um programa pronto, como WordPress ou n8n.
- **Docker:** cada aplicativo roda isolado, em uma "caixa" separada. Libera o Docker Manager, que instala aplicativos de um catálogo pelo próprio painel.

## E os outros sistemas?

| Sistema | Quando faz sentido |
|---|---|
| Ubuntu | Primeira VPS e uso geral |
| Debian | Prioridade para estabilidade, com programas menos recentes |
| AlmaLinux ou Rocky Linux | Quem vem do CentOS ou usa cPanel |
| CloudLinux | Quem revende hospedagem (licença paga) |

## Trocar depois

Dá para trocar a qualquer momento em **OS & Panel > Operating System > Change OS**.

> **Atenção:** trocar ou reinstalar o sistema **apaga todos os dados e o snapshot**. Baixe antes o que for importante.

Os backups automáticos continuam guardados. Mas restaurar um backup antigo traz de volta também o sistema que estava instalado naquela data.

## Para quem vai automatizar

- O **Cloud-Init** já vem instalado e configura rede e acesso no primeiro boot. Não remova: o servidor pode perder a conexão.
- O painel não tem campo para rodar um script próprio na instalação. Para isso, use a API da Hostinger com scripts de pós-instalação ([endereços no AGENTS.md](AGENTS.md)).

## Artigos oficiais (em inglês)

- [Sistemas disponíveis](https://www.hostinger.com/support/1583571-what-are-the-available-operating-systems-for-vps-at-hostinger/)
- [Qual sistema escolher](https://www.hostinger.com/support/8999382-what-vps-operating-system-to-choose-at-hostinger/)
- [Como trocar o sistema](https://www.hostinger.com/support/4965922-how-to-change-the-operating-system-of-your-vps-at-hostinger/)
- [Cloud-Init](https://www.hostinger.com/support/9553229-understanding-cloud-init-on-hostinger-vps/)
