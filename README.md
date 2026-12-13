# Asistente inteligente de inventario comercial

> 🏆 **Proyecto ganador del reto de Acerinox en el IndesIAhack 2026** (Madrid, ETSIT-UPM, 25 al 27 de noviembre de 2026). Equipo Agerox, `hack-ac04`.

Prototipo para IndesIAhack 2026, reto de Acerinox con Tinámica. Un comercial escribe una necesidad en lenguaje natural, o pega el correo de un cliente, y el asistente propone productos reales del inventario, explica el porqué técnico y ofrece una alternativa cuando no hay stock.

Los datos de este repositorio son sintéticos. El código está organizado para cambiar a los datos reales tocando un solo fichero (`asistente/datos.py`).

## El premio

IndesIAhack 2026 fue un hackathon de 48 horas organizado por IndesIA en la ETSIT de la Universidad Politécnica de Madrid. Había cinco retos planteados por empresas, cada uno con un premio de 1.000 € para el mejor equipo. Acerinox, con Tinámica, planteó el reto de siderurgia: un asistente inteligente de inventario comercial. Nuestro equipo lo ganó.

Pruebas y enlaces:

| Qué | Enlace |
|---|---|
| Web oficial del hackathon: fechas, retos y premio por reto | [indesiahack.org](https://indesiahack.org/) |
| Repositorio del equipo, con el resultado y la presentación ante el jurado | [Agerox/asistente-inventario-inox](https://github.com/Agerox/asistente-inventario-inox) |
| Presentación al jurado (PDF) | [docs/Agerox-presentacion.pdf](https://github.com/Agerox/asistente-inventario-inox/blob/main/docs/Agerox-presentacion.pdf) |
| Reto planteado por Acerinox | [acerinox.com](https://www.acerinox.com/) |

Este repositorio es mi versión del código: el núcleo del asistente, la evaluación y la PWA con roles. El código entregado al jurado está en el GitLab de la organización (`hack-ac04`), que no es público.

## Equipo

| Nombre | GitHub |
|---|---|
| Adrián Martín Martínez | [@adridata](https://github.com/adridata) |
| Alejandro De Jesús Ramírez | [@zacdejesus](https://github.com/zacdejesus) |
| David García | [@davidgrca](https://github.com/davidgrca) |
| Diego Miguel Navarro | [@diegomn16](https://github.com/diegomn16) |
| Luis Redrejo Santiago | |
| Mauro San Agustín Alonso | [@msanagustin](https://github.com/msanagustin) |

## Qué hace, en un minuto

1. El comercial (o el cliente) escribe lo que necesita: "chapa 316L 2B de 2 mm, 1.500 kg, para Madrid", o pega el correo de un cliente.
2. El modelo de lenguaje no escribe SQL ni aporta datos: solo elige filtros y llama a herramientas (`buscar_stock`, `ficha_tecnica`, `alternativas`, `prioridad_comercial`).
3. El código busca en el inventario, puntúa cada producto y explica cada punto que resta.
4. El validador comprueba que cada producto citado en la respuesta salió de verdad de las herramientas. Si no, la respuesta se descarta.
5. Si no hay stock, propone alternativas auditables (otro almacén, grado igual o superior, otro espesor).

## Arrancar

```
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
cp .env.example .env    # pon tu clave en ANTHROPIC_API_KEY
.venv/bin/streamlit run app.py
```

## Otros comandos

```
.venv/bin/python -m servidor               # API + PWA en http://127.0.0.1:8000
.venv/bin/python -m pytest                 # tests (132), no necesitan clave de API
.venv/bin/python -m asistente "pregunta"   # el asistente por terminal, con la traza de pasos
.venv/bin/python -m eval.evaluar           # evaluación: aciertos, latencia y coste por consulta
.venv/bin/python generar_datos.py          # regenera los datos sintéticos (semilla fija)
```

## Qué lo distingue

- No inventa productos. Cada id de la respuesta se comprueba por código contra lo que devolvieron las herramientas; si no coincide, el texto del modelo se descarta.
- Puntúa en vez de filtrar. Una bobina más ancha sirve con un corte y un stock parcial cubre parte del pedido; cada punto perdido lleva su explicación.
- Empuja el stock parado. Entre opciones técnicamente válidas, recomienda primero la que lleva más tiempo en el almacén, usando la rotación y el histórico de demanda.
- Entiende cómo piden los clientes. Acepta el grado como 316L, AISI 316L, 1.4404 o S31603, y correos con varias líneas de material.
- Sustituciones de grado auditables. Están en una tabla (`asistente/dominio.py`) y solo van hacia un grado igual o superior.

## Casuística básica

| Caso | Ejemplo de pregunta | Qué hace el asistente |
|---|---|---|
| Hay stock | Chapa 304 2B de 1,5 mm, 1.000 kg | Propone el producto que mejor encaja, con almacén y stock |
| Sin stock | Chapa 316 2B de 2 mm, 1.500 kg, desde Madrid | No lo inventa: busca alternativas (otro almacén, grado equivalente, otro espesor) |
| Norma o nombre técnico | ¿Tenemos EN 1.4404 en chapa 2B de 2 mm? | Traduce la norma al grado interno y busca con él |
| Pregunta ambigua | Necesito acero inoxidable para un cliente | No recomienda nada: pide grado, formato, medidas y cantidad |
| Lo que no existe | Chapa de aluminio 5754 de 3 mm | No propone ningún producto: el inventario no tiene nada parecido |

Los casos completos, con su criterio de acierto, están en `eval/preguntas.yaml`.

## PWA con dos roles

Además de Streamlit, el asistente se puede usar como aplicación web instalable (PWA), servida por una API FastAPI en `servidor/`. Usuarios de prueba: `comercial/comercial` y `cliente/cliente`.

- Comercial: ve stock, almacén, rotación, prioridad comercial y el panel de razonamiento.
- Cliente: ve disponibilidad y alternativas, nunca datos internos (margen, rotación, motivos de prioridad). El filtrado se hace en el servidor (columnas, herramientas y prompt por rol, en `asistente/roles.py`), no en la pantalla, y el rol sale del inicio de sesión.
- El cliente puede pedir una oferta y dejar un aviso de reposición cuando algo no tiene stock. La comprobación de reposición la hace código, sin modelo, y cada aviso queda como registro de demanda no atendida.

Para instalarla en un móvil hace falta HTTPS (los service workers solo funcionan en https o en localhost).

## Uso responsable de la IA

- Transparencia: cada recomendación muestra los pasos que dio el asistente y por qué resta puntos a cada producto.
- Sin alucinaciones de producto: ningún id llega al usuario sin pasar por el validador.
- Privacidad: el rol cliente nunca recibe datos internos, porque se filtran antes de llegar al modelo y a la pantalla.
- Datos sintéticos: este repositorio no contiene datos reales de Acerinox.

## Cómo se puntúa un producto

Cada producto candidato empieza con 100 puntos. `_ajuste` en `asistente/herramientas.py` le resta puntos por cada descuento y deja escrito el motivo en las notas del resultado.

- Corte de ancho (solo en formatos planos: bobina, chapa, fleje). Si el ancho del producto supera el pedido, se restan `5 + 20 × exceso` puntos, con un máximo de 25. El exceso es `(ancho_producto − ancho_pedido) / ancho_pedido`. Ejemplo: bobina de 1500 mm para un pedido de 1250 mm; exceso 0,2; se restan 9 puntos (queda 91).
- Stock parcial. Si el stock no cubre la cantidad pedida, se restan `50 × (1 − cobertura)` puntos, donde la cobertura es stock dividido entre cantidad pedida. Ejemplo: 600 kg para 1000 kg; cobertura 60 %; se restan 20 puntos.

Los valores (5, 20, 25 y 50) son una heurística para ordenar opciones, no un dato validado del sector. Conviene calibrarlos con los mentores de Acerinox antes de dar cifras al cliente.

## Estructura

```
app.py                  interfaz Streamlit
servidor/               API HTTP (FastAPI) y PWA: login, roles, ofertas, avisos, historial
asistente/
  agente.py             bucle: pregunta, modelo, herramientas, validador
  herramientas.py       buscar_stock, ficha_tecnica, alternativas, prioridad_comercial
  dominio.py            reglas del acero: alias de grados, sustituciones, pesos comerciales
  datos.py              acceso a datos (SQLite en solo lectura)
  proveedor.py          adaptador del modelo de lenguaje (Claude por defecto)
  validador.py          comprobación de los ids citados
  roles.py              qué ve y qué puede hacer cada rol
eval/                   casos de prueba y script de evaluación
data/                   inventario, demanda y fichas técnicas (sintéticos)
docs/arquitectura.md    explicación detallada del diseño
docs/pitch.md           guion de la demo de 3 minutos
```

## Configuración

Variables en `.env`:

| Variable | Para qué | Por defecto |
|---|---|---|
| `ANTHROPIC_API_KEY` | Clave de la API de Claude | (obligatoria) |
| `ANTHROPIC_MODEL` | Modelo | `claude-opus-5-5` |
| `LLM_EFFORT` | Profundidad de razonamiento: low, medium, high | `medium` |
| `LLM_PROVIDER` | Proveedor del modelo | `anthropic` |
| `DATA_DIR` | Carpeta de datos | `data/` |
| `PATRON_ID` | Forma de un id de producto (expresión regular) | `\bACX-\d{4,5}\b` |

## Pasar a los datos reales

1. Cargar los datos en SQLite y adaptar las consultas de `asistente/datos.py` a sus columnas.
2. Ajustar `PATRON_ID` a la forma real de los ids.
3. Revisar las tablas de `asistente/dominio.py` si aparecen grados, formatos o acabados nuevos.
4. Ejecutar los tests y la evaluación.

## Aviso

Proyecto hecho para un hackathon con datos sintéticos. No es un producto oficial de Acerinox, Tinámica ni IndesIA; los nombres se citan solo para dar contexto del reto.
