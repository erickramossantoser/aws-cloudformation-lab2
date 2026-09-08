<div align="center">

# Infraestrutura com AWS CloudFormation

Laboratório de **Infrastructure as Code (IaC)** para provisionar um bucket Amazon S3 com configurações de segurança e versionamento.

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![CloudFormation](https://img.shields.io/badge/CloudFormation-8A2BE2?style=flat-square&logo=amazonwebservices&logoColor=white)
![YAML](https://img.shields.io/badge/YAML-CB171E?style=flat-square&logo=yaml&logoColor=white)

</div>

## Objetivo

Criar e validar uma stack do AWS CloudFormation a partir de um template YAML, substituindo configurações manuais por uma infraestrutura versionada, reproduzível e documentada.

## Arquitetura

~~~mermaid
flowchart LR
    A[template.yaml] --> B[AWS CloudFormation]
    B --> C[Stack]
    C --> D[Bucket Amazon S3]
~~~

## Recursos configurados

- Bucket Amazon S3
- Bloqueio de acesso público
- Criptografia no armazenamento
- Versionamento de objetos
- Tags para identificação
- Outputs com nome e ARN do bucket

O template utilizado está disponível em **[template.yaml](template.yaml)**.

## Como a prática foi realizada

1. O recurso e suas propriedades foram descritos no arquivo YAML.
2. O template foi enviado ao AWS CloudFormation.
3. Uma stack foi criada para provisionar os recursos.
4. Os eventos foram acompanhados até o status CREATE_COMPLETE.
5. O bucket foi validado no console do Amazon S3.

## Nome gerado para o bucket

Como não foi definido um nome fixo no template, o CloudFormation gerou automaticamente um identificador único. Esse comportamento evita conflitos, pois nomes de buckets S3 precisam ser exclusivos globalmente.

## Evidências

### Stack criada com sucesso

![Stack criada](images/01-stack-create-complete.jpg)

### Bucket provisionado

![Bucket S3](images/02-bucket-s3-criado.jpg)

### Template utilizado

![Template CloudFormation](images/03-template-cloudformation.jpg)

## Aprendizados

- Conceitos de Infrastructure as Code
- Estrutura de templates YAML
- Ciclo de vida de stacks no CloudFormation
- Provisionamento reproduzível de recursos AWS
- Segurança básica de buckets S3
- Uso de outputs para consultar informações dos recursos

## CloudFormation e Terraform

O CloudFormation é integrado ao ecossistema AWS e utiliza templates YAML ou JSON. O Terraform também trabalha com infraestrutura como código, mas oferece suporte a múltiplos provedores. Neste laboratório, o CloudFormation foi escolhido pela integração direta com os recursos da AWS.
