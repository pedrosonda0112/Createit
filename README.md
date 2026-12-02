# Create It (EcoTrilha)

Rede social sustentável gamificada: cada ação sustentável registrada vira ponto, e os pontos são trocados por recompensas de patrocinadores locais.

Projeto da A3 de Banco de Dados – Universidade Anhembi Morumbi.

**Acesse:** https://<seu-projeto>.vercel.app  ·  login de teste: **demo@createit.com** / **create123**

## Stack

| Camada | Tecnologia |
|---|---|
| Front-end | React 18 + Vite, React Router (layout responsivo, pensado para celular) |
| Back-end | Node.js + Express 5, autenticação JWT, senhas com bcrypt, upload com Multer |
| Banco de dados | **MySQL 8** hospedado no **Aiven** (nuvem, conexão com SSL), acessado pelo driver `mysql2` |
| Armazenamento de fotos | Supabase Storage |
| Hospedagem | Vercel (front-end e API no mesmo domínio) |
| App mobile (extra) | React Native + Expo, consumindo a mesma API |

```
Celular / navegador ──► Vercel ──► React (front-end)
                              └──► /api  Node.js + Express ──► MySQL 8 (Aiven)
                                                         └──► Supabase Storage (fotos)
```

## Estrutura

```
create-it/
├── database-mysql/   scripts SQL do banco usado em produção (MySQL 8)
│   ├── 01_schema.sql      tabelas, constraints, índices, triggers, procedure e views
│   ├── 02_seed.sql        carga de dados de teste
│   ├── 03_seguranca.sql   papéis e usuários de acesso (GRANT)
│   ├── 04_patrocinador.sql  migração do acesso de patrocinadores (só para bancos antigos)
│   ├── 05_dados_demo.sql    carga de dados para demonstração
│   └── 06_resgates_demo.sql vouchers de demonstração
├── backend/          API em Node.js + Express
├── frontend/         app web em React + Vite
├── mobile/           app Android/iOS em React Native + Expo
└── database/         versão antiga em PostgreSQL/Supabase (só referência)
```

O projeto começou em PostgreSQL (Supabase) e foi migrado para MySQL, que é o SGBD exigido na disciplina. As diferenças da conversão estão em [`database-mysql/README.md`](database-mysql/README.md).

## Como rodar

Precisa de **Node.js 20+** e de um **MySQL 8**: local ou na nuvem. O plano gratuito do Aiven serve.

### 1. Banco de dados

```bash
cd database-mysql
mysql -u root -p < 01_schema.sql      # cria o banco createit, tabelas, triggers, procedure e views
mysql -u root -p < 02_seed.sql        # dados de teste (senha de todos: create123)
mysql -u root -p < 03_seguranca.sql   # papéis e usuários (troque as senhas antes!)
```

Para deixar o app cheio de dados para uma apresentação (opcional, pode rodar mais de uma vez):

```bash
mysql -u root -p < 05_dados_demo.sql    # 13 contas, 13 desafios, 12 recompensas, 49 postagens, curtidas, comentários e vouchers
mysql -u root -p < 06_resgates_demo.sql # mais 14 vouchers
```

Se o banco foi criado antes do acesso de patrocinadores (ex.: o do Aiven), rode também, uma vez só, o `04_patrocinador.sql`.

No Aiven, use o host, a porta e o usuário `avnadmin` do **Service URI** (a porta não é a 3306) e acrescente `--ssl-mode=REQUIRED`. No MySQL Workbench, basta abrir cada arquivo e executar tudo, porque ele entende o `DELIMITER`.

### 2. Back-end

```bash
cd backend
cp .env.example .env     # preencha DATABASE_URL e JWT_SECRET
npm install
npm run dev              # API em http://localhost:3333
```

`DATABASE_URL` no formato `mysql://usuario:senha@host:porta/createit`. Com o Aiven, copie o Service URI e troque o `/defaultdb` do final por `/createit`. O SSL liga sozinho para qualquer host que não seja `localhost`. As variáveis `SUPABASE_*` são opcionais: sem elas tudo funciona, só não dá para enviar foto.

### 3. Front-end

```bash
cd frontend
npm install
npm run dev              # app em http://localhost:5173
```

Entre com **demo@createit.com** e a senha **create123** (todos os usuários de teste usam essa senha). Para ver o painel de empresa, entre com **patrocinador@createit.com**.

### 4. Publicar na Vercel

O `vercel.json` publica o front-end e a API juntos: tudo que começa com `/api` vai para o Express, o resto vai para o React.

1. Importe o repositório na Vercel.
2. Em **Settings > Environment Variables**, cadastre `DATABASE_URL`, `JWT_SECRET` e, se quiser fotos, `SUPABASE_URL` e `SUPABASE_SECRET_KEY`.
3. Faça o deploy e teste o login pelo celular, usando o 4G.

### 5. App mobile (opcional)

O app usa a mesma API do site, então o login, os pontos, as postagens e os resgates são os mesmos nas duas versões.

```bash
cd mobile
npm install
npx expo start           # abre o QR code para o Expo Go
```

Para usar a API publicada, crie `mobile/.env` com `EXPO_PUBLIC_API_URL=https://<seu-projeto>.vercel.app/api`. Sem essa variável, o app procura o back-end no IP do computador, na porta 3333.

