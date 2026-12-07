# Gerinfra — guia de implantação e reprodução (Sprint 4)

> **Objetivo:** permitir que a professora ou outra pessoa execute o Gerinfra localmente e, se desejar, reproduza a hospedagem que configuramos para a demonstração. Este guia descreve o ambiente usado na Sprint 4, não um serviço institucional da UFPE.
>
> **Última revisão:** dezembro de 2026. Telas e limites dos provedores podem mudar; confirme os valores apresentados nos respectivos painéis.

## 1. O que foi entregue

O Gerinfra é uma aplicação web para gestão de manutenções no CIn-UFPE. Há três perfis: **solicitante** (abre e acompanha chamados), **gestor** (triagem, alocação, acompanhamento, periódicas e indicadores) e **equipe** (atendimento dos chamados da especialidade atribuída). O sistema mantém registros e mensagens, suporta fotos anexadas aos chamados e possui indicadores gerenciais.

| Camada | Tecnologia | Hospedagem que utilizamos |
| --- | --- | --- |
| Interface | React 18, Vite, Cinnamon | Vercel |
| API | NestJS 11, Prisma, Node.js 24 | Render — serviço web **Node**, plano gratuito |
| Identidade | Keycloak 26.8.2, OIDC, JWT | Render — serviço web **Docker**, plano gratuito |
| Banco da aplicação | PostgreSQL (Neon, projeto separado) | Neon |
| Banco do Keycloak | PostgreSQL (Neon, outro projeto) | Neon |
| Código e configuração versionada | GitHub | Branch `deploy/producao-2026` |

**Endereços do ambiente que montamos** (para referência; em uma instalação nova, use os endereços gerados na sua conta):

- Interface: https://gerinfra-front-neto.vercel.app
- API: https://gerinfra-api.onrender.com
- Autenticação: https://gerinfra-auth.onrender.com/auth/
- Console administrativo: https://gerinfra-auth.onrender.com/auth/admin/

O **HTTPS** público é fornecido pela Vercel e pelo Render (TLS no proxy da plataforma). O Keycloak cuida da autenticação e dos papéis, **não** da emissão de certificados HTTPS.

## 2. Escolha entre execução local e hospedagem

### Alternativa A — executar no computador (recomendada para correção acadêmica)

1. Instale **Node.js 24**, npm e Docker com Docker Compose.
2. Extraia o ZIP da branch `deploy/producao-2026`.
3. Entre na pasta `gerinfra` e siga o arquivo [`../README.md`](../README.md), seção **Executar no Windows ou Linux**.
4. O Compose padrão inicia PostgreSQL e Keycloak; em terminais separados, instale e execute API e frontend. Há uma opção `docker compose --profile full up -d --build` descrita no README para subir todos os serviços em containers.
5. O Keycloak local importa contas de demonstração e o realm `Local` pelo arquivo `gerinfra-back/setup/realm.json`. **Essas contas locais não são contas da produção.**

**Não é necessário ter acesso às nossas contas Vercel, Render ou Neon para executar localmente.** O banco local começa separado, e o README explica como criar registros de demonstração. Em uma máquina nova, podem ser necessários ajustes locais de portas e dependências.

### Alternativa B — instalar uma cópia online

Siga as próximas seções, preferencialmente nesta ordem:

1. Criar **dois bancos no Neon**.
2. Publicar o **Keycloak** no Render e importar o realm.
3. Publicar a **API** no Render.
4. Publicar o **frontend** na Vercel.
5. Ajustar URLs autorizadas do Keycloak, configurar perfis e testar o fluxo completo.

**Importante:** use um banco novo e credenciais novas. Nunca aponte uma cópia de avaliação para o banco de produção existente. A hospedagem nos planos gratuitos pode entrar em repouso após inatividade e não tem as mesmas garantias de um ambiente pago.

## 3. Antes de começar: GitHub e segurança

