# SI-EnerGy - site institucional

Site estático da SI-EnerGy (engenharia elétrica de baixa e média tensão), hospedado na KingHost.
A publicação é feita pela ferramenta Git Webhook do painel da KingHost: cada push na branch `main` atualiza a pasta `www`.

Não tem build nem dependências: o que está na branch `main` é o que vai ao ar.

## Estrutura

- `index.html`: a página inteira (CSS, script e fontes já embutidos)
- `assets/img`, `assets/logos`: imagens e logos de clientes
- `brand/`: logo da SI-EnerGy em SVG e PNG (claro, negativo e ícone)
- `.htaccess`: compressão, cache e redirecionamento para HTTPS (Apache)
- `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`, `og-image.jpg`: ícones e imagem de compartilhamento

## Como atualizar

Edite os arquivos e faça commit na `main`. A KingHost sincroniza a pasta `www` automaticamente.

## HTTPS

Depois de emitir o certificado Let's Encrypt no painel da KingHost, descomente as 4 linhas indicadas no `.htaccess` para forçar HTTPS.

## Contato do formulário

O formulário não depende de servidor: monta a mensagem e abre o WhatsApp ou o e-mail.
Os destinos ficam nas constantes `WHATS` e `MAIL`, no fim do `index.html`.

Última publicação: dezembro de 2026.
