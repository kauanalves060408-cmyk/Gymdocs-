# GymDocs 🏋️

**GymDocs** é um Progressive Web App (PWA) para personal trainers criarem e gerenciarem fichas de treino personalizadas por aluno.

## Funcionalidades

- ✅ Criação e gerenciamento de treinos por aluno
- ✅ Separação dos exercícios por dia da semana
- ✅ Cada exercício com séries, repetições, carga e descanso
- ✅ Seleção de músculos trabalhados por dia
- ✅ Drag & drop para reordenar exercícios
- ✅ Exportação em PDF com fundo preto e texto vermelho
- ✅ Instalação como app offline (PWA)
- ✅ Backup e importação de treinos (.json)
- ✅ 100% responsivo (mobile e desktop)
- ✅ Dados salvos localmente (sem servidor)

## Instalação

1. Faça upload dos arquivos no repositório `Gymdocs` do GitHub
2. Ative o **GitHub Pages** nas configurações do repositório (branch `main`, pasta `/root`)
3. Acesse `https://SEU_USUARIO.github.io/Gymdocs/`
4. Clique em **"Instalar App"** para instalar como PWA offline

## Ícones

Para o app funcionar como PWA completo, adicione dois ícones na raiz do repositório:
- `icon-192.png` — 192×192 pixels
- `icon-512.png` — 512×512 pixels

> Se não tiver ícones, o app funciona normalmente no navegador. Os ícones são necessários apenas para a experiência de instalação completa.

## Arquivos

| Arquivo | Descrição |
|---|---|
| `index.html` | App completo (HTML + CSS + JS) |
| `manifest.json` | Configurações do PWA |
| `sw.js` | Service Worker para funcionamento offline |

## Como usar

1. **Novo treino** → clique em "+ Novo Treino", informe o nome do aluno
2. **Adicionar dias** → clique em "+ Adicionar Dia" e selecione os dias da semana
3. **Adicionar exercícios** → preencha nome, séries, reps, carga e descanso
4. **Exportar PDF** → na tela de visualização, clique em "📄 Exportar PDF"
5. **Backup** → use o botão "⟳ Backup" no cabeçalho para exportar/importar treinos

---

Made with ❤️ for Personal Trainers
