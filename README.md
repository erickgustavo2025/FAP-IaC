# FAP-IaC

Exercício de infraestrutura como código do curso FAP. Um arquivo do Terraform cria um contêiner Ubuntu no Docker da própria máquina.

## O que o `main.tf` cria

- A imagem `ubuntu:22.04`, baixada do Docker Hub.
- Um contêiner chamado `ubuntu-server`, que fica ligado sem fazer nada (`sleep infinity`), pronto para entrar e testar comandos.

Nada é criado na nuvem e nenhuma porta é aberta.

## Rodar

Precisa do [Terraform](https://developer.hashicorp.com/terraform/install) e do Docker ligado.

```bash
terraform init
terraform plan
terraform apply
```

O `init` baixa o conector do Docker, o `plan` mostra o que vai mudar e o `apply` cria, depois que você digita `yes`.

Para entrar no contêiner:

```bash
docker exec -it ubuntu-server bash
```

## Desfazer

```bash
terraform destroy
```

Remove o contêiner e a imagem. Se outro contêiner usar a mesma imagem, o Docker não deixa apagar e o Terraform avisa.

## O arquivo de estado

O Terraform guarda em `terraform.tfstate` o que ele criou. Esse arquivo pode ter dado sigiloso, por isso o `.gitignore` não deixa ele ir para o Git.