- Repositório: https://github.com/GeraldoMuniz/Projeto-DS
- Branch que contém a configuração da implantação: **`deploy/producao-2026`**. A branch `main` não necessariamente inclui as últimas alterações.
- Download: escolha a branch e use **Code > Download ZIP**. Para implantar com integração Git, conecte o repositório nas contas Vercel e Render e selecione essa branch.
- Não envie senhas, chaves, tokens ou strings de conexão reais por e-mail, mensagens, README, commit ou ZIP. Defina-os diretamente nos painéis dos provedores.
- Os arquivos `.env.example` trazem **exemplos locais**, não os segredos de produção.
- O arquivo `gerinfra-front/.env.production` do repositório ainda usa URLs locais como base; **na hospedagem Vercel, configure as variáveis VITE_ no painel** e gere um novo build.
- O ZIP não contém o banco Neon, as contas criadas no Keycloak online nem fotos/chamados/mensagens da produção. O schema e as migrations necessários para criar a estrutura do banco estão em `gerinfra-back/prisma/`.

## 4. Neon — criar e preparar os bancos PostgreSQL

Usamos **dois projetos Neon separados**, um para os dados da aplicação e outro para o Keycloak:

- Banco da aplicação: projeto `gerinfra-db`, banco `gerinfra`.
- Banco da autenticação: projeto `gerinfra-keycloak-db`, banco `keycloak`.

Passos para uma cópia:

1. Entre no painel Neon e crie um projeto PostgreSQL para a aplicação. Crie ou confirme o nome do banco `gerinfra` e copie a **connection string** para uso no backend.
2. Crie um **segundo projeto** para o Keycloak e use o banco `keycloak`. Copie o host, usuário e senha que serão configurados no Render.
3. Prefira as strings de conexão sugeridas pelo próprio Neon. Ative SSL conforme a string fornecida pelo serviço; não remova o parâmetro de SSL sem motivo.
4. Não publique as strings de conexão no repositório. A senha de cada banco deve ficar apenas nas variáveis de ambiente do respectivo serviço.
5. A API aplica as **migrations do Prisma** ao iniciar com `npm run start:prod`. Para executar manualmente, na pasta `gerinfra/gerinfra-back`, configure `DATABASE_URL` para o banco novo e rode `npm ci`, `npm run prisma:generate` e `npm run migration:run`.

A estrutura de chamados, mensagens, manutenções periódicas e imagens é criada pelo Prisma. Isso **não importa dados reais do ambiente anterior**. No Neon da aplicação, as imagens anexadas estão representadas pela tabela `ticket_images`, por isso também não entram no ZIP do código.

## 5. Render — publicar o Keycloak (Docker)

É o serviço de autenticação; o Gerinfra usa o realm **`Local`** e os clientes **`gerinfra-front`** e **`gerinfra-back`**.

### Criar o serviço

1. No Render, selecione **New > Web Service** e conecte o repositório do GitHub.
2. Escolha a branch `deploy/producao-2026`.
3. Selecione a implantação por **Docker**.
4. Ajuste **Dockerfile Path**: `gerinfra/keycloak/Dockerfile`.
5. Ajuste **Docker Build Context Directory**: `gerinfra/keycloak`.
6. Escolha a região que desejar (usamos **Virginia**) e o plano gratuito, se estiver disponível.
7. Depois de criar, confira os logs de build e inicialização em **Logs**. O container escuta na porta **10000**.

O Dockerfile versionado usa **Keycloak 26.8.2**, `KC_CACHE=local`, `KC_HTTP_ENABLED=true`, `KC_HTTP_RELATIVE_PATH=/auth` e `KC_HTTP_PORT=10000`. Ele também copia `keycloak/realm-production.json` para importação no primeiro início do realm.

### Variáveis de ambiente do Keycloak

No menu **Environment** do serviço, configure:

| Variável | Valor ou finalidade |
| --- | --- |
| `KC_DB` | `postgres` |
| `KC_DB_URL` | JDBC de seu banco Neon, por exemplo `jdbc:postgresql://HOST:5432/keycloak?sslmode=require` |
| `KC_DB_USERNAME` | Usuário do banco Keycloak no Neon |
| `KC_DB_PASSWORD` | Senha do banco Keycloak |
| `KC_HOSTNAME` | URL HTTPS pública do Keycloak, com hostname correto |
| `KC_HTTP_ENABLED` | `true` |
| `KC_HTTP_PORT` | `10000` |
| `KC_HTTP_RELATIVE_PATH` | `/auth` |
| `KC_PROXY_HEADERS` | `xforwarded` |
| `KC_CACHE` | `local` (também configurada no Dockerfile) |
| `KC_BOOTSTRAP_ADMIN_USERNAME` | Usuário inicial administrativo, **não** um usuário da aplicação |
| `KC_BOOTSTRAP_ADMIN_PASSWORD` | Senha forte gerada para o administrador inicial |
| `JAVA_OPTS_APPEND` | Ajustes de memória, explicados abaixo |

