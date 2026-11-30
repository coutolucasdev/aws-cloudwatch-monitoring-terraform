# Monitoramento de EC2 com CloudWatch e Terraform

Monitoramento de um servidor EC2 com CloudWatch e SNS: alarmes de status e CPU com notificação por e-mail, provisionado com Terraform.

## Resumo em 30 segundos

Neste projeto montei, por código, um **sistema de vigilância para um servidor na nuvem da AWS**. Se o servidor falhar ou ficar sobrecarregado, a AWS **envia um e-mail de alerta**, e um painel mostra os gráficos de saúde. É o mesmo princípio de uma central de monitoramento de segurança: sensores observam, uma regra decide quando algo está fora do normal e a equipe é avisada.

## Arquitetura

```mermaid
flowchart LR
    EC2["Servidor EC2<br/>t3.micro"] -->|métricas automáticas| CW[CloudWatch]
    CW --> A1["Alarme: status check<br/>falhou"]
    CW --> A2["Alarme: CPU acima<br/>de 80% por 10 min"]
    CW --> D[Painel com gráficos]
    A1 --> SNS[Tópico SNS]
    A2 --> SNS
    SNS -->|e-mail| EU[Você]
```

## Evidências

**1. Alarmes criados e no estado OK:**

![Alarmes](docs/alarmes-cloudwatch.png)

**2. Painel com os gráficos de CPU e status check:**

![Painel](docs/painel-cloudwatch.png)

**3. E-mail recebido quando o alarme de CPU entrou em estado de alarme (teste manual):**

![E-mail de alerta](docs/email-alerta.png)

**4. Execução do Terraform:**

![Terraform apply](docs/terraform-apply.png)

```text
Apply complete! Resources: 12 added, 0 changed, 0 destroyed.
```

## O que foi criado

| Recurso | Para que serve |
|---|---|
| **Rede (VPC, sub-rede, Internet Gateway, rotas e security group) e servidor EC2** | Reaproveitados do projeto anterior, para ter o que monitorar |
| **Tópico SNS** e **assinatura de e-mail** | O canal pelo qual os alertas chegam a mim |
| **Alarme de status check** | Dispara se a AWS detectar que o servidor não está respondendo |
| **Alarme de CPU** | Dispara se a CPU média passar de 80% por 10 minutos |
| **Painel (dashboard)** | Gráficos de CPU e de falhas de status check |

## Como testei, e o que o teste prova

Para provar o caminho completo sem sobrecarregar o servidor, forcei o alarme de CPU a entrar em estado de alarme com um comando:

```bash
aws cloudwatch set-alarm-state --alarm-name monitor-cpu-alta \
  --state-value ALARM --state-reason "Teste manual do alarme" --region us-east-1
```

O e-mail chegou, o que comprova o encadeamento **alarme, SNS e e-mail**. Alguns minutos depois, o alarme voltou sozinho para OK, e um segundo e-mail avisou.

**O que o teste não prova:** que uma CPU alta de verdade dispara o alarme. O comando muda o estado do alarme, mas não gera carga no servidor. Como o servidor não tem acesso administrativo (decisão de segurança herdada do projeto anterior), não gerei carga real.

## Decisões e trade-offs

