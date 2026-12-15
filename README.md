# Como criar uma VPS na Hostinger

Guia em português, da compra ao site no ar, para quem nunca mexeu em servidor.

Uma **VPS** é um computador alugado, ligado o tempo todo em um data center, só seu. Nele você instala o que quiser: site, sistema, automação (n8n), banco de dados, agente de IA. Em troca dessa liberdade, quem cuida do que roda lá dentro é você. Este guia mostra como fazer isso com segurança.

## O caminho em 9 passos

| Passo | O que você faz | Guia |
|---|---|---|
| 1 | Compra o plano e faz a configuração inicial | [Comprar e configurar](01-comprar-e-configurar.md) |
| 2 | Escolhe o sistema que vem instalado | [Escolher o sistema](02-escolher-o-sistema.md) |
| 3 | Entra no servidor pela primeira vez | [Acessar o servidor](03-acessar-o-servidor.md) |
| 4 | Fecha as portas antes de publicar qualquer coisa | [Segurança](04-seguranca.md) |
| 5 | Liga o seu domínio ao servidor | [Domínio e DNS](05-dominio-e-dns.md) |
| 6 | Coloca o site no ar com o cadeado (HTTPS) | [Site no ar com SSL](06-site-no-ar-com-ssl.md) |
| 7 | Garante que dá para voltar atrás | [Backups e snapshots](07-backups-e-snapshots.md) |
| 8 | Acompanha memória, disco e processador | [Manutenção](08-manutencao.md) |
| 9 | Resolve quando algo trava | [Problemas comuns](09-problemas-comuns.md) |

**Quer que uma IA faça junto com você?** Veja [como conectar o seu assistente](10-usar-com-ia.md).

## Lista de conferência

- [ ] Plano comprado e configuração inicial feita
- [ ] Servidor na localização mais próxima dos seus clientes
- [ ] Primeiro acesso feito e sistema atualizado
- [ ] Chave SSH cadastrada e senha de root forte
- [ ] Firewall ativo, só com as portas 22, 80 e 443 liberadas
- [ ] Verificador de malware instalado
- [ ] Backup automático conferido no painel
- [ ] Domínio apontado para o IP do servidor
- [ ] Site abrindo com `https://`
- [ ] Cópia dos dados importantes guardada fora do servidor

## Cinco cuidados que evitam dor de cabeça

1. **Trocar o sistema operacional apaga tudo**, inclusive o snapshot.
2. **O snapshot dura 1 dia.** Ele serve para testar uma mudança, não como backup.
3. **Firewall ativo sem regra bloqueia tudo**, até você. Libere a porta 22 antes de ativar.
4. **Banco de dados nunca fica aberto para a internet.** Só o seu próprio sistema conversa com ele.
5. **Senha, chave privada e arquivo `.env` nunca vão para o GitHub** nem para uma conversa.

## Como usar com uma IA

Este repositório serve para você e para o seu assistente (Claude Code, Codex, Gemini e outros). O [AGENTS.md](AGENTS.md) indica ao agente a API e a documentação oficial da Hostinger e define quando ele precisa parar e pedir a sua confirmação.

O passo a passo para conectar e os pedidos prontos estão em [Usar com uma IA](10-usar-com-ia.md).

## Sobre este material

Guia independente, sem vínculo com a Hostinger. O texto é próprio e foi escrito com base na documentação oficial consultada entre outubro e dezembro de 2026. Cada capítulo termina com os links dos artigos originais, em inglês. Telas, planos e limites mudam: se houver diferença, vale o que está no site da Hostinger.

Achou algo desatualizado? Abra uma *issue* aqui no repositório.
