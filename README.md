# ☁️ TechCommerce Serverless — Event-Driven Architecture na AWS

![AWS Cloud](https://img.shields.io/badge/AWS-Cloud_Serverless-FF9900?style=for-the-badge)
![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![AWS Lambda](https://img.shields.io/badge/AWS_Lambda-4_Functions-FF9900?style=for-the-badge)
![Amazon EventBridge](https://img.shields.io/badge/Amazon_EventBridge-EDA-E7157B?style=for-the-badge)
![Amazon S3](https://img.shields.io/badge/Amazon_S3-Lifecycle_%26_AES256-569A31?style=for-the-badge)
![IaC CloudFormation](https://img.shields.io/badge/IaC-CloudFormation_%26_Serverless-232F3E?style=for-the-badge&logo=serverless&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

Arquitetura **100% Serverless e Orientada a Eventos (EDA)** projetada e implantada na **Amazon Web Services (AWS)** para automatizar o processamento de pedidos, análise antifraude/estoque, notificações operacionais em tempo real e geração agendada de relatórios de vendas na plataforma de e-commerce **TechCommerce**.

> 🎥 **[Assista à Demonstração em Tempo Real no Console da AWS (YouTube — 4 min)](https://www.youtube.com/watch?v=ptYKxoZtsGo)**

---

## 📌 Visão Geral e Problema Resolvido

Em operações de e-commerce com fortes picos sazonais (_Black Friday_, Natal e promoções relâmpago), arquiteturas tradicionais acopladas e baseadas em servidores dedicados sofrem com:

1. **Gargalos de escalabilidade** durante picos repentinos de pedidos;
2. **Custos fixos elevados** mantendo máquinas ociosas 24/7 fora do horário de pico;
3. **Atrasos e falhas humanas** na validação de pedidos, comunicação entre equipes de Logística/Atendimento e consolidação diária de relatórios financeiros.

Esta solução substitui servidores dedicados por **4 funções AWS Lambda independentes (`Python 3.12`)**, orquestradas por **4 regras no Amazon EventBridge** (3 reativas a eventos de domínio em tempo real e 1 programada via expressão `cron`), integradas ao **Amazon S3**, **Amazon SNS**, **AWS IAM** e **Amazon CloudWatch**.

---

## 🏗️ Arquitetura da Solução na AWS

```mermaid
flowchart LR
    subgraph Produtores["Fontes de Eventos e Gatilhos"]
        Checkout["🛒 Plataforma E-Commerce<br/>(Checkout de Pedidos)"]
        Scheduler["⏰ EventBridge Scheduler<br/>cron(0 3 * * ? *)"]
    end

    subgraph EventBridge["Amazon EventBridge (Barramento Serverless)"]
        Bus(("🔀 Event Bus<br/>(Regras JSON)"))
    end

    subgraph Compute["Camada Serverless — AWS Lambda (Python 3.12)"]
        L1["λ TechCommerce-1<br/>ValidadorPedidos"]
        L2["λ TechCommerce-2<br/>AtualizadorStatus"]
        L3["λ TechCommerce-3<br/>NotificadorEquipes"]
        L4["λ TechCommerce-4<br/>GeradorRelatoriosVendas"]
    end

    subgraph Servicos["Armazenamento, Notificação e Observabilidade"]
        S3[("🪣 Amazon S3 Bucket<br/>• transacoes/*.json<br/>• relatorios/*.json e .csv<br/>(Lifecycle: Standard ➔ IA ➔ Glacier)")]
        SNS(["📣 Amazon SNS Topic<br/>TechCommerce-Notificacoes<br/>(E-mail Logística e Atendimento)"])
        CW["📊 Amazon CloudWatch<br/>Logs & Métricas em Tempo Real"]
        IAM["🔐 AWS IAM Role<br/>Menor Privilégio (Least Privilege)"]
    end

    Checkout -- "1. Evento: OrderCreated" --> Bus
    Bus -- "Rule 1 (OrderCreated)" --> L1
    L1 -- "2. Emite: OrderValidated<br/>ou OrderRejected" --> Bus
    Bus -- "Rule 2 (OrderValidated)" --> L2
    L2 -- "3a. Grava Transação" --> S3
    L2 -- "3b. Emite: OrderStatusUpdated" --> Bus
    Bus -- "Rule 3 (OrderStatusUpdated /<br/>OrderRejected)" --> L3
    L3 -- "4. Publica Alerta (sns:Publish)" --> SNS

    Scheduler -- "Disparo Programado Cron" --> L4
    L4 -- "Lê transacoes/ e<br/>Grava relatorios/" --> S3
    L4 -- "Envia Resumo de Vendas" --> SNS

    L1 -.-> CW
    L2 -.-> CW
    L3 -.-> CW
    L4 -.-> CW
    IAM -. "Concede Permissões Restritas" .- Compute
```

---

## 🔄 Fluxograma de Automação (Tempo Real + Batch Agendado)

```mermaid
flowchart TD
    subgraph FluxoA["FLUXO A — Automação Orientada a Eventos da Aplicação (Tempo Real)"]
        A1([Cliente finaliza pedido no E-Commerce]) --> A2["Publica evento JSON no Amazon EventBridge<br/>source: com.techcommerce.orders<br/>detail-type: OrderCreated"]
        A2 --> A3["Regra 1 (TechCommerce-Rule-1-OrderCreated)<br/>aciona λ TechCommerce-1-ValidadorPedidos"]
        A3 --> A4{"Itens válidos, Estoque OK<br/>e Score Antifraude <= 80?"}

        A4 -- "SIM (Aprovado)" --> A5["Publica evento no EventBridge:<br/>detail-type: OrderValidated"]
        A5 --> A6["Regra 2 (TechCommerce-Rule-2-OrderValidated)<br/>aciona λ TechCommerce-2-AtualizadorStatus"]
        A6 --> A7["Persiste transação atualizada no Amazon S3<br/>(transacoes/order_id.json)<br/>Status: AGUARDANDO_SEPARACAO_LOGISTICA"]
        A7 --> A8["Publica evento no EventBridge:<br/>detail-type: OrderStatusUpdated"]

        A4 -- "NÃO (Rejeitado)" --> A9["Publica evento no EventBridge:<br/>detail-type: OrderRejected"]

        A8 --> A10["Regra 3 (TechCommerce-Rule-3-NotificarEquipes)<br/>aciona λ TechCommerce-3-NotificadorEquipes"]
        A9 --> A10
        A10 --> A11(["Publica alerta no Amazon SNS (sns:Publish)<br/>Envia e-mail em tempo real para Logística e Atendimento"])
    end

    subgraph FluxoB["FLUXO B — Automação Baseada em Agendamento Programado (Batch Serverless)"]
        B1(["Gatilho Temporal no EventBridge<br/>Regra 4: cron(0 3 * * ? *)"]) --> B2["Aciona automaticamente<br/>λ TechCommerce-4-GeradorRelatoriosVendas"]
        B2 --> B3["Lista e lê os arquivos de transações<br/>no Bucket Amazon S3 (transacoes/*.json)"]
        B3 --> B4["Calcula indicadores consolidados:<br/>Total de Pedidos, Receita Bruta e Ticket Médio"]
        B4 --> B5["Grava relatórios consolidados no Amazon S3:<br/>• relatorios/relatorio_vendas_data.json<br/>• relatorios/relatorio_vendas_data.csv"]
        B5 --> B6(["Publica resumo executivo no Amazon SNS<br/>Notificando conclusão do relatório por e-mail"])
    end
```

---

## ⚙️ Catálogo de Regras no Amazon EventBridge e Microsserviços Lambda

| Regra no EventBridge                        | Tipo de Gatilho      | Padrão / Expressão                                                                     | Função AWS Lambda Acionada               | Responsabilidade                                                                                                                                  |
| :------------------------------------------ | :------------------- | :------------------------------------------------------------------------------------- | :--------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------ |
| `TechCommerce-Rule-1-OrderCreated`          | Evento de Domínio    | `source: com.techcommerce.orders`<br/>`detail-type: OrderCreated`                      | `TechCommerce-1-ValidadorPedidos`        | Valida itens, disponibilidade de estoque por SKU e `fraud_risk_score <= 80`. Emite `OrderValidated` ou `OrderRejected`.                           |
| `TechCommerce-Rule-2-OrderValidated`        | Evento de Domínio    | `source: com.techcommerce.orders`<br/>`detail-type: OrderValidated`                    | `TechCommerce-2-AtualizadorStatus`       | Atualiza status para `AGUARDANDO_SEPARACAO_LOGISTICA`, persiste em `transacoes/<order_id>.json` no S3 e emite `OrderStatusUpdated`.               |
| `TechCommerce-Rule-3-NotificarEquipes`      | Evento de Domínio    | `source: com.techcommerce.orders`<br/>`detail-type: OrderStatusUpdated, OrderRejected` | `TechCommerce-3-NotificadorEquipes`      | Publica alertas operacionais e antifraude no tópico **Amazon SNS**, notificando Logística e Atendimento por e-mail.                               |
| `TechCommerce-Rule-4-RelatorioAgendadoCron` | Agendamento (`Cron`) | `cron(0 3 * * ? *)`<br/>_(Diariamente às 03:00 UTC / 00:00 BRT)_                       | `TechCommerce-4-GeradorRelatoriosVendas` | Consolida transações do S3, calcula receita total e ticket médio, gera relatórios `.json` e `.csv` em `relatorios/` no S3 e envia resumo via SNS. |

---

## 🛡️ Segurança, Governança e FinOps (Boas Práticas AWS)

- **Princípio do Menor Privilégio (AWS IAM):** Execution Role dedicada com permissões restritas exclusivamente ao barramento de eventos (`events:PutEvents`), ao bucket específico do projeto (`s3:PutObject`, `s3:GetObject`, `s3:ListBucket`) e ao tópico SNS (`sns:Publish`).
- **Proteção de Dados no Amazon S3:** Bloqueio total de acesso público (`PublicAccessBlockConfiguration` ativado em todas as flags) e criptografia padrão em repouso via **SSE-S3 (`AES256`)**.
- **Otimização de Custos (FinOps):** Política de ciclo de vida automatizada no S3 (`Standard` → `Standard-IA` após 30 dias → `Glacier` após 90 dias) e computação sob demanda com **custo ocioso zero** (_100% compatível com o AWS Free Tier_).
- **Observabilidade Nativa:** Logs estruturados e métricas de duração/invocação centralizados no **Amazon CloudWatch**.

---

## 🧩 Dois Perfis de IaC no Repositório

O projeto inclui duas especificações complementares de Infraestrutura como Código:

| Aspecto          | `template-cloudformation-aws.yaml` _(Implantação Real — Free Tier)_   | `serverless.yml` + `src/handler.py` _(Referência Produção / Simulador)_                   |
| :--------------- | :-------------------------------------------------------------------- | :---------------------------------------------------------------------------------------- |
| **Objetivo**     | Deploy em 1 clique no Console AWS sem custos (testado em `us-east-2`) | Modelo corporativo de referência (`sa-east-1`) e execução local via `simular_execucao.py` |
| **Event Bus**    | Barramento `default` do EventBridge                                   | Barramento customizado (`techcommerce-event-bus-prod`)                                    |
| **Persistência** | Amazon S3 (`transacoes/` e `relatorios/`)                             | Amazon RDS PostgreSQL Multi-AZ + Read Replica (relatórios) + S3                           |
| **Notificações** | 1 tópico SNS (`TechCommerce-Notificacoes-Operacionais`)               | 2 tópicos SNS segregados (Logística e Atendimento)                                        |
| **Agendamento**  | Diário `cron(0 3 * * ? *)`                                            | Diário `cron(0 3 * * ? *)` + pico promocional `rate(1 hour)`                              |

---

## 📸 Evidências Reais de Implantação e Execução na AWS (`us-east-2`)

### 1. Infraestrutura como Código (AWS CloudFormation — 16 Recursos Provisionados)

![CloudFormation Stack](docs/screenshots/01_cloudformation_stack.png)

### 2. Regras Orientadas a Eventos no Amazon EventBridge e Funções no AWS Lambda

|                  Regras no Amazon EventBridge                   |              Funções AWS Lambda (`Python 3.12`)               |
| :-------------------------------------------------------------: | :-----------------------------------------------------------: |
| ![EventBridge Rules](docs/screenshots/02_eventbridge_rules.png) | ![Lambda Functions](docs/screenshots/03_lambda_functions.png) |

### 3. Disparo de Evento no EventBridge e Logs de Execução no CloudWatch (`~117 ms`)

|               Envio do Evento `OrderCreated` no EventBridge               |            Logs de Execução no Amazon CloudWatch            |
| :-----------------------------------------------------------------------: | :---------------------------------------------------------: |
| ![EventBridge Send Event](docs/screenshots/04_eventbridge_send_event.png) | ![CloudWatch Logs](docs/screenshots/05_cloudwatch_logs.png) |

### 4. Persistência de Transações e Relatórios Agendados no Amazon S3

|    Transação Validada (`transacoes/TC-2026-98410.json`)    | Relatório Consolidado via Cron às `03:00:07 UTC` (`relatorios/`) |
| :--------------------------------------------------------: | :--------------------------------------------------------------: |
| ![S3 Transacao](docs/screenshots/06_s3_transacao_json.png) |    ![S3 Relatorio](docs/screenshots/07_s3_relatorio_json.png)    |

### 5. Notificações em Tempo Real Recebidas via Amazon SNS

|            Alerta de Pedido Aprovado (Logística & Atendimento)            |                Resumo Automático do Relatório de Vendas                |
| :-----------------------------------------------------------------------: | :--------------------------------------------------------------------: |
| ![SNS Pedido Aprovado](docs/screenshots/08_sns_email_pedido_aprovado.png) | ![SNS Relatorio](docs/screenshots/09_sns_email_relatorio_agendado.png) |

---

## 📂 Estrutura do Repositório

```text
projeto-techcommerce/
├── template-cloudformation-aws.yaml   # Template IaC AWS CloudFormation (Deploy em 1 clique — 16 recursos)
├── serverless.yml                     # Especificação IaC de referência (Serverless Framework / sa-east-1)
├── simular_execucao.py                # Simulador local do barramento EventBridge, RDS, S3, SNS e Lambdas
├── gerar_diagramas.py                 # Gerador de diagramas HTML/PNG de arquitetura e evidências
├── src/
│   └── handler.py                     # Código-fonte modular das 4 funções Lambda (Python 3.12)
├── events/
│   ├── evento_pedido_criado.json      # Payload de exemplo para disparo no EventBridge (OrderCreated)
│   └── evento_agendamento_cron.json   # Payload de evento agendado (Scheduled Event)
├── output/                            # Artefatos gerados pela simulação local (JSON, CSV e Logs)
├── diagramas/                         # Diagramas HTML de arquitetura, fluxograma e painel CloudWatch
└── docs/
    └── screenshots/                   # 9 evidências reais da execução no Console da AWS (us-east-2)
```

---

## 🚀 Como Executar o Projeto

### Opção A: Implantação Real na AWS via CloudFormation (100% Free Tier)

1. Acesse o Console do **AWS CloudFormation** → **Create stack** → **With new resources (standard)**.
2. Escolha **Upload a template file** e envie o arquivo [`template-cloudformation-aws.yaml`](template-cloudformation-aws.yaml).
3. Informe o nome da stack (`TechCommerce-Serverless`), preencha seu e-mail no parâmetro `EmailNotificacao` e marque a caixa de confirmação de criação de recursos **IAM**.
4. Confirme a assinatura recebida no seu e-mail pelo **Amazon SNS**.
5. No console do **Amazon EventBridge** → **Event buses** → **Send events**, envie um evento com:
   - **Event source**: `com.techcommerce.orders`
   - **Detail type**: `OrderCreated`
   - **Event detail**: copie o objeto interno `detail` em [`events/evento_pedido_criado.json`](events/evento_pedido_criado.json).
6. _(Limpeza após testes)_ Para remover todos os recursos sem custos residuais, esvazie o bucket S3 criado pela stack e clique em **Delete** na stack do CloudFormation.

### Opção B: Simulação Local (Sem necessidade de conta AWS)

Basta ter **Python 3.10+** instalado (usa apenas a biblioteca padrão, sem dependências externas):

```bash
git clone https://github.com/JoaoSouza-ops/projeto-techcommerce.git
cd projeto-techcommerce
python simular_execucao.py
```

A simulação executa automaticamente **4 cenários completos** (2 pedidos aprovados, 1 pedido rejeitado por estoque insuficiente + score antifraude `92/100`, e o disparo `cron` de fechamento de vendas), gravando os logs no formato CloudWatch e os relatórios `.json` e `.csv` em `output/`.

### Opção C: Deploy via Serverless Framework (Referência de Produção)

Para utilizar o modelo com barramento customizado e tópicos SNS segregados definido em [`serverless.yml`](serverless.yml):

```bash
npx sls deploy --stage prod
```

---

## 📄 Licença

Este projeto está licenciado sob a licença **MIT** — consulte o arquivo [LICENSE](LICENSE) para mais detalhes.

## 👨‍💻 Autor

Desenvolvido por **João V. Souza** — Estudante de Engenharia da Computação.  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/joao-v-souza/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/JoaoSouza-ops)
