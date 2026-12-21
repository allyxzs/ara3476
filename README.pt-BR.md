# Cultivo em vasos · Calculadora de rega · ARA 3476

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Estima a rega de vasos e recipientes: litros por semana, por planta e na estação.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Estima a rega de vasos e recipientes: litros por semana, por planta e na estação. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Rega profunda e menos frequente vence o borrifo diário na maioria dos canteiros.
- A compensação da chuva é chute: confira o solo com o dedo antes de pular.
- Cobertura morta é água guardada; cubra o solo nu quando puder.
- Regar de manhã perde menos para a evaporação que ao meio-dia.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:34760> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Plantas / vasos** = `16.0`
- **Litros por planta por semana** = `2.5`
- **Semanas** = `8.0`
- **Compensação da chuva (%)** = `10.0`

Saídas:

- **Litros no total**: `288.0`
- **Litros por semana**: `36.0`
- **Litros por planta (estação)**: `18.0`
- **Média de litros por dia**: `5.14`

```console
$ ./bin/ara3476 demo
Container Gardening Watering Calculator
{"agent": "ara3476", "name": "Container Gardening Watering Calculator", "inputs": [16.0, 2.5, 8.0, 10.0], "result": [288.0, 36.0, 18.0, 5.14]}
$ ./bin/ara3476 calculate 16.0 2.5 8.0 10.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3476","port":34760}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

Auxílio de planejamento, não recomendação agronômica profissional: espaçamento, água e datas são estimativas iniciais para jardim caseiro. Solo, clima, cultivar e pragas mudam tudo - observe suas plantas, siga o envelope de sementes e a orientação local, e ajuste. Nada aqui substitui um agrônomo para cultivo comercial.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (34xx · Garden, Plants & Cultivation).
