# 🚀 Desafio DIO - AWS Step Functions

## Autora
Jéssica Xavier

## 🧩 Descrição do Projeto
Este repositório foi criado como parte do desafio da DIO para consolidar os conceitos aprendidos sobre **AWS Step Functions**.  
O objetivo foi desenvolver um **workflow automatizado** que integra diferentes serviços da AWS de forma orquestrada, aplicando práticas de automação e arquitetura em nuvem.

---

## 🎯 Objetivos de Aprendizagem
- Aplicar os conceitos aprendidos sobre Step Functions;
- Criar e executar workflows práticos;
- Documentar o processo técnico de forma clara;
- Utilizar o GitHub como ferramenta de portfólio técnico.

---

## ☁️ Serviços Utilizados
- **AWS Step Functions**
- **AWS Lambda**
- **Amazon S3**
- **Amazon SNS / SQS**
- **Amazon DynamoDB** (opcional)
- **IAM (Identity and Access Management)**

---

## 🔄 Workflow Criado
O fluxo implementado realiza as seguintes etapas:

1. O arquivo é enviado para um bucket **S3**;
2. O **Step Function** é acionado automaticamente;
3. Ele chama uma função **Lambda** para validar o arquivo;
4. Caso o arquivo seja válido, envia uma mensagem via **SNS**;
5. Caso contrário, registra o erro e finaliza a execução.

### Diagrama (Exemplo)
![Workflow Step Functions](./images/workflow-diagram.png)

---

## 🧠 Insights e Aprendizados
- Entendimento do funcionamento de **state machines**;
- Criação de **transições condicionais** entre estados;
- Uso de **JSON ASL (Amazon States Language)** para definir o fluxo;
- Integração de serviços AWS via **IAM roles e policies**;
- Monitoramento de execuções via **AWS Console**.

---

## 🛠️ Como Reproduzir
1. Clone este repositório:
   ```bash
   git clone https://github.com/seu-usuario/aws-stepflows.git
   ```
2. Configure as credenciais AWS no terminal:
   ```bash
   aws configure
   ```
3. Importe o arquivo `workflows/main.asl.json` no AWS Step Functions Console;
4. Crie as funções Lambda e buckets conforme descrito;
5. Execute o fluxo e monitore o resultado.

---

## 📸 Capturas de Tela
As imagens abaixo mostram o processo de criação e execução do workflow:

| Etapa | Descrição | Imagem |
|-------|------------|--------|
| Criação da Step Function | Configuração do fluxo | ![Criação](./images/step1.png) |
| Execução bem-sucedida | Visualização no console | ![Execução](./images/step2.png) |

---

## 📚 Referências
- [Documentação AWS Step Functions](https://docs.aws.amazon.com/step-functions/)
- [Guia de Markdown do GitHub](https://guides.github.com/features/mastering-markdown/)
- [Formação GitHub Certification (DIO)](https://web.dio.me/)

---

## 🏁 Conclusão
Este desafio permitiu consolidar os conhecimentos sobre **automação e orquestração de serviços AWS**, reforçando a importância do uso de **Step Functions** em arquiteturas serverless e escaláveis.
