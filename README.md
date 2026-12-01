# Compras

Web app de listas de compras com orçamento, resumos e exportação, pensada para o iPhone (PWA).
Não precisa de servidor, base de dados nem conta: os dados ficam guardados no próprio aparelho.

## Funcionalidades

- Várias listas de compras, cada uma com nome, orçamento e supermercado.
- Cartão "Este mês" com orçamento, utilizado e disponível (passa a "Excedido" quando o orçamento é ultrapassado).
- Adicionar produtos com valor em formato contabilístico, marca, quantidade, categoria (25 categorias) e supermercado.
- Categorização automática e sugestões de produtos, configuráveis em cada lista.
- Gestos: deslizar para marcar como comprado ou eliminar produtos, e para apagar ou arquivar listas.
- Resumo anual: totais por mês, categorias e ranking.
- Exportação em PDF, Excel e HTML.
- Temas Claro, Escuro e Escuro puro, com controlo de transparência.

## Utilizar

Depois de publicado no GitHub Pages, a app fica em:

```
https://O-TEU-UTILIZADOR.github.io/NOME-DO-REPOSITORIO/
```

### Instalar no iPhone

1. Abre o endereço no **Safari**.
2. Toca em **Partilhar** e depois em **Adicionar ao Ecrã Principal**.
3. Confirma o nome e toca em **Adicionar**.
4. Abre a app uma vez com internet para ficar guardada em cache.

## Publicar no GitHub Pages

1. Cria um repositório novo no GitHub (por exemplo `compras`) e envia estes ficheiros para a raiz.
2. Vai a **Settings > Pages**.
3. Em *Build and deployment*, escolhe **Deploy from a branch**, a branch **main** e a pasta **/ (root)**, e grava.
4. Espera um ou dois minutos pelo endereço indicado acima.

## Executar localmente

```
python3 -m http.server 8000
```

Abre `http://localhost:8000`. O service worker só funciona em `localhost` ou em HTTPS.

## Estrutura

| Ficheiro | Função |
| --- | --- |
| `index.html` | A app completa (HTML, CSS e JavaScript num só ficheiro). |
| `manifest.webmanifest` | Nome, cores e ícones para instalar no ecrã principal. |
| `sw.js` | Cache para a app abrir sem ligação. |
| `icons/` | Ícones da app. |
| `.nojekyll` | Impede o GitHub Pages de processar os ficheiros com Jekyll. |

## Atualizar a app

Depois de alterares o `index.html`, muda o nome da cache em `sw.js` (`compras-v1` para `compras-v2`, e assim por diante) para os aparelhos receberem a versão nova. Abre a app duas vezes, com internet.

## Notas

- Os dados ficam no `localStorage` do navegador. Limpar os dados do Safari ou apagar a app apaga as listas.
- Exportar PDF e HTML funciona sem ligação. Exportar Excel carrega a biblioteca SheetJS da cdnjs na primeira vez.
- A moeda mostrada é o euro.

## Autor

Desenvolvedor: Le Mag · Versão 1.0