Na nossa configuração, o Keycloak precisou de ajustes para caber na memória do Render gratuito. Um exemplo do ajuste usado foi:

~~~text
-Xms48m -Xmx192m -XX:MaxMetaspaceSize=192m -XX:ActiveProcessorCount=1 -XX:ParallelGCThreads=1 -XX:ConcGCThreads=1 -Xss512k -XX:+ExitOnOutOfMemoryError
~~~

Esse ajuste é **específico do ambiente pequeno da demonstração**: monitore os logs e revise os limites em outra máquina ou plano. Não trate esses parâmetros como recomendação universal.

### Primeiro acesso e importação do realm

1. Abra `https://SEU-AUTH.onrender.com/auth/admin/`.
2. Entre com as credenciais administrativas iniciais definidas nas variáveis `KC_BOOTSTRAP_ADMIN_*`.
3. Confirme que o realm **`Local`** existe, está habilitado e contém os clients `gerinfra-front` e `gerinfra-back`.
4. O usuário de **administração do Keycloak** é diferente de uma conta **gestora do Gerinfra**. Crie posteriormente um administrador permanente no realm `master`, confirme que ele funciona e só então desative/remova o bootstrap temporário.
5. **O arquivo de importação não substitui automaticamente um realm já existente no banco.** Se mudar o JSON após a criação, edite as configurações no console Keycloak ou realize uma importação controlada em banco novo. Não apague um banco com usuários/chamados para “forçar” importação.

**Domínio novo?** O JSON do repositório contém redirecionamentos do nosso endereço `gerinfra-front-neto.vercel.app`. Se você usar outra URL, ajuste em **Clients > gerinfra-front**:

- **Valid redirect URIs**: `https://SEU-FRONT.vercel.app/*`.
- **Web origins**: `https://SEU-FRONT.vercel.app`.
- Redirecionamento pós-logout correspondente ao novo frontend.
- Fluxo **Authorization Code**, cliente **público**, PKCE **S256**.

Em uma implantação nova, o ideal é atualizar também o arquivo `realm-production.json` *antes* da primeira importação.

## 6. Render — publicar a API NestJS (Node.js)

**Configuração real usada na Sprint 4:** serviço web do Render com runtime **Node.js**, e não Docker. Há um Dockerfile do backend no repositório para execução alternativa, mas **a nossa API online usa os comandos abaixo**.

1. Crie outro **Web Service** no Render e conecte o mesmo repositório.
2. Selecione a branch `deploy/producao-2026`, runtime **Node** e plano gratuito (quando disponível).
3. No Render, deixe **Root Directory** vazio, usando a raiz do repositório.
4. **Build Command**:

~~~bash
cd gerinfra/gerinfra-back && npm ci && npm run prisma:generate && npm run build
~~~

5. **Start Command**:

~~~bash
cd gerinfra/gerinfra-back && npm run start:prod
~~~

6. Configure as variáveis em **Environment**:

| Variável | Valor ou finalidade |
| --- | --- |
| `NODE_VERSION` | `24.11.1` (versão que configuramos; use Node 24 compatível) |
| `NPM_CONFIG_PRODUCTION` | `false`, para instalar dependências de compilação no build |
| `NODE_ENV` | `production` |
| `DATABASE_URL` | String de conexão do **banco Gerinfra**, não do banco Keycloak |
| `API_PREFIX` | `gerinfra/api` |
| `KEYCLOAK_AUTH_SERVER_URL` | `https://SEU-AUTH.onrender.com/auth` (URL pública, HTTPS, sem barra no final) |
| `KEYCLOAK_REALM` | `Local` |
| `KEYCLOAK_CLIENT_ID` | `gerinfra-back` |
| `CORS_ORIGINS` | `https://SEU-FRONT.vercel.app` (origem exata do frontend, sem caminho) |

