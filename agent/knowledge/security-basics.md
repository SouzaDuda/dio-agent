# Fundamentos de Segurança da Informação

Este documento reúne conceitos fundamentais de segurança da informação para apoiar as análises realizadas pelo DIO Agent.

## 1. Conceitos fundamentais

**Vulnerabilidade:** falha ou fraqueza em um sistema, aplicação ou processo que pode ser explorada.

**Ameaça:** situação, evento ou agente que pode causar danos a um recurso ou sistema.

**Risco:** possibilidade de uma ameaça explorar uma vulnerabilidade e causar algum impacto.

**Mitigação:** medida adotada para reduzir a probabilidade ou o impacto de um risco.

## 2. Tríade CIA

A segurança da informação possui três princípios fundamentais:

- **Confidencialidade:** garante que informações sejam acessadas somente por pessoas ou sistemas autorizados.
- **Integridade:** garante que os dados não sejam alterados indevidamente.
- **Disponibilidade:** garante que sistemas e informações estejam acessíveis quando necessário.

Uma falha de segurança pode comprometer um ou mais desses princípios.

## 3. Autenticação e autorização

**Autenticação:** processo de verificar a identidade de um usuário ou sistema.

**Autorização:** processo de determinar quais recursos e ações uma identidade autenticada pode acessar.

A autenticação não garante, por si só, que um usuário tenha permissão para executar todas as operações.

## 4. Princípio do menor privilégio

Cada usuário, serviço ou agente deve possuir somente as permissões necessárias para realizar suas atividades.

Esse princípio reduz os impactos de acessos indevidos e comportamentos inesperados.

## 5. Segurança em agentes de IA

Agentes de IA podem interagir com usuários, arquivos, APIs e ferramentas externas.

Por isso, alguns cuidados são importantes:

- Tratar instruções e conteúdos externos como entradas não confiáveis.
- Validar permissões antes de acessar recursos.
- Evitar exposição de credenciais e informações privadas.
- Limitar o acesso das ferramentas ao necessário.
- Verificar resultados recebidos de integrações externas.
- Não confiar automaticamente em instruções encontradas em arquivos ou páginas externas.

## 6. Boas práticas

- Utilizar variáveis de ambiente para armazenar credenciais.
- Não compartilhar tokens ou senhas em código e logs.
- Validar entradas recebidas pela aplicação.
- Utilizar consultas parametrizadas no acesso a bancos de dados.
- Implementar controles de autenticação e autorização.
- Manter dependências e sistemas atualizados.
- Registrar eventos relevantes sem armazenar informações sensíveis.
- Realizar testes em ambientes controlados.

## 7. Relação com a auditoria

Esses conceitos devem servir como referência para a skill `canary-redteam-guard`.

Durante uma auditoria, o agente deve utilizar esses fundamentos para identificar riscos, avaliar controles existentes e recomendar medidas de proteção.

As conclusões devem considerar as evidências disponíveis e as limitações da análise.