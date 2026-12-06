# Relic of the Clouds · Servidor (Render)

Servidor Node.js (sem dependências externas) que serve o jogo (`index.html`) e cuida de contas, saves e servidores online.

## Rodar local
```bash
node server.js   # http://localhost:8787
```

## Deploy no Render
1. New → Web Service → escolha este repositório (o `render.yaml` já configura tudo).
2. Build: `npm install` · Start: `npm start` · Plano Free.
3. Variável `TRUST_PROXY=1` (já está no `render.yaml`).
4. Se o endereço do serviço não for `https://relic-of-the-clouds.onrender.com`, troque esse endereço no `index.html` (procure por `onrender.com`).

## Variáveis opcionais
`DATA_DIR`, `MAINT_AT`, `MAINT_MIN`, `BOSS_RESPAWN_MIN`, `GOLD_RATE`, `KEEPALIVE_URL`, e backup no GitHub: `BACKUP_GH_TOKEN`, `BACKUP_GH_REPO`, `BACKUP_GH_BRANCH`, `BACKUP_MIN`.

> Nunca coloque tokens no código: configure em *Environment* no Render.
