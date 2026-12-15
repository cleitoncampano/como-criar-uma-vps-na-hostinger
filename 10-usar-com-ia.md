# 10. Usar com uma IA

[Anterior: problemas comuns](09-problemas-comuns.md) | [Início](README.md)

A Hostinger tem uma conexão oficial para assistentes de IA. Com ela, o agente consulta e configura a sua VPS em vez de só explicar o caminho.

Este repositório já traz o [AGENTS.md](AGENTS.md), um arquivo de instruções que diz ao agente onde está a documentação oficial, o que ele pode fazer e quando precisa parar e pedir a sua confirmação.

## 1. Baixe este guia

```bash
git clone https://github.com/cleitoncampano/como-criar-uma-vps-na-hostinger.git
cd como-criar-uma-vps-na-hostinger
```

Sem Git? Use o botão **Code > Download ZIP** no topo da página do repositório.

## 2. Conecte a sua conta da Hostinger

Rode o comando do assistente que você usa. O navegador abre para você entrar na sua conta, e nenhuma senha passa pela conversa.

**Claude Code**

```bash
claude mcp add --transport http hostinger https://mcp.hostinger.com
```

**Codex**

```bash
codex mcp add hostinger --url https://mcp.hostinger.com
codex mcp login hostinger
```

**Gemini CLI**

```bash
gemini mcp add --transport http hostinger https://mcp.hostinger.com
```

**VS Code**

```bash
code --add-mcp '{"name":"hostinger","type":"http","url":"https://mcp.hostinger.com"}'
```

**Cursor e outros:** adicione o endereço `https://mcp.hostinger.com` na configuração de MCP do programa.

Prefere não conectar a conta? Tudo bem. O agente também funciona só como guia, e você faz os cliques no painel.

## 3. Abra o assistente na pasta e peça

```text
Leia o AGENTS.md e os guias desta pasta.
Quero criar uma VPS na Hostinger para [o que você vai publicar].
Confira a documentação oficial antes de cada etapa e me conduza um passo por vez.
Antes de comprar, apagar ou mudar algo que possa tirar o site do ar, pare e me pergunte.
```

Outros pedidos úteis para quem já tem VPS:

```text
Faça uma revisão da minha VPS, só de leitura: firewall, backup, malware e consumo. Não altere nada.
```

```text
Meu site está lento. Veja o consumo da VPS, descubra a causa e me explique antes de mexer.
```

## Extras oficiais

- **Plugin para Claude Code:** roteiros prontos da própria Hostinger para criar, proteger, publicar e revisar uma VPS. Dentro do Claude Code:

  ```text
  /plugin marketplace add hostinger/claude-plugin
  /plugin install hostinger@hostinger
  ```

- **Linha de comando:** a ferramenta [`hostinger`](https://github.com/hostinger/api-cli) controla a conta pelo terminal. No Mac e no Linux com Homebrew: `brew install hostinger/tap/hostinger`.
- **n8n:** o [conector oficial](https://github.com/hostinger/api-n8n-node) usa a API dentro dos seus fluxos.
- **Terraform e Ansible:** para quem já automatiza servidores, há [módulo de Terraform](https://github.com/hostinger/terraform-provider-hostinger) e [coleção de Ansible](https://github.com/hostinger/ansible-collection-hostinger).

## Cuidados

- **O agente conectado age na sua conta de verdade**, inclusive em compras. Leia o que ele vai fazer antes de aprovar.
- Deixe aprovadas só as ações de leitura. Para mudar ou apagar, aprove uma por uma.
- Se precisar de um token da API, crie em [hPanel > API](https://hpanel.hostinger.com/profile/api), com data de validade. Ele vale como acesso à sua conta: não cole em conversa nem suba para o GitHub.
- Terminou de usar? Apague o token no mesmo lugar.

## Documentação oficial (em inglês)

- [Visão geral da API](https://docs.hostinger.com/api-reference/overview)
- [Conexão com assistentes de IA](https://docs.hostinger.com/hostinger-connector/overview)
- [Código do MCP oficial](https://github.com/hostinger/mcp)
- [Código do plugin para Claude Code](https://github.com/hostinger/claude-plugin)
