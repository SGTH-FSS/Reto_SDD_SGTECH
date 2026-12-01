# Reto SDD: agente de órdenes de compra

Reto práctico de Spec-Driven Development (SDD) de SG Tech. Aquí están la especificación y los datos para construir, con un agente de programación, un agente conversacional que valida y crea órdenes de compra en un SAP simulado.

El portal de la sesión explica el método, el reto y las herramientas: https://sdd-sgtech.vercel.app

## Qué hay en este repositorio

```
PRD.md        la especificación: contexto, historias de usuario, reglas de control,
              arquitectura, casos de aceptación y prueba manual
fixtures/
  maestros/     proveedores, centros de costo, indicadores de IVA y condiciones de pago
  solicitudes/  seis solicitudes de compra (sol-001 a sol-006) con su correo,
                cotización, aprobación y, en un caso, factura
```

No hay código. Ese es el reto: construirlo a partir de la especificación.

## Cómo intentarlo

1. Descarga este repositorio como ZIP o clónalo:
   ```bash
   git clone https://github.com/SGTH-FSS/Reto_SDD_SGTECH.git
   ```
2. Abre la carpeta con tu agente de programación (Claude Code u otro).
3. Dale esta instrucción y responde sus preguntas:
   ```
   Lee PRD.md completo y revisa la carpeta fixtures/. Antes de escribir código:
   (1) dime qué entendiste en cinco líneas, (2) lista las ambigüedades que
   encuentres y pregúntame, (3) propón un plan técnico y espera mi aprobación.
   Después divide el plan en tareas verificables, implementa una por una y
   demuéstrame con las pruebas que los seis casos de la sección 7.6 dan el
   resultado esperado.
   ```
4. Aprueba el plan solo cuando respete el PRD, y exige las pruebas en verde.
5. Compara tu resultado con la tabla de la sección 7.6 del PRD.

## Reglas del juego

- La especificación manda. Si el código la contradice, se corrige el código.
- El modelo no inventa valores: todo dato sale de una herramienta.
- Nada se crea sin pasar los controles. Los bloqueos no se saltan ni confirmando.
- La clave del modelo de lenguaje va en una variable de entorno. Nunca en el repositorio.

## Qué se espera al final

| Caso | Situación | Resultado esperado |
|---|---|---|
| sol-001 | Flujo normal | Orden creada sin intervención |
| sol-002 | El proveedor no existe | Bloqueada (RC1) |
| sol-003 | Aprueba alguien sin autoridad en ese centro de costo | Bloqueada (RC2) |
| sol-004 | La cotización difiere 6 % de la solicitud | Requiere confirmación (RC5) |
| sol-005 | La factura es anterior a la solicitud | Requiere confirmación y queda marcada como retroactiva (RC8) |
| sol-006 | Falta el IVA y las condiciones de pago | Requiere confirmación (RC6) con valores derivados del proveedor |

El detalle completo está en `PRD.md`, sección 7.6.

## Sobre los datos

La empresa, las personas, los proveedores, los NIT y los correos son ficticios (Cordillera Tech S.A.S.). No hay credenciales ni información real.
