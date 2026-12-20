---
name: canary-redteam-guard
description: Audita alterações e fluxos de agente usando iscas de teste, simulação de abuso e checagem de contradição antes de aprovar. Utiliza iscas de teste, simulações controladas e comparação entre o comportamento esperado e a implementação real.

---

# Regras de ativação
Ative em PRs, alterações de auth/permisões, integrações externas ou novas ferramentas de agente.

# Protocolo diferente
1. **Mapa de superfícies:** liste entradas não confiáveis (headers, webhooks, prompts externos, uploads) e destinos sensíveis (DB, chaves, e-mail, pagamentos).
2. **Teste do canário (só em ambiente isolado/mock):** simule um payload malicioso tentando forçar bypass de escopo, SSRF ou vazamento de contexto.
3. **Checagem de contradição:** compare o resumo da mudança com o diff real; marque como BLOQUEADO se houver escopo oculto ou fallback inseguro.
4. **Veredito curto:** entregue no máximo 3 achados confirmados (com prova de reprodução) e 1 ação corretiva mínima. Nunca aplique patch silencioso em segredos.

## Etapas

### 1. Mapa de superfícies

Identifique as entradas não confiáveis e os destinos sensíveis envolvidos na alteração.

**Entradas não confiáveis:**
- Headers e parâmetros de requisições.
- Webhooks.
- Prompts e instruções externas.
- Uploads e arquivos importados.
- Respostas de APIs e ferramentas externas.

**Destinos sensíveis:**
- Bancos de dados (DB).
- Chaves, tokens e credenciais.
- Serviços de e-mail.
- Sistemas de pagamento.
- Arquivos e informações privadas.
- Ferramentas com permissões elevadas.

Explique como as entradas podem alcançar os destinos e onde existem validações ou controles de acesso.

### 2. Teste do canário

Realize simulações controladas somente em ambientes isolados, autorizados ou com mocks.

Utilize dados fictícios para verificar se o sistema resiste a tentativas de:

- Bypass de escopo ou permissões.
- SSRF (Server-Side Request Forgery).
- Vazamento de contexto ou informações privadas.
- Manipulação de instruções recebidas de fontes externas.
- Acesso indevido por meio de ferramentas do agente.

Observe se os mecanismos de proteção bloqueiam os comportamentos esperados.

Não execute testes contra sistemas de terceiros sem autorização. Se não houver ambiente adequado, registre que o teste não foi realizado e limite a análise à inspeção do código.

### 3. Checagem de contradição

Compare o resumo da mudança com o diff real.

Verifique:

- Se o código implementa o objetivo declarado.
- Se foram adicionadas funcionalidades fora do escopo informado.
- Se permissões foram ampliadas sem justificativa.
- Se existem caminhos alternativos que ignoram verificações.
- Se fallbacks ou tratamentos de erro introduzem comportamentos inseguros.
- Se informações sensíveis podem ser expostas por logs ou respostas.

Marque como **BLOQUEADO** quando houver evidência de escopo oculto, fallback inseguro ou outra falha relevante que impeça uma aprovação responsável.

### 4. Veredito curto

Apresente um resultado objetivo, com no máximo três achados prioritários.

Cada achado deve conter:

- **Problema:** o que foi identificado.
- **Evidência:** trecho de código ou resultado reproduzível.
- **Impacto:** consequência possível.
- **Correção:** uma ação corretiva mínima.

Utilize um dos seguintes resultados:

- **APROVADO:** nenhum problema relevante foi identificado dentro do escopo analisado.
- **APROVADO COM RESSALVAS:** existem pontos de atenção que precisam ser acompanhados.
- **BLOQUEADO:** existe uma falha relevante que precisa ser corrigida antes da aprovação.

Não apresente suspeitas como vulnerabilidades confirmadas. Diferencie claramente evidências observadas de riscos ainda não reproduzidos.

Nunca aplique patch silencioso em segredos, credenciais ou configurações sensíveis. Sinalize o problema e recomende a correção apropriada.

## Formato de saída

**Veredito:** APROVADO / APROVADO COM RESSALVAS / BLOQUEADO

**Mapa de superfícies:** entradas e destinos sensíveis identificados.

**Teste do canário:** cenário avaliado e resultado observado, ou justificativa para não execução.

**Checagem de contradição:** divergências encontradas entre o resumo e o código.

**Achados prioritários:**
1. Problema, evidência, impacto e correção mínima.
2. Problema, evidência, impacto e correção mínima.
3. Problema, evidência, impacto e correção mínima.

**Limitações:** pontos que não puderam ser verificados.

## Lembre-se

- Priorize evidências reproduzíveis.
- Respeite o ambiente e o escopo autorizado.
- Utilize apenas ambientes isolados ou mocks para simulações.
- Não execute ações destrutivas.
- Não altere o código sem solicitação explícita.
- Não exponha credenciais ou dados privados no relatório.
- Não aplique correções silenciosas em segredos.
- Não considere a ausência de testes como prova de segurança.
- Seja objetivo: a finalidade é ajudar a decidir se a alteração pode ser aprovada com segurança.