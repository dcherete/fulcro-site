# Site da Fulcro

Site estático da Fulcro, publicado no GitHub Pages em **https://fulcrogroup.com.br**.

## Estrutura

| Caminho | Página |
|---|---|
| `index.html` | Home |
| `corporate/index.html` | /corporate/ |
| `creator/index.html` | /creator/ |
| `raio-x/index.html` | /raio-x/ |
| `favicon.svg`, `robots.txt`, `sitemap.xml` | Arquivos de apoio |
| `CNAME` | Domínio do Pages (`fulcrogroup.com.br`). Não apagar |

## Como atualizar o site

Editar os arquivos e dar push na `main`. O Pages publica sozinho em 1 a 2 minutos.

```bash
git add -A
git commit -m "Descrição da mudança"
git push
```

Status do último build:

```bash
gh api repos/dcherete/fulcro-site/pages --jq '{status,cname,https_enforced}'
```

## Configuração do GitHub Pages

- Fonte: branch `main`, pasta raiz (`/`)
- Domínio personalizado: `fulcrogroup.com.br`
- Certificado HTTPS cobre `fulcrogroup.com.br` e `www.fulcrogroup.com.br` (renovação automática)

## DNS (Registro.br)

A zona usa os servidores DNS do Registro.br (`a.sec.dns.br`, `b.sec.dns.br`).

Registros do site:

| Tipo | Nome | Dados |
|---|---|---|
| A | (raiz) | 185.199.108.153 |
| A | (raiz) | 185.199.109.153 |
| A | (raiz) | 185.199.110.153 |
| A | (raiz) | 185.199.111.153 |
| AAAA | (raiz) | 2606:50c0:8000::153 |
| AAAA | (raiz) | 2606:50c0:8001::153 |
| AAAA | (raiz) | 2606:50c0:8002::153 |
| AAAA | (raiz) | 2606:50c0:8003::153 |
| CNAME | www | dcherete.github.io |

Registros de e-mail (Zoho), que não podem ser apagados: MX `mx.zoho.com` (10), `mx2.zoho.com` (20), `mx3.zoho.com` (50), TXT de SPF, TXT de verificação do Zoho e TXT DKIM em `zmail._domainkey`.

Para conferir o DNS direto no servidor do Registro.br, sem cache:

```bash
dig +short A fulcrogroup.com.br @a.sec.dns.br
```

## Migração do Netlify (30/nov/2026)

- `_redirects` e `_headers` foram removidos porque o GitHub Pages não os lê.
- Redirecionamentos: o Pages já faz `www` para o domínio raiz e `/creator` para `/creator/`.
- Cabeçalhos de segurança (`X-Content-Type-Options`, `Referrer-Policy`, `X-Frame-Options`) não são suportados pelo Pages. Para voltar a tê-los, seria preciso pôr a Cloudflare na frente.

## Problemas conhecidos

**"The certificate does not exist yet" ao ativar HTTPS.** O GitHub verificou o domínio antes de o DNS existir e não verificou de novo. Para resolver, remova e recoloque o domínio:

```bash
gh api -X PUT repos/dcherete/fulcro-site/pages -F cname=null
gh api -X PUT repos/dcherete/fulcro-site/pages -f cname=fulcrogroup.com.br
```

Depois, ative o HTTPS:

```bash
gh api -X PUT repos/dcherete/fulcro-site/pages -F https_enforced=true
```
