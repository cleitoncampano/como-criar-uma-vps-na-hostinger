# 7. Backups e snapshots

[Anterior: site no ar com SSL](06-site-no-ar-com-ssl.md) | [Início](README.md) | [Próximo: manutenção](08-manutencao.md)

## Qual é a diferença

| | Backup automático | Snapshot |
|---|---|---|
| Quem cria | A Hostinger, sozinha | Você, quando quiser |
| Frequência | Semanal, ou diário pagando à parte | Na hora |
| Quantos ficam guardados | Até 2 semanais e 2 diários | 1 (o novo apaga o anterior) |
| Quanto dura | Até ser trocado por um mais novo | **1 dia** |
| Para que serve | Proteção contínua | Desfazer uma mudança que deu errado |

## Rotina recomendada

1. **Confira se o backup semanal está ativo.** Ele vem ligado. Fica em **Backups & Monitoring > Snapshots & Backups > Manage Schedule**.
2. **Crie um snapshot antes de qualquer mudança arriscada**, como uma atualização grande.
3. **Guarde uma cópia fora do servidor.** O painel não deixa baixar o backup, então copie os arquivos importantes por SFTP.

Se os dados mudam todo dia (vendas, cadastros, atendimentos), vale pagar o backup diário ou montar uma cópia diária própria.

### Copiar o banco de dados

Copie o banco por um comando próprio, e não a pasta dele:

```bash
# PostgreSQL
sudo -u postgres pg_dump nome_do_banco > /root/banco-$(date +%F).sql

# MySQL
mysqldump -u root -p nome_do_banco > /root/banco-$(date +%F).sql
```

Depois baixe o arquivo para o seu computador por SFTP.

## Restaurar

1. Em **Snapshots & Backups**, ache a data e clique em **Restore**.
2. Espere. Pode levar de 10 minutos a algumas horas, com o servidor travado.
3. Acompanhe em **Backups & Monitoring > Latest Actions**.

> **Restaurar substitui tudo o que está no servidor** pelo que havia naquela data, e não dá para cancelar no meio. Baixe antes o que foi criado depois do backup.

Restaurar um backup também apaga o snapshot existente.

## Terminou e o painel continua travado?

1. Abra o painel em uma janela anônima.
2. Reinicie a VPS.
3. Se não resolver, use o [modo de emergência](09-problemas-comuns.md#modo-de-emergência).

## Artigos oficiais (em inglês)

- [Backups e snapshots](https://www.hostinger.com/support/1583232-how-to-back-up-or-restore-a-vps-at-hostinger/)
