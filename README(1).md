# ANB PLAN — Fase 05: integração inicial com servidor

Esta fase conecta a interface v3.8 à API para **login, consulta, cadastro, edição e arquivamento de Clientes e Ordens de Serviço**. A interface visual principal foi preservada.

## O que está integrado
- Login com código da empresa, e-mail e senha via `POST /auth/login`.
- Token mantido somente na memória da aba; ao atualizar a página, será necessário entrar novamente.
- Carregamento de Clientes e OS a partir da API após autenticação.
- Cadastro e edição de clientes (`POST/PATCH /clients`) e arquivamento (`DELETE /clients/{id}`).
- Cadastro e edição de OS (`POST/PATCH /work-orders`) e arquivamento (`DELETE /work-orders/{id}`).
- Isolamento por empresa e permissões continuam aplicados pela API.
- O endereço HTTPS da API é configurado na tela de entrada e guardado no navegador.

## O que ainda NÃO está integrado
Materiais/estoque, composições de materiais, movimentações, financeiro, agenda, relatórios e cadastro organizacional da equipe ainda usam `localStorage` do navegador. Esses módulos **não sincronizam entre aparelhos** nesta fase. Não use dados reais de clientes ou financeiros.

## Preparação
1. Use a base da Fase 04 e aplique os arquivos SQL `001_base.sql`, `002_clientes_obras.sql`, `003_auth_hardening.sql` e `004_tenant_code.sql` em ordem.
2. Configure `DATABASE_URL`, `JWT_SECRET` (mínimo 32 caracteres) e `ALLOWED_ORIGINS` com a origem HTTPS exata onde a interface ficará hospedada.
3. Instale dependências: `pip install -r api/requirements.txt`.
4. Crie a empresa e o primeiro administrador pelo bootstrap documentado na Fase 04.
5. Publique a API e a interface em hospedagem HTTPS. Não coloque segredos no HTML ou no repositório.
6. Abra a interface, informe a URL HTTPS da API, código da empresa, e-mail e senha.

## Testes obrigatórios antes de publicar para uso real
- Confirmar `/health` e `/health/database`.
- Entrar com usuário de cada perfil e verificar permissões.
- Criar, editar, arquivar e recarregar clientes e OS.
- Confirmar que uma empresa não enxerga dados de outra.
- Testar erros de rede, token expirado, campos inválidos e duplicidade de número de OS.
- Fazer backup e testar restauração do PostgreSQL.
- Revisão independente de segurança, política de senha, limitação de tentativas, recuperação/revogação de sessão e monitoramento.

## Importante
Este pacote é uma versão de integração para testes, não uma publicação pronta para operação. A URL da API precisa estar em HTTPS e a variável `ALLOWED_ORIGINS` deve corresponder exatamente à origem do site. Não abra o PostgreSQL à internet pública.
