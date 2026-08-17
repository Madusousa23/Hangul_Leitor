# 한글 리더 · Leitor de Hangul

Uma ferramenta web para ler, decompor, romanizar, pronunciar e traduzir textos em coreano (Hangul) para português — tudo em um único arquivo HTML, sem dependências, sem build, sem framework.

![status](https://img.shields.io/badge/status-est%C3%A1vel-brightgreen)
![license](https://img.shields.io/badge/licença-MIT-blue)
![stack](https://img.shields.io/badge/stack-HTML%20%7C%20CSS%20%7C%20JS-orange)

## ✨ O que ele faz

Cole qualquer texto em coreano e o leitor:

- **Decompõe cada bloco silábico** em suas três partes — 초성 (inicial), 중성 (medial) e 종성 (final) — exibindo cada jamo individualmente e colorido, do jeito que o Hangul foi originalmente concebido: como peças combinadas.
- **Romaniza automaticamente** o texto, seguindo o sistema de Romanização Revista do Coreano (國語의 로마자 표기법).
- **Pronuncia em voz alta** — a frase inteira, uma sílaba específica (clicando no bloco) ou até um único jamo isolado (clicando na letra), usando a Web Speech API do navegador.
- **Pausa e retoma** a leitura em voz alta a qualquer momento.
- **Traduz para português** em tempo real, usando a API da Anthropic (Claude).

## 🖼️ Demonstração

<!-- Substitua pelo GIF/vídeo do repositório, ex: -->
<!-- ![demo](./demo.gif) -->

## 🚀 Como usar

Não há instalação, build ou dependências.

1. Baixe o arquivo [`leitor-hangul.html`](./leitor-hangul.html)
2. Abra no navegador (duplo clique ou `Arquivo > Abrir`)
3. Cole o texto em coreano na caixa de entrada
4. Clique em **해독하기 · Ler**

Ou sirva localmente:

```bash
python3 -m http.server 8000
# acesse http://localhost:8000/leitor-hangul.html
```

## 🎛️ Funcionalidades da interface

| Ação | O que acontece |
|---|---|
| Clicar em **Ler** | Decompõe o texto, gera a romanização e dispara a tradução |
| Clicar em um bloco silábico | Pronuncia aquela sílaba isoladamente |
| Clicar em um jamo (초성/중성/종성) | Pronuncia aquela letra isolada |
| Clicar em **🔊 Pronunciar** | Lê o texto completo em voz alta |
| Clicar em **⏸ Pausar** | Pausa/retoma a leitura em andamento |

## 🛠️ Stack técnica

- **HTML5 + CSS3** — layout e estilo, sem frameworks
- **JavaScript vanilla** — toda a lógica de decomposição e romanização
- **Web Speech API** (`speechSynthesis`) — pronúncia em voz alta (`lang: 'ko-KR'`)
- **Anthropic API** (`claude-sonnet-4-6`) — tradução coreano → português
- **Google Fonts** — `Noto Serif KR`, `Fraunces`, `JetBrains Mono`

Nenhuma biblioteca externa de JS é usada. O algoritmo de decomposição segue diretamente a fórmula do bloco Unicode Hangul (`U+AC00`–`U+D7A3`):

```
código = charCode - 0xAC00
final   = código % 28
medial  = ((código - final) / 28) % 21
inicial = (((código - final) / 28) - medial) / 21
```

## ⚠️ Limitações conhecidas

- A romanização é **aproximada**: segue a Romanização Revista, mas não aplica regras de assimilação consonantal entre sílabas vizinhas (ex: liaison, nasalização), então pode divergir levemente da pronúncia natural em frases mais longas.
- A pronúncia em voz alta depende da disponibilidade de uma voz `ko-KR` no navegador/sistema operacional do usuário — em alguns ambientes (ex: certos navegadores headless ou sistemas sem voz coreana instalada) o áudio pode não tocar.
- A tradução é gerada por IA e serve como referência — não substitui um tradutor humano ou profissional para contextos formais.
- O app faz uma chamada de rede para `api.anthropic.com` a cada tradução; sem conexão, a decomposição e a romanização continuam funcionando normalmente (são 100% locais), apenas a tradução falha.

## 📄 Licença

MIT — sinta-se livre para usar, modificar e distribuir.

## 🙌 Contribuindo

Pull requests são bem-vindos. Ideias de melhoria:

- Aplicar regras de assimilação na romanização (연음, 비음화, etc.)
- Suporte a hanja (한자) quando presentes no texto
- Modo de leitura sequencial sílaba-por-sílaba com destaque acompanhando o áudio
- Exportar a decomposição como imagem/PDF