### Administradores

Quem tem `admin = 1` modera pelo próprio site e app: apaga postagens e comentários de qualquer pessoa, tira curtidas e, no menu **Admin**, edita ou apaga contas. Os pontos de uma postagem apagada saem do saldo do autor. O primeiro admin é criado direto no banco:

```sql
UPDATE createit.usuario SET admin = 1 WHERE email = 'voce@email.com';
```

Os outros podem ser promovidos pelo painel.

### Patrocinadores

Uma conta ligada a uma empresa parceira (`usuario.id_patrocinador`) ganha o menu **Patrocinador** no site (no celular, o atalho fica na Início). Lá a empresa:

- **cria, edita e encerra desafios**: título, descrição, categoria das ações, meta, bônus e período;
- **cria, edita e encerra recompensas**: custo em pontos, estoque e validade;
- acompanha participantes, ações validadas, quem concluiu, resgates e pontos trocados (views `vw_desafio_painel` e `vw_recompensa_painel`);
- **dá baixa nos vouchers** que o cliente apresenta no balcão (o resgate passa de `ativo` para `usado`).

*Encerrar* tira do ar na hora e mantém o histórico. *Apagar* só é permitido enquanto ninguém participou do desafio ou resgatou a recompensa. A API confere o vínculo no banco a cada pedido e só deixa a empresa mexer nos itens dela.

O vínculo é feito pelo admin: no painel **Admin**, cadastre a empresa em **Empresas parceiras > Nova** e, depois, edite a conta da pessoa e escolha a empresa em **Conta de patrocinador**. Conta de teste: `patrocinador@createit.com` (Empório Granel Vivo). Depois do `05_dados_demo.sql` também existem `cafe@`, `pedal@` e `viveiro@createit.com`.

No banco que já existia antes dessa função (ex.: o do Aiven), rode uma vez o `database-mysql/04_patrocinador.sql`.

## Onde os conceitos de banco aparecem

| Conceito | Onde |
|---|---|
| Modelagem | 14 tabelas, com tabelas associativas para os N:N (`seguidor`, `curtida`, `compartilhamento`, `filiacao`, `usuario_conquista`) |
| Integridade referencial | FKs com `ON DELETE CASCADE / SET NULL` |
| Constraints | `CHECK` de saldo nunca negativo, status válidos, datas do desafio, porte do patrocinador, ninguém segue a si mesmo |
| Triggers | `trg_creditar_pontos`: ao validar uma postagem, credita os pontos, sobe o nível e libera conquistas. `trg_estornar_pontos`: ao apagar, tira os pontos e as conquistas que ela deu |
| Procedure com transação | `sp_resgatar`: trava saldo e estoque (`FOR UPDATE`), debita os pontos, baixa o estoque e gera o voucher de uma vez, ou desfaz tudo |
| Views | `vw_feed`, `vw_ranking`, `vw_impacto_categoria`, `vw_desafio_painel`, `vw_recompensa_painel` |
| Índices | feed por usuário/data, postagens por data, ranking por pontos |
| Segurança | papéis `papel_app`, `papel_relatorio` e `papel_admin` com GRANT tabela por tabela; a API conecta com um usuário restrito; senhas com bcrypt |
| Hospedagem | MySQL 8 gerenciado no Aiven, com SSL |

## Rotas da API

| Método | Rota | O que faz |
|---|---|---|
| POST | `/api/auth/cadastro` | cria conta |
| POST | `/api/auth/login` | entra e devolve o token |
| GET | `/api/auth/eu` | dados do usuário logado |
| PUT | `/api/auth/eu` | edita nome, @usuário, bio e cidade |
| GET | `/api/postagens/feed?filtro=seguindo\|alta` | feed |
| POST | `/api/postagens` | registra uma ação (ganha pontos); multipart, com campo `foto` opcional |
| GET | `/api/postagens/:id` | uma postagem |
| DELETE | `/api/postagens/:id` | apaga a própria postagem (estorna os pontos, apaga a foto) |
| POST | `/api/postagens/:id/curtir` | curte ou descurte |
| GET | `/api/postagens/:id/comentarios` | comentários com o autor, mais recentes primeiro |
| POST | `/api/postagens/:id/comentarios` | comenta |
| GET | `/api/categorias` | categorias de ação |
| GET | `/api/desafios` | desafios ativos com o progresso do usuário |
| GET | `/api/recompensas` | recompensas disponíveis |
| POST | `/api/recompensas/:id/resgatar` | troca pontos por recompensa |
| GET | `/api/resgates` | vouchers do usuário |
| GET | `/api/ranking` | top 10 |
| GET | `/api/busca?q=` | busca pessoas, ações e recompensas |
| GET | `/api/usuarios/:id` | perfil completo |
| POST | `/api/usuarios/:id/seguir` | segue ou deixa de seguir |

## O que ainda falta

- Validação das ações por moderador (hoje é automática)
- Foto de perfil (o upload para o Storage já existe, falta a coluna e a tela)
- Atualização em tempo real do feed (funcionava com o Supabase Realtime, que não existe no MySQL; hoje o feed atualiza ao recarregar)
