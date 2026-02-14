# Proposal Sanity (MVP)

Un mini tracker **local-first** para freelancers que pierden horas escribiendo propuestas:

- Registrar propuestas (horas, valor, outcome)
- KPIs rápidos (win-rate, horas/promedio, $/hora estimado)
- Timer para medir tiempo real
- Generador “dumb” de borrador (sin IA) para no empezar desde cero

## Demo

El sitio se publica automáticamente en **GitHub Pages** al pushear a `main`.

## Cómo correr local

```bash
python3 -m http.server 8080
# o
npx serve
```

Abrí: http://localhost:8080

## Próximo paso de validación

Si a Tincho le sirve, el siguiente paso es meter un backend mínimo para:

- Capturar emails (waitlist real)
- Guardar/compartir templates/snippets entre devices
- (Opcional) generación con LLM para propuestas + tracking de conversiones
