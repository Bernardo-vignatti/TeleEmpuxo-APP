<div align="center">

# TeleEmpuxo

**Telemetria de empuxo em tempo real para testes de motor de foguete.**<br>
Um ESP32 lê a célula de carga, o app registra a queima e os overlays do OBS mostram os números na transmissão.

[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-ff5252)](LICENSE)
![ESP32](https://img.shields.io/badge/ESP32-HX711-e7352c?logo=espressif&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776ab?logo=python&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket-50%20Hz-00b8d4)
![OBS](https://img.shields.io/badge/OBS-overlays-302e31?logo=obsstudio)

[Read in English](README.md) · [Manual completo](docs/MANUAL.md)

<img src="docs/images/app.png" alt="App durante uma queima, com curva de empuxo, pico, impulso e log de eventos" width="100%">

<sub>As imagens desta página foram feitas com um ESP32 simulado, não com um teste real de motor.</sub>

</div>

## Por que existe

Um teste estático mostra o que o motor realmente entrega: pico, empuxo médio, impulso e tempo de queima. O TeleEmpuxo mede isso com peças baratas, guarda os dados brutos e deixa o operador controlar tudo de longe.

## Recursos

| | |
|---|---|
| 📈 **Medição ao vivo** | Força, pico, impulso e tempo de queima, enviados pelo ESP32 a até 50 Hz. |
| 🔥 **Detecção de queima** | Início e fim detectados pelo limiar de 2,0 N. A sessão só fecha quando o operador manda. |
| ⚖️ **Compensação de drift** | Regressão linear estima e remove o drift da célula em repouso. |
| 🎯 **Calibração assistida** | Calibre a célula pelo app, com um peso conhecido. |
| 🚀 **Modo missão** | Checklist GO/NO-GO e contagem regressiva com pausa, retomada e cancelamento. |
| 🎥 **Overlays para OBS** | Um HUD completo e um compacto, servidos pelo próprio app. |
| 💾 **Registros** | CSV com todas as amostras e gráfico PNG automático de cada sessão. |
| 🚦 **Sinais de segurança** | LEDs de estado no ESP32 e aviso de resfriamento depois da queima. |

<table>
<tr>
<td width="70%"><img src="docs/images/overlay.png" alt="Overlay completo com arco, gráfico, pico e tempo de queima"></td>
<td width="30%"><img src="docs/images/overlay-mini.png" alt="Overlay compacto"></td>
</tr>
</table>

## Como funciona

```mermaid
flowchart LR
  A[Célula de carga] --> B[HX711]
  B --> C[ESP32<br>filtro + LEDs]
  C -- "WebSocket :8765" --> D[App<br>drift, detecção, impulso]
  D -- "WebSocket :8766" --> E[Overlays do OBS<br>servidos na :8080]
  D --> F[CSV + PNG]
```

## Como usar

**1. Hardware.** ESP32, módulo HX711, célula de carga (5 a 50 kg) e dois LEDs.

| ESP32 | Liga em |
|---|---|
| GPIO 15 / GPIO 5 | HX711 DOUT / SCK |
| GPIO 18 / GPIO 19 | LED amarelo (estado) / LED vermelho (queima) |
| GPIO 0 | Botão BOOT, abre o portal de Wi-Fi |

**2. Firmware.** Grave o [`esp32_telemetria.ino`](esp32_telemetria/esp32_telemetria.ino) pela Arduino IDE. Bibliotecas: HX711 (Bogdan Necula), WebSockets (Markus Sattler), WiFiManager (tzapu) e ArduinoJson. Na primeira vez, informe o Wi-Fi e o IP do computador pelo portal.

**3. App.**

```bash
pip install -r requirements.txt
python telemetria_app.py
```

**4. OBS.** Adicione uma fonte de navegador com `http://localhost:8080/overlay.html?max=40`, em que `max` é o fundo de escala em newtons.

O [manual](docs/MANUAL.md) traz calibração, procedimento de teste, parâmetros dos overlays e solução de problemas.

## Lendo um teste

<img src="docs/images/plot.png" alt="Gráfico automático com a curva de empuxo e a taxa de variação" width="100%">

O gráfico mostra a curva de empuxo e a taxa de variação, com impulso total, força média, pico e tempo de queima.

<details>
<summary><b>Estrutura do projeto</b></summary>

```
telemetria_app.py    app, servidores WebSocket e HTTP
overlay.html         overlay completo para OBS
overlay_mini.html    overlay compacto
esp32_telemetria/    firmware do ESP32
docs/                manual e imagens
```
</details>

## Segurança

Motores de foguete podem falhar com violência. Tire todos da área de risco antes de armar, opere de longe e espere o resfriamento antes de chegar perto. LED vermelho apagado não prova que o motor está seguro.

## Limitações conhecidas

- Ainda não há testes automáticos.
- Os servidores do app não têm autenticação e aceitam conexões da rede local. Use uma rede confiável e não exponha as portas à internet.

## Licença

[MIT](LICENSE).
