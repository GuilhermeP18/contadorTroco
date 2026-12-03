# Contador de Troco com IA

Reconhece moedas brasileiras (5, 10, 25 e 50 centavos e 1 real) pela câmera ou por foto e soma o total.

- Modelo de classificação treinado no [Teachable Machine](https://teachablemachine.withgoogle.com/) (`model.json`, `metadata.json`, `weights.bin`).
- No modo "várias moedas", as moedas são localizadas por detecção de círculos (transformada de Hough) e cada uma é classificada pelo modelo.

Para rodar localmente, sirva a pasta por HTTP (o modelo não carrega via `file://`):

```
python3 -m http.server
```
