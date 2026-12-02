# Depois da organização

Kanban simples para anotar o que fazer depois de organizar a casa, e o que pode esperar sem ser esquecido.

Um único arquivo (`index.html`), sem instalação e sem dependências.

## Colunas

- **Anotado**: ideias soltas, ainda sem destino
- **Depois de organizar**: só faz sentido quando a bagunça acabar
- **Deixar pra depois**: sem pressa, mas não pode esquecer
- **Feito**

Cada tarefa tem título, cômodo, "só depois de..." (o que precisa acontecer antes) e observações.

## Como usar

- **Nova tarefa**: botão no topo, botão "+ Adicionar" em cada coluna, ou a tecla `n`.
- **Mover**: arraste o cartão, ou use os botões ‹ e › (funciona no celular).
- **Marcar como feito**: a caixinha do cartão.
- **Editar**: botão "Editar" ou duplo clique no cartão.
- **Filtrar**: por cômodo (chips no topo) ou pela busca.

## Onde ficam os dados

No `localStorage` do navegador, ou seja, ficam neste navegador e neste aparelho. O site publicado no GitHub não guarda nada seu: quem abre o link vê um quadro vazio e só enxerga as próprias tarefas.

Use **Exportar** para baixar uma cópia (`.json`) e **Importar** para levar o quadro para outro aparelho.

## Publicar no GitHub Pages

1. Crie um repositório novo no GitHub (por exemplo `organizacao-casa`).
2. Envie o `index.html` e este `README.md` para a raiz do repositório.
3. No repositório: **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
5. Em um minuto ou dois o site fica em `https://SEU-USUARIO.github.io/organizacao-casa/`.

## Personalizar

No começo do `<script>` do `index.html`:

- `COLS`: nome, descrição e ordem das colunas (mantenha o `id` da coluna `feito` se quiser que a caixinha continue funcionando).
- `DEFAULT_ROOMS`: sugestões de cômodos no formulário.
