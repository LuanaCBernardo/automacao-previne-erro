# Automação que Previne Erro: Validação na Etapa Certa + Número Automático

Case real de correção de fluxo em CRM, anonimizado por confidencialidade do cliente.

## Problema

Uma validação bloqueava o fluxo cedo demais e travava a operação. Além disso, ao duplicar um registro, o número de controle também duplicava, gerando retrabalho e risco de erro.

## Solução

1. Movi a validação para a etapa em que a informação realmente existe
2. Criei uma lista filtrada com tudo o que está pendente de conferência
3. Automação que, ao duplicar um registro, limpa o número e gera automaticamente o próximo da sequência em segundos
4. Testes com registros controlados e vídeo curto mostrando o passo a passo para a equipe

## Ferramentas

CRM (Ploomes) · Automações · Gerador de numeração via integração

## Resultado

Fluxo destravado, nenhum número duplicado e pendências visíveis numa lista só, sem conferência manual card a card.

Automação boa é a que previne o erro, não só a que move o card de etapa.
