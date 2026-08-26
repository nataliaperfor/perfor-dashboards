# Perfor - Dashboards

Central de painéis dos clientes da Perfor. Cada cliente tem sua pasta em `clientes/`.

## Estrutura
- `index.html` - página inicial que lista os clientes
- `clientes/zalmy/index.html` - painel de estoque da Zalmy
- `clientes/_modelo-novo-cliente/` - modelo para adicionar um cliente novo

## Como publicar no GitHub Pages (sem código)
1. Crie uma conta em github.com (se ainda não tiver).
2. Clique em **New repository**, nome sugerido: `perfor-dashboards`, deixe **Public**, e crie.
3. Na página do repositório, clique em **Add file > Upload files** e arraste tudo que está DENTRO desta pasta (o index.html, a pasta clientes, este README). Confirme com **Commit changes**.
4. Vá em **Settings > Pages**. Em "Build and deployment", Source = **Deploy from a branch**, Branch = **main**, pasta **/ (root)**. Salve.
5. Aguarde 1-2 minutos. O link aparece no topo da página Pages, algo como:
   `https://SEU-USUARIO.github.io/perfor-dashboards/`
   - Zalmy: `https://SEU-USUARIO.github.io/perfor-dashboards/clientes/zalmy/`

## Como adicionar um cliente novo
1. Duplique a pasta `clientes/_modelo-novo-cliente` e renomeie (ex: `clientes/magu`).
2. Coloque o `index.html` do painel dele dentro.
3. Adicione um cartão no `index.html` da raiz apontando pra pasta nova.

## Atualização semanal dos dados
Os painéis leem de uma planilha Google publicada como CSV. Para atualizar, basta colar os dados novos na planilha; o painel reflete sozinho. Passo a passo completo dentro do próprio painel, aba "Como usar".
