# Felinas Club · Controle de contatos

## Como funciona
- Na primeira vez que o cliente toca em **Agendar** ou em **Peça uma indicação**, o site pede o nome, o WhatsApp e a autorização da LGPD. Depois disso, o contato é registrado e o WhatsApp abre.
- Nas próximas vezes, no mesmo celular, ele vai direto. O contato continua sendo registrado com os mesmos dados.
- Também entram no registro o **cadastro de profissional** (ao enviar o formulário) e as **denúncias**, que são anônimas.
- Cada contato guarda a data, o cliente, o WhatsApp, a profissional, a técnica filtrada, a região e a **origem** (Instagram, Google, link direto). Use links com `?origem=instagram` na bio para saber de onde vem cada cliente.
- O **painel** fica em `seusite.netlify.app/admin.html`.

Sem o Supabase configurado, o site funciona em **modo demonstração**: os contatos ficam salvos só no navegador em que foram feitos.

---

## Ligar o banco (Supabase) — uns 10 minutos

### 1. Criar as tabelas
No Supabase, abra **SQL Editor → New query**, cole o código abaixo e clique em **Run**. Antes, troque `SEU-EMAIL@gmail.com` pelo e-mail que vai acessar o painel.

```sql
-- Contatos
create table public.leads (
  id            bigint generated always as identity primary key,
  created_at    timestamptz not null default now(),
  tipo          text not null check (tipo in ('agendamento','indicacao','cadastro','denuncia')),
  cliente_nome  text check (char_length(cliente_nome)  <= 60),
  cliente_whats text check (char_length(cliente_whats) <= 15),
  profissional  text check (char_length(profissional)  <= 60),
  tecnica       text check (char_length(tecnica)       <= 200),
  regiao        text check (char_length(regiao)        <= 60),
  origem        text check (char_length(origem)        <= 80),
  pagina        text check (char_length(pagina)        <= 80),
  mensagem      text check (char_length(mensagem)      <= 1500),
  status        text not null default 'novo'
                check (status in ('novo','contatado','agendado','atendido','perdido','resolvido')),
  obs           text check (char_length(obs) <= 500)
);
create index on public.leads (created_at desc);

-- Quem pode ver o painel
create table public.admins (email text primary key);
insert into public.admins (email) values ('SEU-EMAIL@gmail.com');

create or replace function public.is_admin() returns boolean
language sql stable security definer set search_path = public as $$
  select exists (select 1 from public.admins where email = auth.jwt() ->> 'email');
$$;

-- Segurança: visitante só INSERE (não lê nada); admin lê, edita e exclui
alter table public.leads  enable row level security;
alter table public.admins enable row level security;

create policy "site registra contato" on public.leads
  for insert to anon, authenticated
  with check (status = 'novo' and obs is null);

create policy "admin le"     on public.leads for select to authenticated using (public.is_admin());
create policy "admin edita"  on public.leads for update to authenticated using (public.is_admin()) with check (public.is_admin());
create policy "admin exclui" on public.leads for delete to authenticated using (public.is_admin());

-- Painel atualiza sozinho quando chega contato novo
alter publication supabase_realtime add table public.leads;
```

### 2. Criar o login do painel
1. Vá em **Authentication → Users → Add user → Create new user**.
2. Use o **mesmo e-mail** do passo 1 e crie uma senha. Marque **Auto Confirm User**.
3. Em **Authentication → Sign In / Providers**, desligue a opção **Allow new users to sign up**, para ninguém criar conta sozinho.

### 3. Colocar as chaves no site
Em **Project Settings → API** (ou **API Keys**), copie a **Project URL** e a chave **anon public** (também chamada de *publishable*).

Cole as duas em **dois arquivos**:
- `index.html`, no início do `<script>`: `SUPABASE_URL` e `SUPABASE_KEY` dentro do `CONFIG`
- `admin.html`, no início do `<script>`: `SUPABASE_URL` e `SUPABASE_KEY`

Nunca use a chave **service_role** no site.

### 4. Publicar de novo no Netlify
Arraste a pasta em app.netlify.com/drop, ou em **Deploys** do site que já existe.

---

## LGPD
- O cliente só segue depois de autorizar o registro.
- Se alguém pedir para apagar os dados, use **excluir contato** no painel.
- Use os dados só para acompanhar o atendimento. Não venda nem repasse.
