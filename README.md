# NovaPay · Auditoria de infraestrutura na AWS

Auditei a infraestrutura da NovaPay, uma plataforma de pagamentos criada em laboratório. Com o apoio do **Claude Code** e acesso **somente para leitura** à AWS, encontrei quatro recursos fora da stack do CloudFormation e um bucket de recibos com leitura pública.

| Recursos inventariados | Na stack do CloudFormation | Criados manualmente | Custo mensal estimado |
|:---:|:---:|:---:|:---:|
| **68** | **64** | **4** | **US$ 4,64** |

[![Arquitetura da NovaPay em us-east-1. O agente consulta o núcleo serverless gerenciado pelo CloudFormation e os recursos do servidor legado em EC2.](https://raw.githubusercontent.com/Clauberthoz/novapay-cloud-devops-portfolio/b1b81004cd1f6fd4247d75ee55e558b4560ce955/architecture.png.png)](./architecture.png.png)

O CloudFront distribui os arquivos do S3 e encaminha as chamadas da API ao API Gateway, que aciona o Lambda. O servidor legado de pagamentos roda em EC2, fora da stack.

## Diagnóstico e prioridades

Planejei três correções para implementar por código no Módulo 2, em ordem de prioridade.

1. **Restringir o acesso aos recibos.** O bucket S3 permitia a leitura de recibos sem autenticação. Por isso, coloquei a proteção dos dados à frente da redução de custos.
2. **Gerenciar toda a NovaPay com Terraform.** A instância EC2 legada, seu grupo de segurança e os volumes EBS de 8 GB e 30 GB foram criados manualmente. Recriar a stack deixaria esses quatro recursos de fora.
3. **Remover o volume EBS sem uso.** O volume gp3 de 30 GB estava no estado `available`, sem vínculo com uma instância. Ele representava **US$ 2,40 por mês**, cerca de **52%** do custo estimado.

A [estimativa de custos](./04-inventory-costs.png.png) considera os preços públicos da AWS, cerca de 30 horas mensais de uso da instância EC2 e o baixo tráfego do laboratório.

## Como conduzi a auditoria

- **Escopo.** Revisei e aprovei o plano do agente `cloud-engineer` no Claude Code. O agente usou uma identidade IAM própria, sem permissão de escrita.
- **Inventário.** Comparei os IDs dos recursos marcados com a tag `project=novapay` com os IDs registrados na stack do CloudFormation.
- **Validação.** Conferi o [mapa da conta](./account-map.png), as permissões do bucket e o estado dos volumes antes de definir as prioridades.

## Evidências do laboratório

As tarjas ocultam dados pessoais e identificadores da infraestrutura. Clique em cada imagem para ampliá-la.

<details>
<summary><strong>Mapa da conta</strong> · Recursos da stack e recursos manuais</summary>

[![Mapa da conta com o núcleo serverless em verde e a instância EC2, o grupo de segurança e os dois volumes EBS em laranja.](https://raw.githubusercontent.com/Clauberthoz/novapay-cloud-devops-portfolio/b1b81004cd1f6fd4247d75ee55e558b4560ce955/account-map.png)](./account-map.png)

</details>

<details>
<summary><strong>Plano de auditoria</strong> · Critérios de comparação e limites de acesso</summary>

[![Plano do agente para comparar recursos por identificador e consultar a AWS sem alterar a infraestrutura nem ler valores de segredos.](./01-plan-and-go.png.png)](./01-plan-and-go.png.png)

</details>

<details>
<summary><strong>Claude Code</strong> · Organização do projeto e arquivo CLAUDE.md</summary>

[![Estrutura do projeto no GitHub com as pastas .claude, aws-agents e infra e o arquivo CLAUDE.md.](https://raw.githubusercontent.com/Clauberthoz/novapay-cloud-devops-portfolio/b1b81004cd1f6fd4247d75ee55e558b4560ce955/02-agents-and-claude-md.png.png)](./02-agents-and-claude-md.png.png)

</details>

<details>
<summary><strong>Inventário e custos</strong> · Recursos, preços e premissas de cálculo</summary>

[![Trecho do inventário com 68 recursos, custo mensal estimado de US$ 4,64 e volume de 30 GB sem vínculo por US$ 2,40 ao mês.](https://raw.githubusercontent.com/Clauberthoz/novapay-cloud-devops-portfolio/b1b81004cd1f6fd4247d75ee55e558b4560ce955/04-inventory-costs.png.png)](./04-inventory-costs.png.png)

</details>

<details>
<summary><strong>Decisão técnica</strong> · Ordem das correções planejadas</summary>

[![Registro da decisão de proteger os recibos, levar a infraestrutura para Terraform e depois remover o volume sem uso.](https://raw.githubusercontent.com/Clauberthoz/novapay-cloud-devops-portfolio/b1b81004cd1f6fd4247d75ee55e558b4560ce955/06-surprises-and-decision.png.png)](./06-surprises-and-decision.png.png)

</details>

## O que aprendi

O bucket de recibos já fazia parte da stack e ainda assim permitia leitura pública. Ao revisar o trabalho do agente, aprendi a verificar separadamente se o código permite recriar o recurso e se as permissões protegem os dados que ele armazena.

---

[@Clauberthoz](https://github.com/Clauberthoz) · Cloud & DevOps · Laboratório do **AI Agents Bootcamp** (The Cloud Bootcamp)
