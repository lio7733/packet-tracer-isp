# ISP Network Project

Simulação de um provedor de internet utilizando Cisco Packet Tracer.

## Descrição

Este projeto demonstra a implementação de uma infraestrutura básica de ISP (Internet Service Provider), permitindo comunicação entre uma rede privada e uma rede pública utilizando NAT/PAT, DHCP e roteamento estático.

O objetivo é simular como um cliente residencial ou corporativo acessa serviços externos através de um provedor.

---

## Tecnologias e Conceitos Utilizados

- IPv4
- DHCP
- NAT/PAT
- Static Routing
- HTTP Server
- Client-Server Communication
- Switching
- Routing

---

## Estrutura do Projeto

```text
packet-tracer-isp/
├── isp-network-project.pkt
├── README.md
├── images/
│   └── topology.png
└── configs/
    ├── R1.txt
    └── R2.txt
```

---

## Endereçamento IP

### LAN do Cliente
| Dispositivo | IP |
|---|---|
| Gateway | 192.168.10.1 |
| Rede | 192.168.10.0/24 |

### Link Público ISP
| Dispositivo | IP |
|---|---|
| R1 | 200.10.10.1 |
| R2 | 200.10.10.2 |

### Rede do ISP
| Dispositivo | IP |
|---|---|
| Gateway ISP | 8.8.8.1 |
| Web Server | 8.8.8.10 |
| PC2 | 8.8.8.20 |

---

## Funcionalidades

- Distribuição automática de IP via DHCP
- Tradução de endereços usando NAT/PAT
- Comunicação entre redes privadas e públicas
- Acesso a servidor HTTP
- Testes de conectividade utilizando ping

---

## Testes Realizados

### Conectividade
- Ping entre cliente e ISP
- Ping para servidor web
- Comunicação entre hosts

### Navegação HTTP
- Acesso ao servidor web via navegador

---

## Comandos Utilizados

### Verificação de Interfaces

```cisco
show ip interface brief
```

### Tabela de Rotas

```cisco
show ip route
```

### NAT

```cisco
show ip nat translations
show ip nat statistics
```

---

## Objetivo Educacional

Este laboratório foi desenvolvido para prática de:

- Configuração de roteadores Cisco
- Conceitos de internet e provedores
- Endereçamento IP
- Serviços de rede
- Troubleshooting básico

---

## Software Utilizado

- Cisco Packet Tracer

---

## Autor

Projeto desenvolvido para estudos de redes e infraestrutura.