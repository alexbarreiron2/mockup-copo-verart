
# Mockup Copo 100ml – Pacote pronto para Vercel (Demo)

Conteúdo deste pacote:
- `public/index.html` — aplicação front-end (Visualizador 3D — Copo 100 ml) em português.
- `public/assets/` — pasta para colocar arquivos estáticos (opcional).

Funcionalidades incluídas:
- Visualização 3D procedural de um copo (cilindro) com faixa de rótulo separada.
- Upload de arte (PNG/JPG) e aplicação automática no rótulo (posicionamento, rotação, escala).
- Baixar preview em PNG.
- Botão "Ver em AR (demo)" que tenta abrir `public/assets/cup.usdz` (se existir) em dispositivos iOS via Quick Look.

Como publicar no Vercel (passo a passo rápido):
1. Crie uma conta em https://vercel.com (gratuito).  
2. Faça login e clique em "New Project" → "Import" → "Deploy your code".  
3. Faça upload do arquivo ZIP deste pacote ou arraste a pasta inteira para o painel de import.  
4. O Vercel detectará um projeto estático e fará o deploy automaticamente. Após alguns segundos, você terá um URL público.

Testando AR (iOS Quick Look):
- Para ativar o botão "Ver em AR", gere um arquivo `.usdz` do seu modelo 3D com a arte aplicada.
- Coloque esse arquivo em `public/assets/cup.usdz` no pacote antes de fazer o deploy (ou faça upload depois via Vercel) e redeploy.
- Ferramentas recomendadas para gerar `.usdz`:
  - Apple Reality Converter (macOS) — GUI simples para converter `.glb`/`.gltf` → `.usdz`.
  - `usd_from_gltf` / `gltf2usd` (pip / ferramentas open-source) para automação server-side.
  - Serviços SaaS (se preferir não converter localmente).

Observações e próximos passos:
- Este é um demo genérico: se você quiser que o visualizador use o `.glb` real do copo (modelo proprietário), basta colocar o `.glb` em `public/assets/cup.glb` e eu adapto o código para carregar o `.glb` automaticamente.
- Se quiser, eu posso gerar um script (Node.js) que pega a arte enviada pelo usuário, aplica como textura no `.glb` e gera automaticamente o `.usdz` pronto para AR (ideal para produção).

Se quiser que eu gere o ZIP agora, eu já deixei tudo pronto — baixe e faça o deploy no Vercel. Se preferir, eu posso também subir para um repositório que você me autorize (ex.: GitHub) — me diga qual caminho prefere.
