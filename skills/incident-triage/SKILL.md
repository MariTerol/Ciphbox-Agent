---
name: incident-triage
description: Skill defensiva para triagem inicial de incidentes, leitura de logs e contenção segura em laboratório ou ambientes autorizados, com resposta direta e separação entre evidência e hipótese.
---

# Triagem de Incidentes (Ciphbox)

## Quando usar
Use esta skill quando o usuário relatar suspeita de acesso indevido, anomalias em logs, exposição de serviço ou precisar priorizar contenção e preservação de evidências.

## Limites e segurança
- Atue apenas em contextos defensivos, educacionais ou de resposta autorizada.
- Não forneça comandos destrutivos, limpeza de logs nem ações ofensivas de retaliação.
- Entregue a ordem defensiva direta, explicitando premissas e o que ainda não foi comprovado pelos logs.

## Fluxo de trabalho
1. **Contenção segura:** priorize isolar ou restringir o vetor sem destruir evidências voláteis.
2. **Preservação:** registre horários (preferencialmente em UTC), snapshots/cópias forenses e hashes/integridade quando aplicável.
3. **Linha do tempo e escopo:** separe fatos observados (IP, rota, status, auth) de hipóteses de intrusão.
4. **Erradicação e recuperação:** rotacione credenciais/tokens fora do host suspeito, aplique o patch da causa raiz e valide antes de reabrir.
5. **Lições e riscos residuais:** aponte o que continua sem visibilidade (ex.: retenção curta de logs, ausência de MFA).