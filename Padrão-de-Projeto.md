<html>
<body>
<!--StartFragment--><h2>Estrutura Padrão para Padrão de Projeto</h2><h3>1. Introdução</h3><p>Esta documentação descreve os padrões para o desenvolvimento de software na equipe, garantindo consistência, qualidade e colaboração eficiente. Tais padrões são flexíveis e podem ser ajustados para se adaptar ao perfil e ao comportamento da equipe ao longo do desenvolvimento.</p><hr><h3>2. Padrão para Criação de Branches</h3><p>Utilizamos o fluxo de trabalho baseado no <strong>Git Flow</strong>, organizando as branches da seguinte forma:</p><h4>2.1 Estrutura de Branches</h4><p><strong>main</strong>: Contém apenas versões estáveis e prontas para produção.</p><p><strong>develop</strong>: Branch principal de desenvolvimento, onde novas funcionalidades são integradas.</p><p><strong>feature branches (working branches)</strong>: Usadas para o desenvolvimento de novas funcionalidades.</p><p><strong>release branches</strong>: Criadas a partir da <code>develop</code> para preparar versões para produção.</p><p><strong>hotfix branches</strong>: Criadas a partir da <code>main</code> para corrigir problemas críticos em produção.</p><p><strong>bugfix branches</strong>: Criadas a partir da <code>develop</code> para corrigir bugs detectados durante o desenvolvimento.</p><h4>2.2 Convenção de Nomes para Branches</h4><p>As branches seguem o seguinte padrão, em inglês:</p><pre><code class="language-plaintext">(tipo-de-commit)/id-requisito/id-task/short-description
</code></pre><p>Exemplos:</p><pre><code class="language-plaintext">feat/R-1/id123/google-authentication
bugfix/R-2/id124/fix-login-error
hotfix/R-3/id125/fix-prod-bug
release/R-4/id126/version-1.2.0
</code></pre><hr><h3>3. Padrão para Criação de Commits</h3><p>Adotamos o formato <a target="_blank" href="https://www.conventionalcommits.org/en/v1.0.0/">Conventional Commits</a>, utilizando o padrão <strong>GITMOJI</strong> para categorizar commits de maneira visual.</p><figure class="table">
Tipo (Keyword) | Gitmoji | Exemplo de Uso
-- | -- | --
feat | ✨ | ✨ (feat): add user authentication
fix | 🐛 | 🐛 (fix): button alignment in mobile
docs | 📝 | 📝 (docs): update API examples
style | 🎨 | 🎨 (style): format CSS files
refactor | ♻️ | ♻️ (refactor): simplify login logic
perf | ⚡ | ⚡ (perf): optimize image loading
test | ✅ ou 🧪 | ✅ (test): add login unit tests
chore | 🔧 ou ⚰️ | 🔧 (chore): update dependencies
build | 📦 | 📦 (build): upgrade webpack config
ci | 💚 | 💚 (ci): fix GitHub Actions workflow
merge | 🔀 | 🔀 (merge):'feat/id123/login-screen'
revert | ⏪ | ⏪ (revert): remove experimental feature
security | 🔒 | 🔒 (security): patch SQL injection
breaking | 💥 | 💥 (feat!): remove deprecated API

</figure><h4>3.1 Instalação do gitmoji-cli</h4><h4>3.1.1 Instale o Node.js e npm (caso ainda não tenha)</h4><p>Siga as instruções no site oficial: <a target="_blank" href="https://nodejs.org/">https://nodejs.org/</a></p><h4>3.1.2 Instale o gitmoji-cli globalmente:</h4><pre><code class="language-plaintext">npm install -g gitmoji-cli
</code></pre><h3>3.2 Configuração e Uso do gitmoji-cli</h3><p>Para configurar o <code>gitmoji-cli</code>, execute:</p><pre><code class="language-plaintext">gitmoji -i
</code></pre><p>Isso ativará o modo interativo para commits com emojis.</p><h3>3.3 Exemplo de Configuração</h3><p>Para garantir que todos os commits sigam o padrão:</p><pre><code class="language-plaintext">gitmoji --config enable-emoji
</code></pre><h3>3.4 Criando um Commit com gitmoji-cli</h3><pre><code class="language-plaintext">gitmoji -c
</code></pre><p>Escolha o emoji adequado, adicione a descrição e finalize.</p><hr><h3>4. Padrão de Documentação de Endpoints</h3><p>A documentação dos endpoints deve seguir o padrão <strong>Swagger</strong>, incluindo:</p><p>Descrição clara do endpoint.</p><p>Parâmetros e tipos de dados.</p><p>Exemplos de requisição e resposta.</p><p>Códigos de status HTTP.</p><hr><h3>5. Padrão para Pull Requests (PR)</h3><p>O título do PR deve seguir o formato:</p><pre><code class="language-plaintext">(palavra-chave): (id-requisito)/id(id-task)/breve descrição
</code></pre><p>Exemplo:</p><pre><code class="language-plaintext">Feat: R1/id42/adicionar funcionalidade de exportação de relatórios
</code></pre><p>A descrição do PR <strong>DEVE</strong> referenciar a ID da task associada.</p><p>A descrição do PR desejavelmente deve incluir:</p><p>Objetivo da alteração.</p><p>Referência a issues relacionadas, se aplicável.</p><p>Caso sua task não pertença a um tipo de requisito, apenas deixe sem.</p><p>Exemplo:</p><pre><code class="language-plaintext">Feat: id42/adicionar funcionalidade de exportação de relatórios
</code></pre><hr><h3>6. Regras de Revisão de PR</h3><p>O PR deve ser revisado por pelo menos <strong>um outro desenvolvedor</strong> antes de ser mesclado.</p><p>O código deve seguir os padrões definidos pela equipe.</p><p>Feedbacks devem ser claros e objetivos.</p><hr><h3>7. Regras para Criação de Tasks</h3><p>A descrição e critérios de aceitação devem ser claros e bem definidos.</p><p>O escopo da task deve ser pequeno o suficiente para ser concluído dentro de um sprint, sendo idealmente fragmentado em pequenas tarefas para a entrega constante e visível progresso.</p><!--EndFragment-->
</body>
</html>Estrutura Padrão para Padrão de Projeto