7. Salve, implante e veja se o deploy chega a **Live**. Como o comando de início executa `npm run migration:run`, confirme que a conexão com o Neon e as migrations não apresentam erro.
8. Endereço de referência: `https://gerinfra-api.onrender.com`. A base de endpoints configurada na interface é `/gerinfra/api/v1`.

**Atenção:** `KEYCLOAK_AUTH_SERVER_URL` precisa usar o mesmo endereço público que o Keycloak anuncia como emissor do JWT. Um hostname interno diferente pode fazer a verificação do emissor falhar. O backend verifica assinatura, validade, emissor e audiência do token com JWKS.

### Por que não colocamos a API em Docker no Render?

O projeto possui `gerinfra-back/Dockerfile`, mas a hospedagem que funcionou foi feita como **serviço Node.js**. A documentação anterior misturava essas duas opções. Para reproduzir fielmente a Sprint 4, use as configurações Node acima.

## 7. Vercel — publicar o frontend React + Vite

1. No painel Vercel, use **Add New > Project** e importe o repositório GitHub.
2. Configure **Root Directory** como `gerinfra/gerinfra-front`.
3. Selecione o framework **Vite**, versão do Node **24.x** e a branch de produção apropriada (a versão da Sprint 4 está em `deploy/producao-2026`).
4. Use os comandos `npm ci` para instalação e `npm run build` para build; o diretório de saída é `dist`.
5. Em **Environment Variables**, configure os valores da **nova** implantação:

| Variável | Exemplo |
| --- | --- |
| `VITE_BASE_URL` | `/` |
| `VITE_API_URL` | `https://SEU-BACKEND.onrender.com/gerinfra/api/v1` |
| `VITE_KEYCLOAK_JSON` | JSON abaixo, em uma única linha |

~~~json
{"realm":"Local","auth-server-url":"https://SEU-AUTH.onrender.com/auth/","resource":"gerinfra-front","public-client":true}
~~~

6. Implante e abra o domínio gerado pela Vercel. A pasta `gerinfra/gerinfra-front` contém também `vercel.json`, que redireciona rotas da aplicação SPA para `index.html`.
7. Volte ao Keycloak e confirme que o domínio final está registrado em **Valid redirect URIs**, **Web origins** e configurações de logout do client `gerinfra-front`.
8. Volte ao Render da API e confirme que `CORS_ORIGINS` contém exatamente a origem HTTPS da Vercel.
9. **Se alterar uma variável VITE_ depois do build**, gere um **novo deploy** na Vercel: os valores são incorporados ao bundle no momento da compilação.

Os três componentes ficam assim:

~~~text
Navegador → Vercel (React/Vite)
         ↘ Render/Keycloak (login e tokens)
          ↘ Render/API (validação JWT e regras de negócio)
                         ↘ Neon/Gerinfra (chamados, mensagens e fotos)
             Render/Keycloak ↘ Neon/Keycloak (identidades e sessões)
~~~

## 8. Keycloak — criar contas e configurar permissões

Após o primeiro login do administrador do Keycloak:

1. No console administrativo, selecione o realm **`Local`** (e não `master`).
2. Abra **Users > Add user**, informe o nome de usuário, habilite a conta e salve.
3. Entre na aba **Credentials > Set password**. Defina uma senha segura. Use **Temporary = Off** para permitir login direto ou **On** se quiser exigir troca no primeiro acesso.
4. Em **Role mapping > Assign role**, filtre por **realm roles** e atribua os papéis conforme a função:

| Perfil | Realm roles obrigatórias |
| --- | --- |
| Gestor | `sys_gerinfra-admin` |
| Solicitante | `sys_gerinfra-users` |
| Equipe de Elétrica | `sys_gerinfra-team` + `sys_gerinfra-team-eletrica` |
| Equipe de Hidráulica | `sys_gerinfra-team` + `sys_gerinfra-team-hidraulica` |
| Equipe de Refrigeração | `sys_gerinfra-team` + `sys_gerinfra-team-refrigeracao` |
| Equipe de TI/Rede | `sys_gerinfra-team` + `sys_gerinfra-team-ti-rede` |
| Equipe de Mobiliário | `sys_gerinfra-team` + `sys_gerinfra-team-mobiliario` |

