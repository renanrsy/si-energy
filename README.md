# SI-EnerGy - site institucional

Site estático da SI-EnerGy (engenharia elétrica de baixa e média tensão), publicado pelo GitHub Pages.

Não tem build nem dependências: o que está na branch `main` é o que vai ao ar.

## Estrutura

- `index.html`: a página inteira (CSS, script e fontes já embutidos)
- `assets/img`, `assets/logos`: imagens e logos de clientes
- `brand/`: logo da SI-EnerGy em SVG e PNG (claro, negativo e ícone)
- `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`, `og-image.jpg`: ícones e imagem de compartilhamento

## Como atualizar

Edite os arquivos e faça commit na `main`. O GitHub Pages publica sozinho em um ou dois minutos.

## Domínio próprio (si-energy.com.br)

1. No DNS do domínio, crie (ou altere) os registros:
   - `A` para `si-energy.com.br` apontando para `185.199.108.153`, `185.199.109.153`, `185.199.110.153` e `185.199.111.153`
   - `CNAME` para `www` apontando para `renanrsy.github.io`
   - Não mexa nos registros `MX`, para o e-mail continuar funcionando.
2. Em Settings > Pages, preencha Custom domain com `si-energy.com.br` e, depois que o certificado sair, marque Enforce HTTPS.

## Contato do formulário

O formulário não depende de servidor: monta a mensagem e abre o WhatsApp ou o e-mail.
Os destinos ficam nas constantes `WHATS` e `MAIL`, no fim do `index.html`.
