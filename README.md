# Arquitetura AWS para E-commerce

Projeto AV2 / Cloud Solution Challenge: **Arquitetura de Software e Computação em Nuvem**
Tema 2: Loja virtual

> Proposta **conceitual** de arquitetura em nuvem com serviços da Amazon Web Services (AWS). Não há implementação da aplicação nem uso prático da plataforma AWS: o foco é o planejamento, a modelagem e a justificativa técnica.

## Equipe

| Integrante                       | Matrícula |
| -------------------------------- | --------- |
| André Luiz de Santana Silva      | 01837755  |
| Enio Enrique Santiago da Silva   | 01851994  |
| Fernando Vitor Miguel Baracho    | 01845646  |
| João Gabriel Batista Viana Muniz | 01802624  |
| Érico André da Silva             | 01123361  |
| Jadilson Rodrigues Ferreira      | 01826199  |

📋 **Trello:** [_Projeto AV2_](https://trello.com/invite/b/6b0c4eb014348b815ff6e569/ATTI45986190d16485aa9b23f3d3f57dd6505D914EDC/projeto-dev-aws)

---

## 1. Descrição do problema

Uma loja virtual precisa oferecer cadastro de produtos e clientes, carrinho de compras e finalização de pedidos. Esse tipo de sistema enfrenta desafios como:

- **Picos de acesso** (promoções, datas comemorativas) que exigem escalabilidade.
- **Alta disponibilidade:** loja fora do ar significa vendas perdidas.
- **Segurança:** há dados pessoais e transações de clientes.
- **Desempenho:** páginas e imagens precisam carregar rápido em qualquer região.
- **Custo:** manter servidores ociosos fora dos picos é desperdício.

## 2. Solução proposta

Uma arquitetura em nuvem na AWS, com serviços gerenciados que reduzem o trabalho operacional da equipe:

- Aplicação publicada no **Elastic Beanstalk**, que cuida de servidores, balanceamento e escalabilidade.
- **Dois bancos de dados**, cada um adequado ao seu tipo de dado (persistência poliglota):
  - **RDS (MySQL):** dados relacionais e transacionais, como clientes, pedidos e estoque.
  - **DynamoDB (NoSQL):** dados de acesso rápido e volátil, como carrinho de compras e sessões.
- **CloudFront + S3** para entregar imagens e arquivos estáticos com baixa latência.
- **SQS** para processar de forma assíncrona as etapas posteriores à criação do pedido.
- Camada de segurança com **IAM, WAF e Certificate Manager**, e monitoramento com **CloudWatch**.

---

## 3. Arquitetura

_O diagrama de arquitetura será adicionado aqui pelo integrante responsável._

### Fluxo de comunicação

1. O cliente acessa o domínio da loja, resolvido pelo **Route 53**.
2. A requisição chega ao **CloudFront**, que usa o **WAF** para filtrar tráfego malicioso e o **Certificate Manager** para o HTTPS.
3. Imagens e arquivos estáticos são servidos a partir do **S3** (com cache na borda).
4. Requisições dinâmicas (login, busca, carrinho, checkout) seguem para a aplicação no **Elastic Beanstalk**, dentro da **VPC**.
5. A aplicação grava o **carrinho e as sessões no DynamoDB** e consulta/grava **clientes, pedidos e estoque no RDS**, que fica em sub-rede privada.
6. Ao finalizar a compra, o pedido é salvo no RDS e uma mensagem é enviada ao **SQS**. Tarefas como confirmação por e-mail e atualização de estoque são processadas de forma assíncrona, sem travar o cliente.
7. O **IAM** define quem (pessoas e serviços) pode acessar o quê, e o **CloudWatch** acompanha métricas, logs e alarmes de toda a stack.

---

## 4. Serviços AWS utilizados e justificativas

### Computação e dados

| Serviço | Para que serve | Justificativa técnica |
|---|---|---|
| **AWS Elastic Beanstalk** | Gerencia a implantação da aplicação | Mais simples que usar EC2 diretamente: a AWS configura EC2, balanceador e Auto Scaling, enquanto no EC2 puro tudo seria manual e trabalhoso. Permite focar no código da loja. |
| **Amazon RDS (MySQL)** | Banco relacional gerenciado | Pedidos, clientes e estoque exigem **transações (ACID)**, integridade e relacionamentos. Oferece backups automáticos e opção Multi-AZ. |
| **Amazon DynamoDB** | Banco NoSQL | Carrinho e sessões exigem **baixa latência** e grande volume de leituras/escritas, com escala automática conforme a demanda. |
| **Amazon S3** | Armazenamento de objetos | Guarda fotos de produtos, banners e outros arquivos com alta durabilidade e custo baixo, sem sobrecarregar o servidor da aplicação. |

### Redes e distribuição

| Serviço | Para que serve | Justificativa técnica |
|---|---|---|
| **Amazon VPC** | Isolamento da rede | Organiza sub-redes públicas e privadas. O banco RDS fica em sub-rede privada, sem acesso direto da internet. |
| **Amazon CloudFront** | CDN | Entrega conteúdo a partir de pontos de presença próximos ao usuário, melhorando o desempenho e reduzindo a carga no servidor. |
| **Amazon Route 53** | DNS | Direciona o domínio da loja para o recurso correto, com alta disponibilidade e verificações de saúde. |

### Segurança

| Serviço | Para que serve | Justificativa técnica |
|---|---|---|
| **AWS IAM** | Controle de permissões | Aplica o **princípio do menor privilégio**: cada serviço e usuário acessa apenas o necessário. |
| **AWS WAF** | Proteção da aplicação | Filtra requisições HTTP/HTTPS e ajuda a bloquear ataques comuns, como SQL Injection e XSS. |
| **AWS Certificate Manager** | HTTPS | Provisiona e renova certificados TLS, garantindo conexões seguras e protegendo dados dos clientes. |

### Monitoramento e integração

| Serviço | Para que serve | Justificativa técnica |
|---|---|---|
| **Amazon CloudWatch** | Monitoramento | Coleta métricas, logs e saúde da aplicação, com alarmes (ex.: CPU alta, erros 5xx) para agir antes que o cliente perceba o problema. |
| **Amazon SQS** | Processamento assíncrono de pedidos | Desacopla a criação do pedido das etapas seguintes. Se algo falhar ou houver pico, as mensagens ficam na fila e não se perdem. |

---

## 5. Comparativo: data center local × AWS

| Critério | Data center local (tradicional) | Nuvem AWS (proposta) |
|---|---|---|
| **Custos** | Alto investimento inicial (CAPEX): servidores, rede, energia, refrigeração, espaço físico e equipe. | Modelo pay-as-you-go (OPEX): paga-se pelo que usa, sem compra de hardware. |
| **Escalabilidade** | Limitada ao hardware comprado; ampliar exige novas compras e semanas ou meses. | Escala automática (Auto Scaling, DynamoDB, S3) em minutos, conforme a demanda. |
| **Disponibilidade** | Depende de redundância própria, que é cara. Um incidente no local pode derrubar tudo. | Múltiplas Zonas de Disponibilidade, Multi-AZ no RDS e SLAs dos serviços gerenciados. |
| **Segurança** | Responsabilidade total da empresa (física e lógica). | Modelo de responsabilidade compartilhada: a AWS protege a infraestrutura, a empresa configura IAM, WAF e criptografia. |
| **Manutenção** | Equipe própria cuida de patches, backups, hardware e atualizações. | Serviços gerenciados (Beanstalk, RDS) automatizam grande parte dessas tarefas. |
| **Implantação** | Demorada, com compra e instalação de equipamentos. | Ambientes criados em minutos. |

**Conclusão:** para uma loja virtual com demanda variável, a nuvem oferece mais elasticidade, menor custo inicial e maior disponibilidade. Um data center local só compensaria com demanda altíssima e previsível ou exigências regulatórias específicas.

---

## 6. Estrutura do repositório

```text
ProjArq-AWS/
├── README.md
├── Diagrama Ecommerce.png
├── Documentação Projeto Sistema De Ecommerce.pdf
└── AWS_E-Commerce_Architecture.pdf
```

### Descrição dos arquivos

| Arquivo | Descrição |
| --- | --- |
| `README.md` | Descrição do projeto, equipe, arquitetura e justificativas técnicas. |
| `Diagrama Ecommerce.png` | Diagrama visual da arquitetura AWS proposta. |
| `Documentação Projeto Sistema De Ecommerce.pdf` | Documentação técnica completa do projeto. |
| `AWS_E-Commerce_Architecture.pdf` | Apresentação de slides do projeto em formato PDF. |

##  Referências

- [Documentação AWS](https://docs.aws.amazon.com/)
- [AWS Architecture Center](https://aws.amazon.com/architecture/)
