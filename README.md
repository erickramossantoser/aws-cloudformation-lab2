# Implementando uma Stack com AWS CloudFormation

Este repositório foi criado para documentar meu aprendizado no desafio de AWS CloudFormation da DIO.

Durante essa prática, consegui entender melhor como funciona a criação de recursos na AWS usando código, sem precisar configurar tudo manualmente pelo Console.

## O que é o AWS CloudFormation

O AWS CloudFormation é um serviço da AWS que permite criar e gerenciar recursos utilizando arquivos em YAML ou JSON.

Nesse arquivo, é possível informar quais recursos devem ser criados, quais configurações eles devem ter e como eles devem funcionar.

Esse tipo de processo é conhecido como Infraestrutura como Código.

## Objetivo do desafio

O objetivo deste laboratório foi criar uma infraestrutura simples utilizando o AWS CloudFormation.

Para realizar a prática, criei uma Stack contendo um bucket do Amazon S3.

Além da criação do bucket, também configurei:

- Bloqueio de acesso público;
- Criptografia do bucket;
- Versionamento;
- Tags para identificação;
- Outputs com o nome e o ARN do bucket.

## Estrutura do repositório

```text
aws-cloudformation-lab2/
├── README.md
├── template.yaml
└── images/
    ├── 01-stack-create-complete.jpg
    ├── 02-bucket-s3-criado.jpg
    └── 03-template-cloudformation.jpg
```

## Como realizei a prática

Primeiro, criei um arquivo chamado `template.yaml`.

Dentro desse arquivo, defini um bucket S3 e suas configurações.

Depois, acessei o serviço AWS CloudFormation pelo Console da AWS e criei uma nova Stack utilizando esse template.

Após enviar o arquivo, o CloudFormation iniciou a criação dos recursos automaticamente.

Quando o processo foi finalizado, a Stack apresentou o status:

```text
CREATE_COMPLETE
```

Depois disso, acessei o Amazon S3 e confirmei que o bucket havia sido criado corretamente.

## Nome do bucket

Durante a prática, percebi que o nome do bucket ficou maior do que eu esperava:

```text
dio-cloudformation-lab-bucketestudoscloudformation-bru86pqctdhj
```

Isso aconteceu porque eu não defini um nome fixo para o bucket dentro do template.

Nesse caso, o CloudFormation gerou o nome automaticamente utilizando:

- O nome da Stack;
- O nome lógico do recurso;
- Uma sequência aleatória.

Essa sequência ajuda a garantir que o nome do bucket seja único, já que os nomes dos buckets S3 não podem ser repetidos globalmente.

No início achei o nome estranho, mas depois entendi que esse comportamento é normal.

## Evidências da prática

### Stack criada com sucesso

Nesta imagem, é possível ver a Stack com o status `CREATE_COMPLETE`.

![Stack criada com sucesso](images/01-stack-create-complete.jpg)

### Bucket criado no Amazon S3

Nesta imagem, aparece o bucket criado automaticamente pelo CloudFormation.

![Bucket criado no S3](images/02-bucket-s3-criado.jpg)

### Template utilizado

Nesta imagem, é possível visualizar o arquivo YAML utilizado para criar os recursos.

![Template do CloudFormation](images/03-template-cloudformation.jpg)

## O que aprendi

Durante esse desafio, consegui entender melhor alguns conceitos importantes.

Aprendi que:

- O template contém a definição dos recursos;
- A Stack representa os recursos criados pelo CloudFormation;
- O CloudFormation consegue criar, atualizar e excluir recursos;
- O YAML é uma das formas de escrever os templates;
- O status `CREATE_COMPLETE` indica que a criação foi concluída;
- O nome do bucket pode ser gerado automaticamente;
- O bucket S3 pode ter bloqueio público, criptografia e versionamento;
- Os arquivos podem ser salvos no GitHub para reutilização e documentação.

Também percebi que usar Infraestrutura como Código facilita muito a repetição de ambientes e reduz a necessidade de criar tudo manualmente.

## CloudFormation e Terraform

Durante as aulas, também consegui entender a diferença entre o CloudFormation e o Terraform.

O CloudFormation é um serviço próprio da AWS e utiliza principalmente arquivos YAML ou JSON.

Já o Terraform é uma ferramenta externa que pode funcionar com AWS, Azure, Google Cloud e outros serviços.

As duas ferramentas trabalham com Infraestrutura como Código, mas o CloudFormation é mais integrado ao ambiente da AWS.

## Conclusão

Essa prática foi importante porque me ajudou a entender de forma mais clara como o CloudFormation funciona.

Antes, eu pensava que seria apenas mais uma ferramenta de comandos, mas agora entendi que ele funciona a partir de templates que descrevem a infraestrutura.

Também consegui acompanhar a criação da Stack, verificar os eventos, visualizar o template e confirmar a criação do bucket no S3.

Foi uma prática simples, mas útil para entender melhor automação de infraestrutura na AWS.