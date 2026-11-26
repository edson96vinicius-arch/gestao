# Gestão de Vendas e Controle: como publicar no GitHub

Você vai usar dois arquivos: `index.html` (o site inteiro) e este guia.

## 1. Preparar o Supabase (uma vez)

No painel do Supabase, projeto **Inteligência Artificial**:

1. **Authentication → Providers → Email**: confirme que "Email" está ativado.
   - Para entrar logo após criar a conta, desligue **Confirm email**.
   - Se deixar ligado, você precisa clicar no link que chega no e-mail antes do primeiro acesso.
2. **Authentication → URL Configuration**:
   - Em **Site URL**, coloque o endereço do seu site, por exemplo `https://SEU-USUARIO.github.io/gestao/`.
   - Em **Redirect URLs**, coloque o mesmo endereço.
   - Isso é usado pelo "Esqueci a senha".
3. Se o projeto aparecer pausado, clique em **Restore project**. Projetos gratuitos pausam quando ficam muito tempo sem uso.

## 2. Publicar no GitHub Pages

1. Crie uma conta no GitHub (github.com), se ainda não tiver.
2. Clique em **New repository**.
   - Nome: `gestao`.
   - Deixe **Public**. O Pages gratuito exige repositório público.
3. Clique em **uploading an existing file** e envie o `index.html`. Depois clique em **Commit changes**.
4. Vá em **Settings → Pages**.
   - Em **Source**, escolha **Deploy from a branch**.
   - Em **Branch**, escolha `main` e a pasta `/ (root)`. Clique em **Save**.
5. Espere cerca de 1 minuto. O endereço aparece na mesma tela: `https://SEU-USUARIO.github.io/gestao/`.

## 3. Primeiro acesso

1. Abra o endereço, digite o e-mail e a senha, e toque em **Criar conta**.
2. **Depois de criar a sua conta, impeça novos cadastros.** No Supabase, vá em Authentication → Sign In / Providers e desligue **Allow new users to sign up**. Assim, só quem já tem conta entra, e como o site é público, ninguém mais consegue criar uma.
3. No celular, abra o endereço no navegador e use **Adicionar à tela inicial**. Vira um ícone, como um aplicativo.

## Segurança

- O código do site fica visível no GitHub, junto com a chave pública do Supabase. Essa chave foi feita para ficar visível e **não dá acesso aos dados**.
- Os dados ficam protegidos por regras no banco: cada conta só lê e altera o que é dela. Sem login, ninguém acessa nada.
- Nunca coloque no site a chave `service_role` ou a senha do banco.

## Onde ficam os dados

- O app salva o estado completo na tabela `app_estado` da sua conta.
- Um gatilho no banco copia esse estado para as tabelas `produtos`, `categorias_custo`, `categorias_gasto`, `vendas_diarias`, `custos_diarios`, `gastos_diarios`, `lancamentos_mensais` e `configuracoes`.
- A visão `resumo_mensal` mostra, mês a mês, faturamento, custos, gastos e lucro total.
- Os dados também ficam guardados no aparelho. Se faltar internet, o app continua abrindo e envia na próxima vez.
