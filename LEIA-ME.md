# Site — Luiza Contadora

Site estático de uma página (HTML + CSS, sem instalação nem build).
Cada alteração enviada ao GitHub (branch `main`) é publicada automaticamente pela Vercel.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | Todo o conteúdo do site (textos, links, WhatsApp, CRC) |
| `styles.css` | Visual: cores, fontes, espaçamentos |
| `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png` | Ícone "L" da aba do navegador e do celular |
| `foto-luiza-480.jpg`, `foto-luiza-800.jpg` | Sua foto no destaque (para trocar, substitua por fotos quadradas com o mesmo nome) |
| `og-image.png` | Imagem que aparece quando o link é compartilhado no WhatsApp/Instagram |
| `vercel.json` | Configuração da Vercel (não precisa mexer) |

## Como trocar textos simples

1. No GitHub, abra o arquivo `index.html` e clique no lápis (**Edit this file**).
   (Ou edite no VS Code e envie pelo GitHub Desktop.)
2. Procure (Ctrl+F) por **`EDITE AQUI`**. Cada comentário indica o texto logo abaixo dele.
3. Altere **só o texto entre as tags**, por exemplo:
   `<h3>MEI</h3>` → `<h3>Microempreendedor Individual</h3>`
4. Clique em **Commit changes**. Em cerca de 1 minuto o site está atualizado.

## Primeira configuração (trocar os dados provisórios)

Use **Localizar e substituir** (Ctrl+H no VS Code) em `index.html`:

| Procure | Troque por | Onde aparece |
|---|---|---|
| `CRC-UF 000000/O` | seu registro (ex.: `CRC-PA 012345/O`) | rodapé |
| `seudominio.com.br` | seu domínio | 3 tags no topo do arquivo |
| `Luiza Favacho` | nome completo como deve aparecer | rodapé |

### WhatsApp

O número aparece em 2 links no `index.html` (botão principal e botão flutuante), no formato
`5521997950711` (55 + DDD + número, só dígitos). Para trocar, substitua nos dois lugares.

A mensagem pronta do WhatsApp está codificada no link (`?text=Ol%C3%A1...`). Para mudá-la,
escreva a nova frase em <https://www.urlencoder.org> e cole o resultado depois de `?text=`.

## Como mudar cores

No início de `styles.css`, bloco `:root`. Ex.: `--verde-escuro: #1F3D36;`.

## Adicionar um serviço

Em `index.html`, copie um bloco `<li class="cartao"> ... </li>` inteiro e cole logo abaixo.
O layout se ajusta sozinho.

## Antes de publicar uma mudança (cuidados do CFC)

- Nada de promessas de resultado ("pague menos imposto", "zero malha fina").
- Sem comparação com colegas e sem tabela de preços.
- O número do CRC deve continuar visível no rodapé.

## Fase 2

Há um comentário `PRÓXIMAS SEÇÕES` no `index.html` mostrando onde entram Sobre mim, Depoimentos,
Perguntas frequentes e Formulário. Se entrar um formulário, atualize o aviso de privacidade
do rodapé dizendo quais dados são coletados e para quê.
