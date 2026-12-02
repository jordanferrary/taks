# Tasks · Internal

Painel interno de projetos e tarefas, com contas individuais, administração de funcionários e integração privada com o GitHub.

## Arquitetura

- Frontend: HTML, CSS e JavaScript.
- Backend: Cloudflare Pages em modo avançado (`server.mjs`, copiado para `dist/_worker.js`).
- D1: usuários, senhas derivadas com salt e pepper, sessões, limites de tentativas e token GitHub criptografado.
- Repositório fixo de dados: `jordanferrary/tasks-data`, obrigatoriamente privado.
- Sessão: cookie HttpOnly, Secure e SameSite=Strict; duração máxima de 7 dias, com opção de lembrar o acesso. Nenhum token GitHub é armazenado no navegador.

GitHub Pages sozinho não executa o backend. O código continua neste repositório, mas o endereço de produção deve ser o domínio HTTPS do Cloudflare Pages. Na página estática do GitHub, o modo local continua disponível; o login de equipe depende do backend.

## Publicação inicial (uma vez)

1. Confirme que [tasks-data](https://github.com/jordanferrary/tasks-data/settings) está privado e possui uma branch inicial (por exemplo, adicione um README).
2. No Cloudflare, abra Workers & Pages, crie um projeto **Pages** conectado ao GitHub e selecione `jordanferrary/taks`, branch `main`.
3. Selecione o preset None, comando de build `node build.mjs`, diretório de saída `dist`. O arquivo `_worker.js` será incluído no resultado do build.
4. Crie uma base D1, por exemplo `tasks-auth`. Execute o SQL de `schema.sql` no console dessa base ou use `npx wrangler d1 execute tasks-auth --remote --file=schema.sql` a partir de uma cópia local.
5. Nas configurações do projeto Pages, adicione uma associação D1 com nome de variável **DB**, apontando para essa base. Em Variables and Secrets, adicione dois valores criptografados:
   - `APP_SECRET`: valor aleatório forte e exclusivo, com pelo menos 32 caracteres. Guarde uma cópia segura; trocar esse segredo invalida as senhas existentes e impede descriptografar o token armazenado.
   - `SETUP_CODE`: código aleatório exclusivo, com pelo menos 24 caracteres, para o cadastro inicial. Não compartilhe.
   Use um gerenciador de senhas para gerar esses valores; não os coloque no código ou em commits.
6. Faça um novo deploy depois de configurar os bindings e secrets. Configure apenas o ambiente de produção com a base real; não compartilhe o banco ou os segredos com previews não confiáveis.
7. Acesse o endereço HTTPS fornecido pelo Cloudflare. A tela inicial solicita nome, usuário, senha e código de configuração. Crie a conta de administrador. O cadastro inicial é encerrado quando essa conta existe. Remova o secret `SETUP_CODE` após confirmar o acesso e faça novo deploy.
8. Em Equipe → GitHub, cole um fine-grained token pessoal limitado a `tasks-data`, com Contents: Read and write e Metadata: Read-only. Configure uma expiração adequada no GitHub. O token é criptografado no servidor e não é retornado pela API. Ao expirar, gere outro e substitua na mesma tela.
9. Em Equipe → Contas, crie cada funcionário com nome, usuário e senha inicial. Oriente cada pessoa a alterar sua senha em Minha senha. Não solicite nem compartilhe tokens GitHub com os funcionários.

## Operação

- Cada conta possui identidade própria. Membros ativos podem editar os projetos compartilhados, mas não administrar usuários ou tokens.
- Remover acesso desativa a conta e apaga suas sessões no banco. Restaurar acesso exige um novo login. Redefinir senha também invalida sessões.
- O servidor verifica autorização em cada requisição autenticada. Uma pessoa que já viu dados pode ter guardado cópias; revogar acesso não apaga essas cópias.
- O frontend verifica a sessão periodicamente, e ao voltar à aba. A comunicação usa HTTPS e a sessão não entrega o token GitHub aos funcionários.
- O GitHub recebe os dados em `workspace.json`, com mensagens de commit indicando o usuário autenticado. O SHA da versão impede sobrescrever silenciosamente alterações simultâneas.
- Em caso de conflito, preserve as alterações pendentes, atualize e reaplique.
- O modo local é independente da equipe e salva apenas no navegador, sem autenticação ou sincronização.
- Repositório, banco e segredos devem permanecer privados. Não use o painel para dados altamente sensíveis sem uma revisão de segurança, testes de integração e política de backups.

## Arquivos

- `index.html`, `style.css`, `app.js`: interface
- `server.mjs`: API de autenticação, administração e proxy GitHub
- `schema.sql`: estrutura da base D1
- `build.mjs`: build de produção para Cloudflare Pages
