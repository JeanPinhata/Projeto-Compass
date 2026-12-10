# Programa de Bolsas Compass UOL: AWS & DevSecOps

![AWS](https://img.shields.io/badge/AWS-VPC%20%7C%20EC2%20%7C%20RDS%20%7C%20EFS%20%7C%20ALB-FF9900?logo=amazonaws&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Ubuntu%20%26%20Amazon%20Linux-FCC624?logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-Containers%20%26%20Compose-2496ED?logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-Web%20Server-009639?logo=nginx&logoColor=white)

Repositório de projetos e laboratórios práticos desenvolvidos durante o **Programa de Bolsas (PB) da Compass UOL** na trilha de **AWS e DevSecOps** (início em janeiro de 2025). Reúne documentação passo a passo, scripts de provisionamento/monitoramento, configurações Docker e evidências visuais de cada entrega.

---

## Projetos Incluídos

| Projeto | Descrição | Principais Tecnologias | Documentação |
| :--- | :--- | :--- | :--- |
| **Projeto 1** | Atividade de Linux PB Compass UOL (Jan 2025): provisionamento de VPC e instância EC2 Ubuntu na AWS, acesso SSH, hospedagem de página HTML com Nginx e monitoramento automatizado via Bash + `cron` com alertas por Webhook no Discord. | AWS (VPC, EC2, Security Groups), Ubuntu Linux, Nginx, Bash, `cron`, Discord Webhook | [Acessar Projeto 1](Projeto_1/README.md) |
| **Projeto 2** | Lista prática de exercícios de Docker (níveis fácil ao avançado): execução de containers Nginx e Ubuntu, volumes, gerenciamento de ciclo de vida, criação de `Dockerfile` (ex.: aplicação Python/Flask) e automação com scripts. | Docker, Nginx, Ubuntu, Python/Flask, Bash | [Acessar Projeto 2](Projeto_2/README.md) |
| **Projeto 3** | Arquitetura escalável e de alta disponibilidade para WordPress na AWS utilizando VPC com sub-redes públicas e privadas, NAT Gateway, Amazon RDS (MySQL), Amazon EFS, EC2 com Docker Compose, Application Load Balancer (ALB) e Auto Scaling Group (ASG). | AWS (VPC, NAT Gateway, RDS, EFS, EC2, ALB, ASG), Docker Compose, WordPress, Bash (`userdata.sh`) | [Acessar Projeto 3](Projeto_3/README.md) |

---

## Arquitetura do Projeto 3 (WordPress Escalável na AWS)

```mermaid
flowchart TB
    Internet["Internet"] --> ALB["Application Load Balancer (Sub-redes Públicas)"]
    ALB --> ASG["Auto Scaling Group — Instâncias EC2 (Docker + WordPress)"]
    ASG --> EFS["Amazon EFS (Armazenamento Compartilhado /wordpress)"]
    ASG --> RDS["Amazon RDS (MySQL Gerenciado)"]
    ASG --> NAT["NAT Gateway (Saída para Internet)"]
```

---

## Estrutura do Repositório

```text
Projeto-Compass/
├── README.md                                  # Visão geral e índice dos projetos
├── Projeto_1/
│   ├── README.md                              # Guia ilustrado completo (VPC, EC2, Nginx, Discord)
│   ├── Script Automação Discord.txt           # Script Bash de health check e reinício do Nginx
│   ├── Script HTML.txt                        # Página HTML servida pelo Nginx
│   ├── scripty configuração nginx.txt         # Bloco de servidor Nginx (porta 80)
│   ├── LICENSE                                # Licença MIT aplicada ao Projeto 1
│   └── imagens/                               # Capturas de tela do console AWS e testes
├── Projeto_2/
│   └── README.md                              # Resolução comentada da lista de exercícios Docker
└── Projeto_3/
    ├── README.md                              # Guia ilustrado completo da arquitetura WordPress na AWS
    ├── docker-compose.yml                     # Serviço WordPress conteinerizado conectado ao RDS
    ├── userdata.sh                            # Script de bootstrap EC2 (Docker, EFS, docker-compose)
    └── imagens/                               # Capturas de tela da configuração na AWS
```

---

## Como Utilizar os Artefatos

Cada subdiretório é autocontido e traz seu próprio passo a passo detalhado:

1. **Projeto 1 ([Projeto_1/README.md](Projeto_1/README.md))**: substitua os placeholders em [Script Automação Discord.txt](Projeto_1/Script%20Automação%20Discord.txt) (`WEBHOOK_URL`) e [scripty configuração nginx.txt](Projeto_1/scripty%20configuração%20nginx.txt) (`server_name`) antes de aplicá-los na instância EC2.
2. **Projeto 2 ([Projeto_2/README.md](Projeto_2/README.md))**: requer Docker instalado localmente para executar os comandos e exercícios descritos.
3. **Projeto 3 ([Projeto_3/README.md](Projeto_3/README.md))**: antes de usar [Projeto_3/docker-compose.yml](Projeto_3/docker-compose.yml) e [Projeto_3/userdata.sh](Projeto_3/userdata.sh), preencha as variáveis de banco de dados (`WORDPRESS_DB_HOST`, `WORDPRESS_DB_USER`, `WORDPRESS_DB_PASSWORD`, `WORDPRESS_DB_NAME`), o volume EFS e o comando de montagem do EFS no `userdata.sh`.

---

## Observações e Limitações

- Os artefatos de infraestrutura foram construídos majoritariamente via Console AWS (documentados com capturas de tela) e scripts shell/Compose de apoio.
- Em [Projeto_3/userdata.sh](Projeto_3/userdata.sh), a linha de montagem do EFS é mantida como placeholder (`Colocar aqui o mount do EFS`) e o `docker-compose.yml` contém valores genéricos que devem ser parametrizados antes do provisionamento.

### Sugestões de Evolução (Trabalho Futuro)

- Converter a infraestrutura dos Projetos 1 e 3 em Infraestrutura como Código (IaC) com Terraform ou AWS CloudFormation.
- Externalizar as credenciais do `docker-compose.yml` via AWS Secrets Manager ou AWS Systems Manager Parameter Store.

---

## Autor

Jean Alex Firmino Pinhata — https://github.com/JeanPinhata

## Licença

Nenhum arquivo de licença está incluído na raiz deste repositório atualmente. O subdiretório `Projeto_1` inclui uma licença MIT específica em [Projeto_1/LICENSE](Projeto_1/LICENSE).
