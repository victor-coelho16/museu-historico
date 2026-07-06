# Museu Digital | Revolta dos Malês

Site estático em HTML, CSS e JavaScript puro, pronto para publicar no GitHub Pages.

## Estrutura

```txt
index.html
style.css
script.js
config.js
assets/
pages/
.nojekyll
```

## Como subir no GitHub

1. Crie um repositório no GitHub.
2. Extraia este ZIP no seu computador.
3. Suba todos os arquivos e pastas para a raiz do repositório.
4. O arquivo `index.html` precisa ficar na raiz, junto com `style.css`, `script.js` e `config.js`.

## Como publicar pelo GitHub Pages

1. Entre no repositório.
2. Vá em **Settings**.
3. Clique em **Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Escolha a branch principal, normalmente `main`.
6. Em folder, escolha `/root`.
7. Salve e aguarde o GitHub gerar o link do site.

## Como colocar o Kahoot

Depois que criar o Kahoot, abra o arquivo `config.js` e troque:

```js
window.KAHOOT_URL = "";
```

por:

```js
window.KAHOOT_URL = "cole-o-link-do-kahoot-aqui";
```

Depois, faça o upload do arquivo atualizado no GitHub.

## Observação

Não suba o arquivo ZIP diretamente no GitHub Pages. Primeiro extraia o ZIP e envie os arquivos de dentro da pasta.
