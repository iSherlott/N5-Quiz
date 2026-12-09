# N5-Quiz

Aplicativo de prática de japonês para quem está se preparando para o JLPT N5. Reúne atividades e simulados em um site estático, com possibilidade de instalação como aplicativo web nos navegadores compatíveis.

**[Abrir N5-Quiz](https://isherlott.github.io/N5-Quiz/)**

## O que você encontra

- Exercícios de estudo e 11 simulados temáticos, com atividades de compreensão auditiva quando disponíveis.
- Interface em português e exercícios em japonês.
- Suporte a PWA por manifesto e service worker. O acesso offline depende de quais recursos o navegador já armazenou; não conte com áudio externo offline.

Para treinar especificamente partículas, use o [Sakura-Quiz](https://isherlott.github.io/Sakura-Quiz/). São projetos diferentes.

## Executar localmente

A aplicação não exige instalação de dependências nem etapa de build para rodar. Sirva a raiz por HTTP para que recursos de PWA possam funcionar. Por exemplo, com Python 3 instalado:

```sh
python -m http.server --bind 127.0.0.1 8000
```

Abra `http://localhost:8000`. A disponibilidade de instalação e de áudio depende do navegador e dos recursos de cada atividade.

- `index.html`: interface e fluxo de estudo.
- `data.js` e `exams.js`: banco de exercícios e simulados.
- `manifest.webmanifest` e `sw.js`: configuração da PWA e cache.
- [Workflow de deploy](.github/workflows/deploy.yml): publicação no GitHub Pages.

## Projeto e manutenção

Criado no GitHub em **03/06/2026**. O site online está disponível, sem calendário de releases anunciado. É um projeto independente de estudo, não um material oficial do JLPT.

## Reutilização do código e conteúdo

Você pode usar a demo pública para estudar. A versão pública não concede licença aberta para reutilizar, modificar ou redistribuir o código de autoria do mantenedor. Para isso, solicite autorização prévia por e-mail de [iSherlott](https://github.com/iSherlott); valem as condições confirmadas por escrito. Essa autorização não abrange materiais ou áudios de terceiros, que têm suas próprias condições.