| Decisão | Por quê | Alternativa | O que perdi |
|---|---|---|---|
| **Métricas automáticas da AWS** (CPU e status check) | Não exigem instalar nada no servidor | CloudWatch Agent, para memória e disco | Não monitoro memória nem disco |
| **Alarme de CPU a 80% por 2 períodos de 5 minutos** | Um pico curto não dispara alerta, só uma carga sustentada, o que reduz falsos alarmes | Limite mais baixo ou período único | O aviso pode demorar até 10 minutos |
| **Período de 5 minutos na CPU** | É a frequência padrão de publicação da AWS, sem custo extra | Monitoramento detalhado, com 1 minuto | O monitoramento detalhado tem custo adicional |
| **Avisar também quando o alarme volta ao normal** (`ok_actions`) | Sei quando o problema passou, e não só quando começou | Só avisar na falha | Mais e-mails |
| **Sem aviso para `INSUFFICIENT_DATA`** | Evita ruído quando o servidor acaba de ligar e ainda não há dados | Avisar também esse estado | Se a métrica deixar de ser publicada, o alarme fica mudo. Dá para fechar a lacuna com `treat_missing_data = "breaching"`, ao custo de falsos alarmes na inicialização |
| **`treat_missing_data = "notBreaching"` na CPU** | Sem dados, o alarme não dispara por engano | Tratar dado ausente como problema | Falha de coleta passa despercebida pelo alarme de CPU. O de status check cobre o servidor fora do ar |
| **E-mail em variável, fora do Git** | Endereço pessoal em repositório público é exposição desnecessária | Escrever o e-mail no código | Quem clonar precisa informar o próprio e-mail |
| **Tudo em Terraform** | Alarmes feitos à mão no console são esquecidos e impossíveis de reproduzir | Criar pelo console | Mais código |
| **E-mail como canal** | Simples, gratuito e fácil de provar | SMS ou chat (Slack) | E-mail é mais lento de notar |

## Limitações conhecidas

- O teste forçou o estado do alarme, e **não** gerou carga real de CPU.
- Não há monitoramento de **memória e disco**, que exigem o CloudWatch Agent.
- O servidor segue em sub-rede pública, como no projeto anterior, e as ressalvas de segurança daquele projeto continuam valendo.
- Não há alarme para métricas de aplicação, como erros do servidor web.

## Tecnologias

- AWS: CloudWatch (alarmes e painel), SNS, EC2, VPC
- Terraform (provider `aws`)
- Git e GitHub

## Como reproduzir

Pré-requisitos: conta AWS, AWS CLI e Terraform instalados, e um usuário IAM configurado no CLI.

```bash
git clone https://github.com/coutolucasdev/aws-cloudwatch-monitoring-terraform.git
cd aws-cloudwatch-monitoring-terraform

# Informe o seu e-mail (o arquivo real fica fora do Git)
cp terraform.tfvars.example terraform.tfvars    # no Windows: Copy-Item
# edite o terraform.tfvars com o seu e-mail

# Confirme a conta antes de criar recursos
aws sts get-caller-identity

terraform init
terraform plan
terraform apply
```

Depois do `apply`, a AWS envia um e-mail de **confirmação de inscrição**. É preciso clicar em **Confirm subscription**. Sem isso, nenhum alarme chega.

## Custo

O servidor EC2 e o endereço IP público consomem crédito por hora, então o ambiente é criado, testado e removido na mesma sessão. Os dois alarmes e o painel ficam dentro dos limites do nível gratuito do CloudWatch (10 alarmes e 3 painéis), mas esses limites podem mudar, então confira a página oficial de preços.

## Como remover tudo

```bash
terraform destroy
```

## O que aprendi

Aprendi como métricas, alarmes e notificações se encadeiam no CloudWatch e no SNS, e que cada limite é uma decisão: um limite sensível demais gera ruído, e um tolerante demais demora para avisar. Também aprendi a separar o que o teste prova (o caminho até o e-mail) do que ele não prova (uma CPU alta de verdade), e a documentar essa diferença. Vindo de monitoramento de segurança, reconheci a lógica de sensor, regra e acionamento da equipe, agora aplicada à infraestrutura.

## Próximos passos

- Instalar o CloudWatch Agent para monitorar memória e disco
- Gerar carga real de CPU, via AWS Systems Manager, para testar o alarme de ponta a ponta
- Enviar os alertas para um canal de chat

## Autor

Lucas Couto | AWS Certified Cloud Practitioner
[LinkedIn](https://www.linkedin.com/in/lucascoutoaraujo)