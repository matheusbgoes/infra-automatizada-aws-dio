# 🚀 Automação de Infraestrutura AWS com CloudFormation

Projeto desenvolvido para o desafio da DIO para demonstrar conhecimentos em Infraestrutura como Código (IaC).

## 📋 O que este projeto faz?
Este template cria automaticamente:
* Um Bucket S3 para hospedagem de site.
* Configurações de acesso público.
* Uma política de permissão (Bucket Policy) para visualização do conteúdo.

## 🛠️ Como usar
1. Baixe o arquivo `infra.yaml`.
2. No console AWS, vá em CloudFormation e faça o upload do arquivo.
3. Após o status `CREATE_COMPLETE`, verifique a aba Outputs para acessar a URL.

## 📉 Aprendizados
* **Troubleshooting:** Aprendi a identificar erros de nome de bucket duplicado e erros de sintaxe YAML (identação).
* **Rollback:** Entendi como o CloudFormation desfaz alterações automaticamente em caso de falha.
