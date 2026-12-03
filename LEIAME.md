# Mel — Minha Jornada de Estudos (v1.1)

**Tecnologia:** HTML, CSS e JavaScript puros, em um único arquivo (`mel.html`). Sem frameworks, sem servidor, sem APIs pagas.
A única chamada externa é a fonte (Google Fonts), opcional: sem internet, o app usa fontes do sistema.

**Armazenamento:** `localStorage` do navegador, chave `mel.v1`. Antes da migração para a v1.1, uma cópia dos dados antigos é guardada na chave `mel.v1.bkp-v1`.

## Como executar fora da plataforma
1. Dê dois cliques em `mel.html` (abre no navegador), ou hospede o arquivo em qualquer hospedagem estática (GitHub Pages, Netlify, servidor próprio).
2. Os dados ficam no navegador e no endereço em que o arquivo é aberto. Abrir por `file://` ou por outro endereço começa vazio.
3. Para levar seus dados: em *Backup e configurações*, use **Copiar backup** no endereço antigo e **Restaurar** no novo.

## Alterando o código
Abra `mel.html` em um editor de texto. O CSS fica no início, o JavaScript no final do arquivo.
