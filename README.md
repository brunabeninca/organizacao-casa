# Depois da organização

Kanban para anotar o que fazer depois de organizar a casa, o que comprar e o que descartar.

Uma página (`index.html`) que lê o conteúdo de `data.json`. Sem instalação e sem dependências.

## Como funciona

- **`data.json`** guarda os itens. É o arquivo que o agente edita quando você pede para adicionar algo.
- **Seus checks** (marcar como feito, mover de coluna, colar um link, itens criados na própria página) ficam salvos só no navegador, por cima do `data.json`. Quando o `data.json` ganha itens novos, eles aparecem sem apagar o que você marcou.
- **Voltar ao conteúdo do arquivo** (rodapé) apaga as alterações do navegador e mostra só o que está no `data.json`.
- Se você limpar os dados do navegador, os itens continuam (vêm do `data.json`), mas os checks voltam a ficar em branco.

O repositório é público, então tudo o que está no `data.json` fica visível para quem abrir o repositório.

## Abas

- **Tarefas**: colunas Anotado, Depois de organizar, Deixar pra depois e Feito.
- **Compras**: duas sub-abas, **Para comprar** e **Esperando chegar**. O botão "Já pedi" move um item para a segunda, e marcar a caixinha lá (chegou) o dá como comprado. Cada item tem o link, que só vira caixa de texto quando você clica em Editar.
- **Descarte**: itens com local (onde está guardado), tipo de descarte e tarefas associadas.

## Etapas e checks automáticos

Uma tarefa pode ter **etapas**. Elas aparecem dentro do cartão, e a próxima etapa pendente fica em destaque.

- Marcar a última etapa marca a tarefa sozinha, e ela vai para Feito.
- Marcar a tarefa marca todas as etapas. Desmarcar faz o contrário.
- Uma etapa do tipo **compra** aparece também na aba Compras (com "Etapa de: ..."). É o mesmo item nos dois lugares: comprar lá marca a etapa aqui.

## Formato do data.json

Lista plana de itens. Campos de cada item:

| Campo | Para quê |
|---|---|
| `id` | Único e estável (ex.: `mesa-tinta`). É por ele que as alterações do navegador se encaixam |
| `kind` | `tarefa`, `compra` ou `descarte` |
| `title` | Texto do item |
| `parent` | `id` da tarefa ou item de descarte de que este item é etapa (opcional) |
| `done` | `true` se já está feito (opcional) |
| `col` | Só para tarefas de cima: `anotado`, `depois-organizar` ou `depois` |
| `room`, `notes` | Cômodo e observações. Valem para tarefas, compras (a observação aparece sob o nome) e, no caso do cômodo, também para descarte. Uma etapa sem cômodo herda o da tarefa de que faz parte |
| `link` | Só para compras |
| `wait` | `true` numa compra que já foi pedida e está esperando chegar |
| `place`, `type` | Só para descarte: local onde está guardado e tipo (Eletrônico, Volumoso, Reciclável, Doação, Outro) |

A ordem das etapas dentro de uma tarefa é a ordem em que aparecem no arquivo.

## Ver no computador antes de publicar

A página lê o `data.json` por `fetch`, então não funciona abrindo o arquivo direto do disco. Use um servidor local, por exemplo, dentro da pasta do projeto:

```bash
python3 -m http.server 8123
```

e abra `http://localhost:8123`.

## Publicar no GitHub Pages

1. Envie `index.html`, `data.json` e `README.md` para a raiz do repositório.
2. **Settings → Pages**, branch `main`, pasta `/ (root)`.
3. O site fica em `https://SEU-USUARIO.github.io/organizacao-casa/`.

Depois de cada mudança no `data.json`, o site leva cerca de um minuto para atualizar.

## Personalizar

No começo do `<script>` do `index.html`: `COLS` (nome e ordem das colunas), `DISCARD_TYPES` (tipos de descarte) e `DEFAULT_ROOMS` (os cômodos da casa, na ordem em que aparecem no formulário e nos filtros).
