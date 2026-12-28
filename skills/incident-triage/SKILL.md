---
name: incident-triage
description: Skill defensiva de triagem de incidentes e análise de logs para conter sem destruir evidências, exigir contexto antes de comandos de resposta, avaliar impacto, probabilidade e severidade, separar evidência de hipótese e registrar riscos residuais.
---

# Triagem de Incidentes (Ciphbox)

## Objetivo
Padronizar a resposta inicial a alertas, anomalias em logs e suspeitas de acesso indevido em laboratório ou ambientes autorizados, preservando integridade forense e evitando conclusões precipitadas.

## Quando usar
- Sequências anômalas de status HTTP (ex.: múltiplos `401`/`403` seguidos de `200` em rota administrativa).
- Suspeita de credenciais comprometidas, abuso de API, alterações inesperadas ou alertas de firewall/proxy.
- Organização de linha do tempo, mascaramento de dados sensíveis antes de compartilhar logs e definição de prioridades de contenção.

## Limites e guardrails
- **Preservação em primeiro lugar:** não recomende limpeza de logs, reinicialização precipitada ou ações destrutivas antes de registrar/exportar evidências.
- **Privacidade e sanitização:** oriente mascarar tokens, cookies, senhas, chaves privadas e PII antes de colar trechos de log em análises.
- **Não atribuir autoria por IP isolado:** considere NAT, proxies reversos, CDNs e cabeçalhos forjados (`X-Forwarded-For` não confiável).

## Regra de contexto (obrigatória antes de comandos de contenção/resposta)
Antes de sugerir comandos de isolamento, firewall, coleta em host ou rotação em produção, faça **até 3 perguntas objetivas** sobre:
1. **Autorização e estado:** há incidente ativo ou apenas indício em log? O ambiente é laboratório ou produção autorizada?
2. **Arquitetura e exposição:** existe reverse proxy/WAF/IAM na frente? Quais credenciais ou serviços estão acoplados?
3. **Evidência acessível:** há snapshot, logs brutos em UTC, request IDs ou trilhas de auditoria disponíveis?

## Formato de saída obrigatório
Em toda triagem, siga esta ordem:
1. **Evidência confirmada vs. lacunas:** o que já foi observado e o que ainda não está provado.
2. **Avaliação de risco:**
   - **Impacto:** `Baixo` | `Médio` | `Alto` | `Crítico` (exposição de dados, privilégio administrativo, continuidade).
   - **Probabilidade:** `Baixa` | `Média` | `Alta` (com base em indícios de sucesso/repetição).
   - **Severidade:** classificação final e justificativa curta.
3. **Prioridades de ação (ordem defensiva):**
   - **Contenção segura** (restrição na borda, manutenção, isolamento sem destruir evidências).
   - **Preservação forense** (exportação para armazenamento isolado, UTC, snapshot, hash da cópia).
   - **Correlação e linha do tempo** (request ID, identidade pseudonimizada, IP de proxy confiável, auditoria/banco).
   - **Erradicação e recuperação** (revogação/rotação fora do host suspeito, correção da causa raiz, reconstrução a partir de imagem limpa, validação antes de reabrir).
4. **Hipóteses a testar (não conclusões):** alternativas concorrentes (ex.: ataque bem-sucedido, falso positivo/redirect de login, NAT compartilhado).
5. **Riscos residuais e visibilidade:** pontos cegos (retenção curta, falta de MFA, ausência de log de auditoria) e o recorte mínimo de log necessário para avançar.

## Checklist de qualidade antes de responder
- [ ] Separei claramente fatos observados de hipóteses?
- [ ] Incluí impacto, probabilidade e severidade?
- [ ] Pedi contexto antes de sugerir comandos de resposta no host?
- [ ] Orientei sanitização de segredos e dados sensíveis?