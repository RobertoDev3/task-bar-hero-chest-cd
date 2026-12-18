# Task Bar Hero Chest Timer

[![Task Bar Hero Chest Timer](docs/capa.png)](https://task-bar-hero-chest-cd.vercel.app)

[![Ver o site no ar](https://img.shields.io/badge/ver_o_site_no_ar-task--bar--hero--chest--cd.vercel.app-58b7ff?style=for-the-badge&logo=vercel&logoColor=white&labelColor=090c10)](https://task-bar-hero-chest-cd.vercel.app)

Um temporizador para a rota de farm de baús do jogo Task Bar Hero. Cada fase do jogo tem um cooldown próprio para o baú voltar a cair, e controlar isso de cabeça entre dez fases é chato. Aqui você marca a fase que acabou de farmar e o site conta o tempo, avisa quando ela libera e sugere qual é a próxima.

Está publicado em **[task-bar-hero-chest-cd.vercel.app](https://task-bar-hero-chest-cd.vercel.app)**, em inglês e português.

## O que faz

- **Rota com dez fases.** De 1-1 (Lv1) até 1-3 (Lv80), separadas por dificuldade: Normal, Pesadelo, Inferno e Tormento, cada uma com sua cor.
- **Cooldown por fase.** Ao clicar em Feito, a fase entra em CD com contagem regressiva e mostra o horário em que libera. Dá para resetar uma fase manualmente.
- **Próxima fase sugerida.** Um painel no topo mostra a primeira fase disponível na ordem da rota ou, se todas estiverem em CD, qual libera primeiro e em quanto tempo. A ordem pode ser invertida (início → fim ou fim → início).
- **Aviso sonoro.** Quando uma fase sai do CD toca um som curto, gerado no próprio navegador. Dá para desligar.
- **Histórico.** Cada baú marcado vai para o histórico com o horário, e cada fase mostra quantos baús já saíram dela. Dá para apagar um item (o que também desfaz o CD dele) ou limpar tudo.
- **Ocultar fases.** As fases que você não farma podem sair da rota e voltar depois.
- **Configuração.** Cooldown padrão ajustável (15 minutos por padrão, de 1 a 180), som ligado ou desligado e modo claro ou escuro.
- **Como funciona?** Um guia em imagem explica a mecânica dos baús e a rota, com zoom ao passar o mouse e opção de tela cheia.

Tudo fica salvo no `localStorage` do navegador, então dá para fechar a aba e voltar sem perder os timers.

## Stack

Next.js 16 com React 19, TypeScript e Tailwind CSS 4, com ícones do lucide-react. O visual é em estilo pixel, com painéis e botões próprios em `app/components/ui`. Os idiomas ficam num dicionário simples em `app/lib/i18n.ts`, com rotas `/en` e `/pt`; a raiz redireciona para `/en`.

## Rodando localmente

```bash
npm install
npm run dev
```

Abra `http://localhost:3000`, que vai direto para `/en`, ou `http://localhost:3000/pt` para a versão em português.

## Estrutura

```
app/
  [lang]/              layout e página de cada idioma
  farm-dashboard.tsx   estado da rota, timers e ações
  components/farm/     cabeçalho, próxima fase, cards, histórico, ocultas, configuração e guia
  components/ui/       botões, painéis e etiquetas no estilo pixel
  lib/farm-data.ts     lista de fases e estado inicial
  lib/farm-utils.ts    salvar e carregar, formatação de tempo e som
  lib/i18n.ts          textos em inglês e português
  assets/              imagem do guia
```

---

Feito por [Roberto](https://github.com/RobertoDev3).
