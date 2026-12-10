# Automação de Servidores Linux com Ansible

Ambiente com múltiplos servidores Linux configurado de forma **padronizada, segura e reproduzível** com Ansible, usando Infraestrutura como Código.

## O problema

Imagine uma empresa com 20 servidores Linux. Configurar cada máquina manualmente é demorado, repetitivo e sujeito a erros. Este projeto resolve isso com uma automação que aplica as mesmas configurações em todos os servidores com **um único comando**.

## Arquitetura

| VM | IP (rede privada) | Função |
|---|---|---|
| `controller` | 192.168.56.10 | Nó de controle (Ansible) |
| `web01` | 192.168.56.11 | Servidor web (Nginx) |
| `db01` | 192.168.56.12 | Banco de dados (PostgreSQL) |

Cada VM tem duas placas de rede: **NAT** (acesso à internet) e **Host-only** (rede privada com IPs fixos).

![Diagrama da arquitetura](images/diagrama.svg)

## Tecnologias

VirtualBox, Ubuntu Server 26.04 LTS, OpenSSH, Ansible, YAML, Bash, Nginx, PostgreSQL, systemd, UFW, Ansible Vault, chaves SSH, Git e GitHub.

## Estrutura do projeto

![Estrutura](images/01-estrutura.png)

- `roles/common`: pacotes básicos, timezone e usuário administrativo
- `roles/security`: firewall UFW e SSH seguro
- `roles/nginx`: servidor web
- `roles/postgresql`: banco de dados
- `playbooks/site.yml`: aplica tudo
- `playbooks/legado/`: primeiros playbooks, antes da refatoração em roles

## Inventário em grupos

Os servidores são organizados em grupos. Para escalar para 20 máquinas, basta acrescentar linhas em `[web]` ou `[db]`.

![Inventário](images/02-inventario.png)

## Execução

Um único comando configura todos os servidores:

```bash
ansible-playbook playbooks/site.yml -K
```

O resultado mostra `failed=0` e `changed=0`: a automação é **idempotente**, ou seja, só altera o que está diferente do estado desejado.

![Resultado](images/03-site-recap.png)

## Segurança (hardening)

- **UFW** com política de bloqueio na entrada; HTTP (80) e PostgreSQL (5432) liberados **apenas para a rede interna** `192.168.56.0/24`
- **SSH somente com chave**, sem login de root e com `MaxAuthTries 3`
- **Ansible Vault** para cifrar as senhas, que ficam no repositório sem exposição

![Segurança](images/04-seguranca.png)

## Serviços funcionando

![Serviços](images/05-servicos.png)

## Como reproduzir

1. Criar 3 VMs Ubuntu Server com duas placas de rede (NAT e Host-only) e IPs fixos via Netplan
2. Instalar o Ansible na controller e distribuir a chave SSH
3. Criar o arquivo `.vault_pass` com a senha do Vault (não versionado)
4. Executar `ansible-playbook playbooks/site.yml -K`

## Desafios e soluções

- **IPs duplicados:** as três VMs receberam o mesmo IP e o ping falhava com `Destination Host Unreachable`. Diagnosticado com `ip -br a` e corrigido no Netplan.
- **Teclado do console da VM:** símbolos não saíam. Solução: acessar as VMs por SSH com redirecionamento de portas do VirtualBox.
- **`group_vars` não encontrado:** o `ansible-playbook` não lia as variáveis do Vault. Solução: mover a pasta para junto do inventário.
- **Roles não encontradas:** resolvido com `roles_path` no `ansible.cfg`.
- **Módulo do PostgreSQL:** o parâmetro `priv` não existe mais na versão instalada. Troquei por `owner` no banco.
- **Escuta do PostgreSQL:** `Connection refused` porque o serviço não reiniciou após a mudança de configuração. Resolvido com `flush_handlers`.
- **Segredos:** senhas ficam cifradas com Ansible Vault; chaves e `.vault_pass` estão no `.gitignore`.

## Aprendizados

Infraestrutura como código, idempotência, organização em roles, hardening básico de Linux e gestão segura de segredos.
