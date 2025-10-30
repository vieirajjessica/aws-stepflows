# Notas do Laboratório AWS Step Functions

## Insights
- Sempre validar permissões IAM antes de executar Lambda.
- Use logs CloudWatch para debugar etapas.

## Problemas encontrados
- Step Function travava sem role IAM correta.
- SNS não enviava mensagem quando a Lambda falhava.

## Comandos úteis
- aws stepfunctions list-state-machines
- aws lambda invoke --function-name NomeDaLambda output.json

## Links
- https://docs.aws.amazon.com/step-functions/
- https://docs.aws.amazon.com/lambda/
