# Site do projeto Credit-as-Event

Página estática (um `index.html` + PDFs em `docs/`), pronta para o GitHub Pages.

## Publicar (≈5 min)

Use um repositório **público e separado** só para o site. O repositório do protótipo contém
materiais confidenciais de crédito (`docs/real-credit-sheets/`) e não deve ficar público.

1. No GitHub, crie o repositório público `credit-as-event_site` (sem README).
2. Envie o conteúdo desta pasta (incluindo `.nojekyll`):
   ```bash
   cd site
   git init -b main
   git add .
   git commit -m "Site do projeto Credit-as-Event"
   git remote add origin https://github.com/SEU_USUARIO/credit-as-event_site.git
   git push -u origin main
   ```
3. Em **Settings → Pages**, escolha *Deploy from a branch*, branch `main`, pasta `/ (root)`.
4. Em 1–2 minutos o site fica em `https://SEU_USUARIO.github.io/credit-as-event_site/`.
   Esse é o link a entregar no e-Disciplinas até 01/12.

## Atualizar depois

- **Monografia (08/12):** salve o PDF como `docs/monografia.pdf` e troque, no `index.html`,
  o cartão "Monografia" (o `<span class="doc">…</span>`) por:
  `<a href="docs/monografia.pdf"><h3>Monografia</h3><p>Texto completo do trabalho (PDF).</p></a>`
- **Vídeo (09/12):** faça o mesmo no cartão "Vídeo de demonstração", apontando para o link do vídeo.
- Depois, `git add . && git commit -m "Atualiza documentos" && git push`.
