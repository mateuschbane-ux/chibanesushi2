# Chibane Sushi - Site Premium

Site em React/TanStack Start com visual premium para as unidades Araçatuba e Rinópolis.

## O que foi ajustado

- Página inicial com escolha clara entre Araçatuba e Rinópolis.
- Logo original extraído do PDF e aplicado no topo, favicon, rodapé e chamadas.
- Fotos reais adicionadas:
  - Fachada Araçatuba.
  - Salão Rinópolis com sofá amarelo.
  - Mosaico de pratos dividido em 6 fotos individuais para galeria.
- Mantidas também as fotos que já estavam no projeto original.
- Informações por unidade separadas em `src/config/units.ts`.
- Links corrigidos de Instagram, MenuDino, WhatsApp, Google Maps e horários.

## Arquivo principal de edição

Para alterar telefone, horário, endereço, WhatsApp, cardápio ou Instagram, edite:

```txt
src/config/units.ts
```

## Publicar na Cloudflare Pages

1. Suba este projeto para o GitHub.
2. Entre no Cloudflare Pages.
3. Clique em **Create a project**.
4. Conecte o repositório do GitHub.
5. Use as configurações:

```txt
Framework preset: Vite ou None
Build command: npm run build
Build output directory: .output/public
Node version: 22
```

Se a Cloudflare mostrar erro de saída, tente trocar o diretório de saída para:

```txt
dist
```

## Rodar localmente

```bash
npm install
npm run dev
```

## Build local

```bash
npm run build
```
