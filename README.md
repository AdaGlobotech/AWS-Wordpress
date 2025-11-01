# Projeto de Resiliência: ECS com EC2, EFS e VPC

Este projeto demonstra a implantação de uma infraestrutura completa e altamente disponível na AWS usando um **único** template CloudFormation.

O template constrói **TUDO** do zero:
1.  A Rede (VPC, Sub-redes, Gateways)
2.  O Load Balancer (ALB)
3.  O Armazenamento (EFS)
4.  O Cluster (Instâncias EC2, Auto Scaling, e o Serviço ECS)

O objetivo **não** é executar o WordPress (que falhará por falta de banco de dados), mas sim provar a resiliência da infraestrutura.

## Como Implantar


```bash
aws cloudformation deploy \
    --template-file ecs-wordpress-stack.yml \
    --stack-name ecs-resilience-demo \
    --capabilities CAPABILITY_IAM \
    --parameter-overrides \
        KeyName=seu-par-de-chaves