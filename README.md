# Mapas de Decisão

PWA de guias de decisão passo a passo para situações cotidianas. Roda como app nativo no Android (instalável via navegador).

## Categorias

| Ícone | Categoria | Mapa | Fases |
|-------|-----------|------|-------|
| 🛡️ | Geral | Autoproteção | Pressão → Riscos → Veredito |
| 🚀 | Desenvolvimento | Filtro de Projetos | Viabilidade → Delegação → MEM |
| 💞 | Pessoal | Relacionamentos | Limites → Padrões → Ação |
| 🏥 | Bem-estar | Saúde | Urgência → Hábitos → Cuidado |
| ✨ | Pessoal | Estética | Motivação → Risco → Decisão |
| 🔮 | Interior | Espírito | Estado → Origem → Práticas |
| 💰 | Pessoal | Financeiro | Impulso → Orçamento → Metas |
| 📚 | Crescimento | Estudos | Motivação → Recursos → Plano |

## Stack

- **HTML/CSS/JS** — vanilla, sem framework
- **TailwindCSS** — via CDN (JIT browser build)
- **PWA** — `manifest.json` + service worker (`sw.js`) com cache-first offline

## Estrutura

```
bobometro/
├── index.html      # App completo (lógica, estado, rotas, UI)
├── manifest.json   # Manifest PWA
├── sw.js           # Service worker (cache offline)
└── icon.svg        # Ícone do app
```

## Instalação no Android

1. Abra o arquivo `index.html` em um servidor local ou hospedagem
2. No Chrome, toque nos três pontos → **"Adicionar à tela inicial"**
3. O app roda em modo standalone, sem barra do navegador

### Servidor local rápido

```bash
# Python
python3 -m http.server 8080

# Node
npx serve .
```

Acesse `http://localhost:8080` no Chrome e instale via "Adicionar à tela inicial".

## Arquitetura

Estado único e plano (`S`) com campos prefixados por categoria (`apRisks`, `devQ1`, `relState`…). Navegação via `go(p)` que reseta o estado da categoria ativa ao voltar para a fase 0. Cada categoria tem uma função `render<Cat>(el)` que despacha para arrays de funções por fase.

```
S.screen  →  SCREENS[S.screen](el)
S.phase   →  render<Cat>i / render<Cat>1 / render<Cat>2 …
```

Checkboxes de toggle usam o mapa `CK_MAP` e a função `ck(prefix, index)` para atualizar estado e UI sem re-render completo.