**Cada conta de equipe precisa de `sys_gerinfra-team` e exatamente uma especialidade**. Não atribua `sys_gerinfra-admin` a solicitantes ou equipes. As autorizações finais são validadas na API, não apenas escondidas na tela.

### Ajustes OIDC/JWT que precisaram ser feitos

No client **`gerinfra-front`**, confira:

- **Client scopes**: `basic` está associado como escopo **default**, além de `roles`, `profile` e `email`. O escopo `basic` foi fundamental para que o access token incluísse o identificador `sub`.
- O token de acesso tem as **realm roles** em `realm_access.roles`.
- O mapper de audiência `audience-gerinfra-back` inclui **`gerinfra-back`** no `aud` do **access token**.
- O frontend usa `gerinfra-front` como client público; a API espera `gerinfra-back` como audiência.
- O arquivo `keycloak/realm-production.json` versionado já contém o mapper de audiência e o escopo `basic` no client `gerinfra-front`.

**Erro que realmente enfrentamos:** a tela do gestor aparecia, mas os chamados retornavam **“Token sem identificação do usuário.”**. A solução foi colocar `basic` como **default client scope** do `gerinfra-front`, publicar a correção e **sair/entrar novamente**, para receber um token novo. Trocar apenas a role do gestor não corrigiria essa mensagem.

## 9. Teste funcional de ponta a ponta

Faça estes testes **com contas próprias de um ambiente novo**:

1. Abra o frontend pelo HTTPS e entre com um **solicitante**. Crie um chamado com local, tipo, urgência e descrição; se possível, anexe uma imagem.
2. Saia da conta e entre como **gestor**. Confirme que o chamado aparece no painel de triagem; atribua uma das equipes.
3. Entre com o usuário da **equipe correspondente**. Verifique a fila, inicie a análise/execução e registre uma conclusão ou retorno com justificativa.
4. Volte ao gestor para verificar status, retornos, mensagens, histórico, periódicas e **Gráficos e indicadores**.
5. Confira a visualização da imagem anexada, a separação de acessos por perfil e o funcionamento no navegador do computador e no celular.
6. Verifique se a API responde após longos períodos sem acesso; em serviços gratuitos, o primeiro acesso pode ter latência de inicialização.

**Atenção à diferença entre “deploy Live” e “sistema testado”:** ver o serviço em Live não comprova sozinho que o login, as permissões e todo o fluxo funcionam. Nós validamos o login de gestor e corrigimos um problema real de token; é necessário repetir os demais testes ao implantar uma nova cópia.

## 10. Problemas encontrados na Sprint 4 e suas soluções

| Sintoma | O que verificar / como resolvemos |
| --- | --- |
| Keycloak não sobe ou reinicia por memória insuficiente | Em Render gratuito, usar `KC_CACHE=local`, limitar JVM com `JAVA_OPTS_APPEND`, verificar logs de inicialização e uso de RAM. |
| Login funciona, mas API exibe “Token sem identificação do usuário.” | No client `gerinfra-front`, adicionar `basic` como **default scope**; depois fazer **logout/login**. |
| Frontend volta ao login logo após abrir o painel | Testar outro navegador ou janela anônima; limpar cookies/dados locais; investigar `signinSilent` e eventos de expiração. Isso pode ser causado pelo armazenamento/cookies e pela rotina de renovação da sessão. |
| Frontend mostra erro de rede/CORS | Conferir origem exata em `CORS_ORIGINS`, `VITE_API_URL` e protocolo HTTPS. Reimplantar após alterações. |
| Redirecionamento do Keycloak falha | Confirmar `Valid redirect URIs`, `Web origins`, hostname público e URL `/auth`. |
| API rejeita o token mesmo após login | Conferir realm `Local`, URL de issuer, roles, `sub`, mapper de audiência e client `gerinfra-back`. |
| Banco ou migrations falham | Confirmar banco correto, string `DATABASE_URL`, SSL, autorização do Neon e logs de `npm run migration:run`. |
| Primeira abertura demora após inatividade | Os serviços no Render gratuito podem **adormecer** e precisam despertar, especialmente o Keycloak. Uma demora inicial não prova falha. |
| Alteração em `VITE_*` não aparece no site | Variáveis Vite são de build: gere novo deploy na Vercel. |
| Edição do `realm-production.json` não muda usuários ou clients existentes | Realm já importado no PostgreSQL não é sobrescrito automaticamente. Ajuste no admin do Keycloak ou faça uma nova importação controlada. |

