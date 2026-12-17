# Site demonstrativo para atividade de Google Tag Manager

Este projeto contém duas páginas:
- `index.html` — página inicial
- `promocao.html` — página específica para o desafio da atividade
- `style.css` — estilos do site

## 1. Publicar no GitHub Pages
1. Crie um repositório no GitHub.
2. Envie os três arquivos para a raiz do repositório.
3. Abra **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**.
5. Selecione a branch `main` e a pasta `/ (root)`, depois salve.
6. Aguarde o GitHub gerar o endereço do site.

## 2. Instalar o Google Tag Manager no site
1. Crie/abra seu contêiner no Google Tag Manager.
2. Copie os dois trechos de instalação fornecidos pelo GTM.
3. Em **ambos** os arquivos HTML:
   - Cole o trecho `<script>` dentro de `<head>`, no local indicado pelo comentário `GTM`.
   - Cole o trecho `<noscript>` logo depois da abertura de `<body>`, no local indicado.
4. Troque `GTM-XXXXXXX` pelo ID real do seu contêiner (o código oficial copiado do GTM já terá o ID correto).
5. Faça commit/push das alterações no GitHub.

## 3. Criar a primeira tag (atividade)
1. No GTM, vá em **Tags → Nova**.
2. Nome sugerido: `HTML Personalizado - Mensagem no console`.
3. Escolha **HTML personalizado**.
4. Use este código:

```html
<script>
  console.log('Minha primeira tag do Google Tag Manager disparou!');
</script>
```

5. Em **Acionamento**, selecione **All Pages / Todas as páginas**.
6. Salve.

## 4. Testar no Preview
1. Clique em **Visualizar** no GTM.
2. Informe a URL publicada pelo GitHub Pages.
3. Conecte o Tag Assistant e navegue pelo site.
4. No navegador, abra as ferramentas de desenvolvedor (F12) e selecione **Console**.
5. Confirme a mensagem da tag. Com o acionador All Pages, ela deve disparar ao carregar as duas páginas.

## 5. Desafio: disparar somente em uma página específica
1. Duplique a tag ou edite o acionador da tag.
2. Em vez de **All Pages**, crie um acionador do tipo **Exibição de página / Page View**.
3. Selecione **Algumas exibições de página / Some Page Views**.
4. Configure a condição:
   - Variável: `Page Path`
   - Condição: `contém`
   - Valor: `/promocao.html`
5. Salve e teste novamente no Preview:
   - Em `index.html`, a tag não deve disparar.
   - Em `promocao.html`, a tag deve disparar.

**Atenção:** se o site estiver em um repositório comum do GitHub Pages, o caminho pode incluir o nome do repositório, por exemplo `/meu-site/promocao.html`. Por isso, usar `contém` com `/promocao.html` costuma ser mais prático do que `igual a`.

## 6. Publicar a versão solicitada
Depois de validar:
1. Clique em **Enviar** no GTM.
2. Escolha **Publicar e criar versão**.
3. Nome da versão: `Aula 1 - primeira tag`.
4. Publique.

> Dica: para demonstrar os dois cenários da atividade, mantenha primeiro a tag com All Pages para validar a primeira parte. Depois altere o acionador para a condição específica e valide o desafio.


## Parte 2 — Rastrear clique no botão WhatsApp

Esta versão adiciona um botão visível chamado **WhatsApp** nas duas páginas. Ele aponta para `#contato` para permitir o teste sem depender de um número real.

### Acionador no GTM
1. Em **Variáveis → Configurar**, habilite a variável integrada **Click Text**.
2. Vá em **Acionadores → Novo**.
3. Tipo: **Clique — Todos os elementos**.
4. Escolha **Alguns cliques**.
5. Condição: `Click Text` → `contém` → `WhatsApp`.
6. Salve como `Clique - WhatsApp`.

### Tag de evento GA4
1. Em **Tags → Nova**, escolha **Google Analytics: evento do GA4**.
2. Selecione a Google tag/ID de medição da sua propriedade GA4.
3. Nome do evento: `clique_whatsapp`.
4. Parâmetro do evento: nome `pagina`, valor `{{Page Path}}`.
5. Acionamento: `Clique - WhatsApp`.
6. Salve.

### Teste e publicação
1. Abra **Visualizar** no GTM e conecte ao site.
2. Clique no botão WhatsApp.
3. Confirme que o acionador e a tag `clique_whatsapp` dispararam no Tag Assistant.
4. No GA4, abra **Administrador → DebugView** e confira o evento.
5. Publique com a descrição `Aula 2 - rastreamento de clique no WhatsApp`.

**Importante:** o ID de medição do GA4 tem formato `G-XXXXXXXXXX` e é diferente do ID do contêiner GTM (`GTM-...`).
