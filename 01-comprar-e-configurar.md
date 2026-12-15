# 1. Comprar e configurar

[Início](README.md) | [Próximo: escolher o sistema](02-escolher-o-sistema.md)

## VPS é para você?

| Situação | Melhor caminho |
|---|---|
| Um site simples, sem vontade de cuidar de servidor | Hospedagem comum |
| n8n, sistema próprio, agente de IA, Docker, vários projetos | VPS |
| Precisa de Node.js, Python, PostgreSQL ou de acesso total | VPS |

A VPS da Hostinger é **autogerenciada**. A empresa cuida da máquina, da rede e do painel. O que está instalado dentro do servidor é responsabilidade sua.

## Comprar

1. Abra a [página de VPS da Hostinger](https://www.hostinger.com/vps-hosting) e escolha o plano por memória, processador e disco.
2. Finalize o pagamento.
3. No painel da Hostinger, abra **VPS** e clique em **Setup** (configurar).
4. Escolha a **localização do servidor**. Quanto mais perto dos seus clientes, mais rápido responde.
5. Escolha o **sistema operacional** ([capítulo 2](02-escolher-o-sistema.md)).
6. Crie uma **senha de root** forte e guarde em um gerenciador de senhas. O painel não mostra essa senha depois.
7. Se já tiver uma chave SSH, cadastre agora. Se não tiver, dá para fazer no [capítulo 3](03-acessar-o-servidor.md).

**Na dúvida sobre o tamanho**, comece pelo menor plano que atende ao seu projeto. Dá para subir de plano depois sem perder arquivos.

## Quanto tempo demora

Em geral, alguns minutos. Pode demorar mais se o pagamento estiver em análise, se o sistema escolhido vier com painel ou aplicativo, ou em horário de muita procura.

## Onde fica cada coisa no painel

Em **VPS**, clique em **Manage** (gerenciar) ao lado do servidor:

| Preciso de | Vá em |
|---|---|
| IP, usuário e comando de acesso | Overview |
| Terminal pelo navegador | Overview > Web Console |
| Reiniciar, parar, renovar ou subir de plano | Overview |
| Trocar a senha de root, resetar firewall ou SSH | Settings |
| Chaves SSH | Settings > SSH keys |
| Modo de emergência | Settings > Emergency mode |
| Trocar ou reinstalar o sistema | OS & Panel > Operating System |
| Backups e snapshot | Backups & Monitoring > Snapshots & Backups |
| Consumo do servidor | Backups & Monitoring > Server Usage |
| Andamento de uma ação | Backups & Monitoring > Latest Actions |
| Firewall e verificador de malware | Security |
| Aplicativos em Docker | Docker Manager |

Os nomes podem aparecer em português, conforme o idioma da sua conta.

## Bom saber

- Cada VPS tem **um único endereço IP dedicado**, e não dá para comprar outro para o mesmo servidor. Um IP atende vários sites; só quem precisa de IPs diferentes precisa de mais de uma VPS.
- **Vindo da hospedagem comum?** A mudança é manual: baixe os arquivos e o banco de dados, compre a VPS e envie tudo para ela. Só desligue a hospedagem antiga depois de testar a nova.

## Artigos oficiais (em inglês)

- [O que é a VPS da Hostinger](https://www.hostinger.com/support/8852150-what-is-a-self-managed-vps-at-hostinger/)
- [Como comprar](https://www.hostinger.com/support/1583582-how-and-why-to-purchase-vps-hosting-at-hostinger/)
- [Quanto tempo leva para ficar pronta](https://www.hostinger.com/support/8852211-how-soon-will-your-vps-be-set-up-and-ready-for-use-at-hostinger/)
- [O painel da VPS](https://www.hostinger.com/support/5726606-how-to-use-the-vps-dashboard-in-hostinger/)
- [Como achar o IP](https://www.hostinger.com/support/5139756-how-to-find-your-vps-ip-address-at-hostinger/)
