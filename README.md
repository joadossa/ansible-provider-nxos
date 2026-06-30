# Ansible NX-OS vPC Lab

Lab Ansible para configurar Cisco NX-OS com:

- N9K-1 e N9K-2 como par vPC
- Ethernet1/3 como vPC peer-keepalive Layer 3
- Port-channel10 como vPC peer-link usando Ethernet1/4 e Ethernet1/5
- Port-channel101 para N9K-3
- Port-channel102 para N9K-4
- VLAN 10 USERS
- SVI VLAN 10 no par vPC
- HSRP VLAN 10 com VIP 172.16.0.1
- Access ports para PC-1 e PC-2

## Topologia logica

```text
N9K-1 Eth1/3 <------ keepalive L3 ------> Eth1/3 N9K-2
N9K-1 Eth1/4 <------ peer-link Po10 ----> Eth1/4 N9K-2
N9K-1 Eth1/5 <------ peer-link Po10 ----> Eth1/5 N9K-2

N9K-1 Eth1/1 ---- Po101/vPC101 ---- Eth1/1 N9K-3
N9K-2 Eth1/1 ---- Po101/vPC101 ---- Eth1/2 N9K-3

N9K-1 Eth1/2 ---- Po102/vPC102 ---- Eth1/1 N9K-4
N9K-2 Eth1/2 ---- Po102/vPC102 ---- Eth1/2 N9K-4

N9K-3 Eth1/3 ---- PC-1 VLAN 10
N9K-4 Eth1/3 ---- PC-2 VLAN 10
```

## Enderecos usados

| Switch | Ansible SSH | Keepalive Eth1/3 | SVI VLAN 10 | HSRP Priority |
|---|---:|---:|---:|---:|
| N9K-1 | 10.0.2.250 | 172.16.0.1/30 | 172.16.0.2/24 | 110 |
| N9K-2 | 10.0.2.251 | 172.16.0.2/30 | 172.16.0.3/24 | 100 |
| N9K-3 | 10.0.2.252 | - | - | - |
| N9K-4 | 10.0.2.253 | - | - | - |

Observacao: o keepalive usa a VRF `VPC-KA`. Por isso os IPs 172.16.0.1/30 e 172.16.0.2/30 podem coexistir com a VLAN 10 no default VRF.

## Preparar ambiente

```bash
cd ~/projects/ansible-nxos-vpc
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install ansible-core ansible-pylibssh
ansible-galaxy collection install -r requirements.yml
```

## Ordem de execucao

```bash
ansible-playbook playbooks/01_test_access.yml
ansible-playbook playbooks/02_backup.yml
ansible-playbook playbooks/03_config_lab.yml
ansible-playbook playbooks/04_validate.yml
```

## Comandos manuais de validacao

```bash
show vpc
show vpc peer-keepalive
show ip interface brief vrf VPC-KA
show port-channel summary
show interface trunk
show hsrp brief
show vlan brief
```

## Observacao importante

A Ethernet1/3 no N9K-1 e N9K-2 esta reservada para o keepalive Layer 3. Ela nao deve fazer parte do Po10 peer-link.
