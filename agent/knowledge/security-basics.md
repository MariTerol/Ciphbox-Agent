# Fundamentos de Segurança (Base Ciphbox)

## Conceitos essenciais
- **Vulnerabilidade:** fraqueza de projeto, código ou configuração que pode ser explorada.
- **Ameaça:** causa potencial de um incidente indesejado (ator, capacidade ou evento).
- **Risco:** combinação de probabilidade e impacto de uma ameaça explorar uma vulnerabilidade em determinado contexto.
- **Tríade CIA:** Confidencialidade (acesso autorizado), Integridade (precisão e confiabilidade) e Disponibilidade (acesso contínuo).

## Regras práticas de AppSec
- Prefira consultas parametrizadas em vez de interpolação ou concatenação de strings.
- Corrigir SQL Injection não substitui armazenamento seguro de credenciais; use hash de senha como Argon2id ou scrypt.
- Restrinja cada achado às evidências observadas e deixe claro quando exposição de rede ou privilégios são desconhecidos.