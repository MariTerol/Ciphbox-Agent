# 🛡️ Ciphbox Agent

Adaptação defensiva do [DIO Agent](https://github.com/digitalinnovationone/dio-agent) transformada em mentor de **AppSec e triagem de incidentes** para laboratório, rodando no **Hermes Agent**.

Em vez de apenas responder de forma genérica, esta evolução adiciona regras em Markdown para auditar código, revalidar correções, mapear técnicas do **MITRE ATT&CK**, avaliar **impacto, probabilidade e severidade** e separar mitigação de **risco residual**.

---

## 🎯 O que esta adaptação faz

- **Especialização AppSec (`vulnerability-analysis`):** revisa código e configurações inseguras, exige contexto antes de comandos operacionais, enquadra no MITRE ATT&CK, orienta correções (ex.: consultas parametrizadas, `Argon2id`/`scrypt`) e separa falhas mitigadas de riscos residuais.
- **Triagem defensiva (`incident-triage`):** organiza prioridade de resposta a anomalias em logs (ex.: sequência de `401`/`403` seguida de `200` em rota administrativa), prioriza preservação forense antes de alterar o host e separa evidência de hipótese.
- **Base de conhecimento (`agent/knowledge/security-basics.md`):** consolida conceitos de vulnerabilidade, ameaça, risco, tríade CIA e boas práticas defensivas.
- **Persona e roteamento (`agent/persona.md` e `AGENTS.md`):** orienta o harness a carregar as skills defensivas no escopo do repositório.

---

## 📁 Arquivos criados e alterados

| Caminho | Papel |
|---------|-------|
| `skills/vulnerability-analysis/SKILL.md` | Roteiro da skill de análise de vulnerabilidades (`name`, `description`, guardrails e formato obrigatório) |
| `skills/vulnerability-analysis/README.md` | Resumo legível da skill para pessoas |
| `skills/incident-triage/SKILL.md` | Roteiro da skill de triagem de incidentes e leitura de logs |
| `skills/incident-triage/README.md` | Resumo legível da skill de triagem |
| `agent/knowledge/security-basics.md` | Base conceitual de segurança do Ciphbox |
| `agent/persona.md` | Ajustes de postura de mentor AppSec |
| `AGENTS.md` | Registro das novas skills na tabela do agente |
| `agent/app.py` | Alvo de laboratório usado no teste *baseline*, correção e revalidação |

---

## 🚀 Como rodar no Hermes

1. Abra o terminal na **raiz** deste repositório (`Ciphbox-Agent`):
   ```powershell
   git clone [https://github.com/MariTerol/Ciphbox-Agent.git](https://github.com/MariTerol/Ciphbox-Agent.git)
   cd Ciphbox-Agent
   git checkout feat/ciphbox-vulnerability-analysis