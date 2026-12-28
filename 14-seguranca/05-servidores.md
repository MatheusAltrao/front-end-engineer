# Servidores

## Em uma frase

Exponha o mínimo, atualize sempre, automatize a configuração e teste o backup.

## Hardening

Reduzir o que pode ser atacado. Os **CIS Benchmarks** trazem listas prontas por sistema.

1. Remover serviços e contas que não usa.
2. Firewall: negar entrada, liberar só o necessário.
3. SSH só por chave, sem root e sem senha.
4. Atualização automática de segurança.
5. Serviço rodando com usuário próprio, sem privilégio.
6. Logs enviados para fora da máquina.

```bash
# Ubuntu. Mantenha a sessão atual aberta e teste outra antes de sair.
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw limit OpenSSH
sudo ufw allow 80,443/tcp
sudo ufw enable

ssh-keygen -t ed25519 -C "voce@exemplo.com"
ssh-copy-id usuario@servidor

sudo apt install unattended-upgrades fail2ban
```

> **Cuidado:** Regras de `iptables` copiadas de tutoriais podem derrubar o servidor. Os esquecimentos mais comuns:
> - Não liberar conexões **já estabelecidas** e a interface local. As respostas de fora são bloqueadas.
> - Não liberar a porta **443**: o HTTPS fica fora do ar.
> - Não salvar as regras: elas somem ao reiniciar.
> - Esquecer do IPv6.
>
> O `ufw` cuida desses pontos.

Depois de confirmar o acesso por chave, em `/etc/ssh/sshd_config.d/10-seguro.conf`:

```
PasswordAuthentication no
PermitRootLogin no
```

## Automação

- **Ansible:** configura máquinas do mesmo jeito, sempre.
- **Terraform:** cria a infraestrutura a partir de código revisado.

Configuração manual se perde e ninguém sabe o que mudou.

## Backup 3-2-1

Três cópias, dois tipos de mídia, uma fora do local. Contra *ransomware*, uma delas **imutável** ou desconectada. Teste a restauração.

> **Atenção:** A regra 3-2-1 pede 2 **mídias** diferentes e 1 cópia externa, não só "2 locais".

## Zero Trust

Não confiar em ninguém só por estar na rede interna: verificar identidade, aparelho e permissão a cada acesso. Em resumo: aja como se já tivesse sido invadido.

## Resposta a incidente

Preparar, detectar, conter, eliminar, recuperar e aprender. Deixe definido **quem** decide e **como** avisar. No Brasil, a LGPD exige comunicar incidentes com risco relevante à ANPD e às pessoas afetadas.

## Nuvem: responsabilidade dividida

| Provedor | Você |
|---|---|
| Prédio, energia e acesso físico | Quem acessa e com que permissão |
| Hardware e virtualização | Criptografia e configuração dos serviços |
| Serviços básicos | Firewall, logs, seus dados e seu código |

Quanto mais gerenciado o serviço, menos sobra para você. **Dados e acessos são sempre seus.** Um bucket aberto por engano é erro do cliente, não da nuvem.

## Monitorar

| Ferramenta | Para |
|---|---|
| ELK (Elasticsearch, Logstash, Kibana) | Reunir e pesquisar logs |
| Prometheus + Grafana | Métricas e painéis |
| CloudWatch, Azure Monitor | O mesmo, dentro da nuvem |

Automatizar a configuração traz consistência, rapidez e menos erro humano. Nos logs, registre quem fez o quê e quando, **sem** senha, token ou dado pessoal. E crie alerta: log que ninguém lê não avisa.

## Para revisar

1. Que regras de firewall são esquecidas com mais frequência?
2. Por que testar outra sessão SSH antes de sair?
3. O que uma cópia imutável evita?

## Para aprofundar

- [SSH](https://cheatsheetseries.owasp.org/cheatsheets/SSH_Security_Cheat_Sheet.html)
- [Segmentação de rede](https://cheatsheetseries.owasp.org/cheatsheets/Network_Segmentation_Cheat_Sheet.html)
- [Logging](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)

---

← [OWASP Top 10](04-owasp-top-10.md) · [Índice](../README.md) · [Padrões e leis](06-padroes-e-leis.md) →
