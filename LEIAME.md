# Mel — Minha Jornada de Estudos (v1.2)

**Tecnologia:** HTML, CSS e JavaScript puros em um único arquivo (`index.html`). Sem frameworks, servidor ou APIs pagas.
A fonte vem do Google Fonts (opcional: sem internet, usa fontes do sistema).

**Armazenamento:** `localStorage` do navegador, chave `mel.v1`. Ao atualizar de versão, uma cópia dos dados anteriores é guardada em `mel.v1.bkp-v1` ou `mel.v1.bkp-v2`.
Backups das versões 1.0 e 1.1 (texto copiado em *Backup e configurações*) são migrados automaticamente ao restaurar.

## Publicar no GitHub Pages
1. Crie um repositório no GitHub (por exemplo `mel`).
2. Envie o arquivo `index.html` para a raiz do repositório.
3. Em *Settings → Pages*, escolha *Deploy from a branch*, branch `main`, pasta `/ (root)`.
4. Aguarde alguns minutos: o site fica em `https://SEU-USUARIO.github.io/mel/`.

## Atenção aos dados
Os dados ficam no navegador e no endereço do site. Ao mudar para o endereço do GitHub Pages, o app começa vazio.
Antes, em *Backup e configurações* no endereço atual, use **Copiar backup**; no novo endereço, cole o texto e use **Restaurar**.
