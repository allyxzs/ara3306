# Fibonacci e razão áurea · Caçador de padrões · ARA 3306

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Descobre o padrão em razão áurea a partir de três valores e prevê um termo distante.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Descobre o padrão em razão áurea a partir de três valores e prevê um termo distante. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Três valores cabem em muitos padrões; o quadrático é o palpite honesto mais simples.
- Se o crescimento do salto é zero, é uma sequência aritmética simples.
- Preveja longe, depois teste com um quarto valor real antes de acreditar.
- Padrões na natureza aproximam; raramente obedecem exato.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:33060> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Primeiro valor** = `1.0`
- **Segundo valor** = `2.6180000000000003`
- **Terceiro valor** = `5.854`
- **Prever termo nº** = `12.0`

Saídas:

- **Termo previsto**: `107.79`
- **Primeiro salto**: `1.62`
- **Crescimento do salto**: `1.62`
- **Salto médio**: `2.43`

```console
$ ./bin/ara3306 demo
Fibonacci & Golden Ratio Pattern Finder
{"agent": "ara3306", "name": "Fibonacci & Golden Ratio Pattern Finder", "inputs": [1.0, 2.6180000000000003, 5.854, 12.0], "result": [107.79, 1.62, 1.62, 2.43]}
$ ./bin/ara3306 calculate 1.0 2.6180000000000003 5.854 12.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3306","port":33060}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

É um auxílio lúdico de aprendizagem: as fórmulas são exatas para o modelo mostrado (passos aritméticos, ajuste quadrático de padrão, geometria de quadrado/círculo), mas padrões reais podem quebrar o modelo. Probabilidade aqui é para dados, moedas e brincadeira em sala — nunca dica de aposta. Confira resultados surpreendentes à mão; é aí que mora o aprendizado.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (33xx · Living Math & Patterns).