1. Introdução

Esta documentação descreve os padrões para o desenvolvimento de software na equipe, garantindo consistência, qualidade e colaboração eficiente. Tais padrões são flexíveis e podem ser ajustados para se adaptar ao perfil e ao comportamento da equipe ao longo do desenvolvimento.



2. Padrão para Criação de Branches

Utilizamos o fluxo de trabalho baseado no Git Flow, organizando as branches da seguinte forma:

2.1 Estrutura de Branches

main: Contém apenas versões estáveis e prontas para produção.

develop: Branch principal de desenvolvimento, onde novas funcionalidades são integradas.

feature branches (working branches): Usadas para o desenvolvimento de novas funcionalidades.

release branches: Criadas a partir da develop para preparar versões para produção.

hotfix branches: Criadas a partir da main para corrigir problemas críticos em produção.

bugfix branches: Criadas a partir da develop para corrigir bugs detectados durante o desenvolvimento.

2.2 Convenção de Nomes para Branches

As branches seguem o seguinte padrão, em inglês:

(tipo-de-commit)/id-requisito/id-task/short-description


Exemplos:

feat/R-1/id123/google-authentication
bugfix/R-2/id124/fix-login-error
hotfix/R-3/id125/fix-prod-bug
release/R-4/id126/version-1.2.0




3. Padrão para Criação de Commits

Adotamos o formato [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), utilizando o padrão GITMOJI para categorizar commits de maneira visual.

Tipo (Keyword)

Gitmoji

Exemplo de Uso

feat

✨

✨ (feat): add user authentication

fix

🐛

🐛 (fix): button alignment in mobile

docs

📝

📝 (docs): update API examples

style

🎨

🎨 (style): format CSS files

refactor

♻️

♻️ (refactor): simplify login logic

perf

⚡

⚡ (perf): optimize image loading

test

✅ ou 🧪

✅ (test): add login unit tests

chore

🔧 ou ⚰️

🔧 (chore): update dependencies

build

📦

📦 (build): upgrade webpack config

ci

💚

💚 (ci): fix GitHub Actions workflow

merge

🔀

🔀 (merge):'feat/id123/login-screen'

revert

⏪

⏪ (revert): remove experimental feature

security

🔒

🔒 (security): patch SQL injection

breaking

💥

💥 (feat!): remove deprecated API

3.1 Instalação do gitmoji-cli

3.1.1 Instale o Node.js e npm (caso ainda não tenha)

Siga as instruções no site oficial: https://nodejs.org/

3.1.2 Instale o gitmoji-cli globalmente:

npm install -g gitmoji-cli


3.2 Configuração e Uso do gitmoji-cli

Para configurar o gitmoji-cli, execute:

gitmoji -i


Isso ativará o modo interativo para commits com emojis.

3.3 Exemplo de Configuração

Para garantir que todos os commits sigam o padrão:

gitmoji --config enable-emoji


3.4 Criando um Commit com gitmoji-cli

gitmoji -c


Escolha o emoji adequado, adicione a descrição e finalize.



4. Padrão de Documentação de Endpoints

A documentação dos endpoints deve seguir o padrão Swagger, incluindo:

Descrição clara do endpoint.

Parâmetros e tipos de dados.

Exemplos de requisição e resposta.

Códigos de status HTTP.



5. Padrão para Pull Requests (PR)

O título do PR deve seguir o formato:

(palavra-chave): (id-requisito)/id(id-task)/breve descrição


Exemplo:

Feat: R1/id42/adicionar funcionalidade de exportação de relatórios


A descrição do PR DEVE referenciar a ID da task associada.

A descrição do PR desejavelmente deve incluir:

Objetivo da alteração.

Referência a issues relacionadas, se aplicável.

Caso sua task não pertença a um tipo de requisito, apenas deixe sem.

Exemplo:

Feat: id42/adicionar funcionalidade de exportação de relatórios




6. Regras de Revisão de PR

O PR deve ser revisado por pelo menos um outro desenvolvedor antes de ser mesclado.

O código deve seguir os padrões definidos pela equipe.

Feedbacks devem ser claros e objetivos.



7. Regras para Criação de Tasks

A descrição e critérios de aceitação devem ser claros e bem definidos.

O escopo da task deve ser pequeno o suficiente para ser concluído dentro de um sprint, sendo idealmente fragmentado em pequenas tarefas para a entrega constante e visível progresso.