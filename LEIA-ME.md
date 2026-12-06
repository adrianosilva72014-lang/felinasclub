# Felinas Club · Controle de contatos

## Como funciona
- Na primeira vez que o cliente toca em **Agendar** ou em **Peça uma indicação**, o site pede o nome, o WhatsApp e a autorização da LGPD. Depois disso, o contato é registrado e o WhatsApp abre.
- Nas próximas vezes, no mesmo celular, ele vai direto. O contato continua sendo registrado com os mesmos dados.
- Também entram no registro o **cadastro de profissional** (ao enviar o formulário) e as **denúncias**, que são anônimas.
- Cada contato guarda a data, o cliente, o WhatsApp, a profissional, a técnica filtrada, a região e a **origem** (Instagram, Google, link direto). Use links com `?origem=instagram` na bio para saber de onde vem cada cliente.
- O **painel** fica em `seusite.netlify.app/admin.html`.

## Já está configurado
- **Banco:** projeto Supabase **rifa-premium**, nas tabelas `felinas_leads` (contatos) e `felinas_admins` (quem acessa o painel). Elas não mexem em nada da rifa nem da JF.
- **Painel:** https://felinasclub.onrender.com/admin.html. Entre com **adrianosilva72014@gmail.com** e a mesma senha que você já usa nesse Supabase.
- **Segurança:** o site só consegue **gravar** contatos. Só quem está na tabela `felinas_admins` lê, edita e exclui.

### Dar acesso ao painel para outra pessoa
1. Crie o usuário em Supabase → **Authentication → Users → Add user**.
2. No **SQL Editor**, rode: `insert into public.felinas_admins (email) values ('email@dapessoa.com');`

### Esqueceu a senha
Em Supabase → **Authentication → Users**, clique no seu e-mail e escolha **Send password recovery**, ou defina uma senha nova.


## Perfis com fotos
- A profissional se cadastra pelo site com **1 a 4 fotos**, WhatsApp, técnicas, região e preços. O perfil entra como **Pendente** e as fotos ficam privadas.
- No painel, na aba **Perfis**, confira as fotos e o documento que ela mandar pelo WhatsApp e toque em **Aprovar e publicar**. O perfil aparece no site na hora.
- Marque **Certificado verificado** quando ela enviar o certificado, e **Destaque** quando pagar o plano.
- Use **Pausar** para tirar do ar sem apagar, ou **excluir perfil e fotos** para apagar de vez.
- Enquanto não houver nenhum perfil aprovado, o site mostra os 5 perfis de **exemplo**. Eles somem sozinhos quando o primeiro perfil real for aprovado.
- As fotos ficam no bucket `felinas-fotos` (privado, até 2 MB cada) e o site reduz cada uma antes de enviar.

## LGPD
- O cliente só segue depois de autorizar o registro.
- Se alguém pedir para apagar os dados, use **excluir contato** no painel.
- Use os dados só para acompanhar o atendimento. Não venda nem repasse.