**Sobre HTTPS:** Vercel e Render fornecem o HTTPS público. O proxy do Render encaminha internamente para a porta HTTP do container Keycloak; isso **não** significa que o usuário esteja acessando o Keycloak sem HTTPS.

## 11. Atualização do projeto e operação

- O código está no GitHub. Mudanças de código ou dependências exigem um novo build/deploy no serviço correspondente.
- Nos serviços Render que configuramos, o **Auto-Deploy estava desativado**. Se você alterar o repositório e desejar que essas mudanças entrem em produção, faça o deploy manual pelo painel ou configure sua política de deploy explicitamente.
- A Vercel pode criar deploys de preview por branch; confirme qual branch alimenta a URL pública de produção e não confunda preview com produção.
- Migrations: aplique `npm run migration:run` somente contra o banco **correto**, antes de testar uma nova versão. O script `start:prod` da API já executa as migrations em nossa configuração.
- Para redefinir senhas e permissões, use o console do Keycloak; não edite diretamente as tabelas de autenticação do banco.
- Faça backup de dados relevantes antes de mudanças destrutivas ou migrations não triviais. **Nunca use comandos de limpeza de demonstração em um banco com chamados reais.**
- Para depuração, use **Logs** no Render, os logs de build na Vercel e os testes do README. Nunca publique logs contendo tokens ou credenciais.

## 12. O que o ZIP contém (e o que não contém)

| Inclui | Não inclui |
| --- | --- |
| Fonte React/Vite e NestJS/Prisma | Chamados e mensagens do Neon de produção |
| Migrations e schema PostgreSQL | Fotos anexadas aos chamados em produção |
| Dockerfiles, Docker Compose e realm de exemplo | Usuários/senhas reais criados no Keycloak online |
| Configuração de Vercel e variáveis de exemplo | Segredos dos painéis Render/Vercel/Neon |
| README e documentação de arquitetura/validação | Os serviços já implantados nas contas dos provedores |

O código permite instalar uma **nova instância**, desde que o avaliador tenha acesso a Node/Docker (localmente) ou configure contas próprias nos provedores (online). O projeto também pode ser mostrado pela URL pública existente, com credenciais de demonstração fornecidas separadamente de forma segura, se necessário.

### Checklist para entrega à professora

- [ ] Baixar o ZIP da branch `deploy/producao-2026`.
- [ ] Conferir `README.md` e este `gerinfra/DEPLOY.md`.
- [ ] Confirmar que a pasta `gerinfra` contém frontend, backend, Keycloak e Prisma.
- [ ] Não incluir arquivos `.env` com senhas, tokens, dumps de banco ou credenciais reais.
- [ ] Enviar a URL do sistema online como forma adicional de apresentação, se desejado.
- [ ] Esclarecer que a **execução local utiliza banco próprio** e que **hospedar outra cópia exige configurar Vercel/Render/Neon/Keycloak**.

## 13. Documentos complementares

- [README principal — instalação local e testes](../README.md)
- [Arquitetura — regras de acesso e fluxo de chamados](docs/ARQUITETURA.md)
- [Indicadores do gestor](docs/INDICADORES.md)
- [Validação e limites dos testes](docs/VALIDACAO.md)
- [Configuração local do Keycloak](gerinfra-back/setup/README.md)

---

**Resumo:** o que ficou versionado permite compreender, executar e reproduzir o projeto. O ambiente de demonstração online foi configurado em contas externas e **não é exportado automaticamente com o ZIP do GitHub**. Os passos e parâmetros acima documentam o que efetivamente fizemos na Sprint 4, sem expor dados de acesso.
