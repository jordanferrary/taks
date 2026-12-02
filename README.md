# Tasks Workspace

Painel estático para gerenciamento de projetos e tarefas, sem dependências ou servidor próprio. HTML, CSS e JavaScript; inspirado em dashboards internos de produção.

## Publicar

No repositório **taks**, abra Settings → Pages → Build and deployment, escolha Deploy from a branch, branch main e pasta / (root). Salve. O endereço esperado é https://jordanferrary.github.io/taks/ após a publicação ser concluída.

## Configurar a equipe

1. Use o repositório de dados já configurado, **jordanferrary/tasks-data**, com visibilidade privada e branch padrão. Nunca armazene tarefas reais no repositório público taks.
2. Convide os funcionários autorizados como colaboradores com acesso de escrita.
3. Cada pessoa deve autenticar-se com sua própria conta GitHub e criar um fine-grained personal access token limitado exclusivamente ao repositório privado de dados, com Contents: Read and write (Metadata: Read obrigatório). Defina expiração curta no GitHub. Algumas organizações exigem aprovação do token; o GitHub pode restringir fine-grained tokens de colaboradores externos, dependendo do proprietário e das políticas. Não use um token compartilhado ou com acesso amplo.
4. No painel, informe somente seu token. O endereço jordanferrary/tasks-data já está configurado no código. O arquivo workspace.json é criado no primeiro salvamento e sincronizado pela API oficial. O modo de demonstração não requer GitHub e salva somente neste navegador.

## Sessão e segurança

- Por padrão, o token fica apenas na memória da página. A opção de lembrar acesso grava o token em localStorage, com prazo máximo de sete dias, sem renovação automática.
- Ao abrir o site, ao voltar à aba ou durante a execução, o painel verifica a validade e remove a sessão expirada. Um navegador fechado não executa código; portanto, a limpeza física ocorre na próxima abertura/execução. A expiração real e a revogação do token devem ser configuradas no GitHub.
- LocalStorage não é um cofre: scripts da mesma origem e extensões com acesso podem ler o token. Sites GitHub Pages do mesmo usuário compartilham a origem github.io. Para uso interno real, prefira um domínio dedicado à aplicação e mantenha a opção de lembrar desmarcada; uma solução com backend e autenticação por cookie HttpOnly é mais robusta.
- Nunca insira credenciais em commits, arquivos, URLs ou mensagens. Não há credencial embutida no código.
- O site público não concede acesso ao repositório privado; a API do GitHub verifica as permissões. O nome de um responsável é um campo de texto, não uma permissão individual de tarefa.
- Sair ou expirar a sessão não apaga os projetos já sincronizados. Alterações não sincronizadas ficam em memória enquanto a sessão estiver ativa. Não há armazenamento remoto de dados de demonstração.

## Operação

Crie projetos, agrupe-os por categoria, edite descrições e adicione tarefas com responsável, prioridade, prazo e status. Arraste tarefas entre colunas no desktop ou altere o status pelo editor, inclusive no celular.

Cada edição dispara um salvamento no GitHub. Use Atualizar para receber modificações de outros membros. A gravação usa o SHA da versão lida para impedir sobrescrita silenciosa em edições simultâneas; em caso de conflito, preserve manualmente a alteração pendente, atualize e reaplique. Não há edição colaborativa em tempo real. O histórico do GitHub retém versões antigas dos dados.

## Arquivos

- index.html — estrutura
- style.css — interface responsiva
- app.js — autenticação, editor, Kanban e persistência
