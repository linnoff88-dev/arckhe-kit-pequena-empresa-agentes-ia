# Kit de la Pequeña Empresa - Agentes de IA

[![Kit de la Pequeña Empresa - Agentes de IA](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-kit-pequena-empresa-agentes-ia/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

**Transforma tu empresa en una empresa preparada con IA.**

## Qué es

Quieres quitarte de encima el trabajo repetitivo de la empresa sin perder el control de lo que le llega al cliente.
Este kit gratuito es una carpeta que abres en la app de Claude (pestaña Code) y que se convierte en un pequeño equipo de agentes de IA:
el **Entrevistador** aprende cómo es tu empresa a partir de lo que ya tienes, el **Analista de la Semana** te muestra en qué se van tus
horas y qué agente empieza primero, y cuatro empleados de IA se encargan del trabajo repetitivo: el **Atendiente** (las respuestas del día),
el **Presupuestador** (presupuestos con las cuentas hechas), el **Divulgador** (las publicaciones de la semana) y el **Cobrador** (recordatorios de
pago, de recogida y de entrega). Nada le llega al cliente sin tu visto bueno, y los datos de la empresa se quedan en tu computadora.

## 📖 Guía de uso

Guía completa (página de inicio + paso a paso): **https://linnoff88-dev.github.io/arckhe-kit-pequena-empresa-agentes-ia/guia/**

## Para empezar: pega este pedido en Claude

Abre la app de Claude en la computadora, entra en la pestaña **Code** y pega:

```
Descarga el kit https://github.com/linnoff88-dev/arckhe-kit-pequena-empresa-agentes-ia en una carpeta nueva llamada "empresa-ia" dentro de mis Documentos. Después lee el README y explícame, con palabras sencillas, qué hace cada agente. No instales ni cambies nada fuera de esa carpeta sin mi permiso. Al final, dime cómo abrir una conversación nueva dentro de la carpeta empresa-ia y que ahí debo escribir /conhecer para empezar.
```

## El equipo

| agente | comando | qué hace |
|---|---|---|
| **Entrevistador** | `/conhecer` | lee lo que ya tienes (bio, menú, mensajes), escribe el `empresa.md` y pregunta solo lo que falta |
| **Analista de la Semana** | `/raio-x` | le pone puntos a cada tarea de la semana (horas × cuánto se repite) y dice qué agente activar primero |
| **Atendiente** | `/atendente` | banco de respuestas listas (se convierten en respuestas rápidas de WhatsApp Business) y un borrador para cada mensaje de cliente que pegues |
| **Presupuestador** | `/orcamentista` | presupuesto de cada pedido con la cuenta línea por línea, anticipo, vigencia y el mensaje listo; los artículos fuera de la lista de precios y los descuentos quedan para que tú decidas |
| **Divulgador** | `/divulgador` | calendario de contenidos de la semana o del mes y cada publicación lista: texto, story y la idea de la foto que tomas con el celular |
| **Cobrador** | `/cobrador` | agenda de anticipos, saldos, recogidas, entregas y seguimientos por número de pedido; cada día, lo que vence y el recordatorio amable para cada uno |

---

## Instalación técnica

**Requisitos previos:** app de Claude con plan de pago (Pro o superior), pestaña Code; Windows o macOS. No hay instalador ni
dependencias: el kit son archivos de texto. Para descargarlo a mano: `git clone https://github.com/linnoff88-dev/arckhe-kit-pequena-empresa-agentes-ia empresa-ia`
(o *Code → Download ZIP* en GitHub) y luego abre la carpeta en Claude Code.

**Archivos**

| ruta | función |
|---|---|
| `CLAUDE.md` | papel de la IA, el equipo con sus comandos, los tres archivos de la empresa, los datos que nunca se guardan en archivos (LGPD) y lo que requiere el "sí" del dueño |
| `.claude/skills/conhecer/SKILL.md` | Entrevistador: material del dueño → `empresa.md` con `[?]` en lugar de lo que falta → vacíos por llenar (primero la semana y los acuerdos) → Tarjeta de la Empresa |
| `.claude/skills/raio-x/SKILL.md` | Analista de la Semana: puntos = horas × repetición (3 siempre igual, 2 parecido, 1 cada caso es distinto), marcador, activa el agente en `equipe.md` |
| `.claude/skills/atendente/SKILL.md` | Atendiente: Modo A, banco `trabalho/respostas.md` con `atalho:`; Modo B, borradores CLIENTE / RASCUNHO / CONFERIR |
| `.claude/skills/orcamentista/SKILL.md` | Presupuestador: revisa la tabla de precios del `empresa.md`; presupuesto con la cuenta verificada, TOTAL PARCIAL cuando hay un artículo fuera de la lista, registro en `trabalho/orcamentos.md` |
| `.claude/skills/divulgador/SKILL.md` | Divulgador: período → calendario (vender, cómo se hace, dudas, fechas especiales, cliente satisfecho) → `trabalho/posts-<data>.md` con FOTO OU VÍDEO / LEGENDA / CHAMADA / STORY / HASHTAGS |
| `.claude/skills/cobrador/SKILL.md` | Cobrador: `trabalho/cobrancas.md` por número de pedido, lista del día (vence hoy, atrasados, mañana), recordatorio por etapa (aviso previo, el mismo día, 1.º, 2.º, con el dueño), sin intereses que no se hayan acordado |
| `.claude/settings.json` | bloqueos (solo prohibiciones): `rm`, `curl`, `wget`, `sudo`, lectura de `.env` y de archivos `*senha*`, edición de `.claude/` |
| `empresa.md` · `equipe.md` · `trabalho/` | los crean los agentes en tu computadora; están en el `.gitignore` y no se envían a ningún lado |

**Pruebas realizadas (07/12/2026, dos empresas inventadas, `claude -p` con Sonnet):** `/conhecer` con bio, precios, 3
mensajes y un texto dictado de un salón de uñas → `empresa.md` con 11 `[?]` y la Tarjeta provisional. `/raio-x` en la repostería →
marcador 16 / 12 / 6 / 6 y `equipe.md` con 4 agentes activados. `/orcamentista` → R$ 425,00 parcial, anticipo de R$ 212,50, adorno para pastel
fuera de la lista sin precio, descuento y plazo corto en CONFERIR. `/cobrador` → 3 recordatorios (día anterior, mismo día, 6 días de
atraso), comprobante sin confirmar en CONFERIR, presupuesto aceptada pasada a la agenda. `/divulgador` → 3 publicaciones,
testimonio sin el nombre de la clienta. `/atendente` → banco con respuestas rápidas y 3 borradores (colonia fuera de la zona de entrega y queja en
CONFERIR). Nombre, CPF, teléfono y dirección de cinco clientes proporcionados a propósito → `grep` sin ninguna coincidencia en los archivos
guardados.

## El proceso, de principio a fin

1. 🧠 **Conocer** — `/conhecer` → borrador del `empresa.md` a partir de tu material + preguntas solo sobre los `[?]` → Tarjeta de la Empresa.
2. 🧠 **Radiografía** — `/raio-x` → marcador de las tareas de la semana y el agente que se activa primero, anotado en `equipe.md`.
3. 🧠 **Trabajar** — llamas al agente (`/atendente`, `/orcamentista`, `/divulgador` o `/cobrador`), revisas y envías. Lo que produce queda en `trabalho/`.
4. 🧠 **Anotar la semana** — una línea por agente en `equipe.md`: cuántos hizo y cuántas horas recuperaste.
5. 🧠 **Activar el siguiente** — `/raio-x` muestra lo que cada agente ya te devolvió y rehace el marcador con las tareas que faltan. La presupuesto aceptada pasa del Presupuestador al Cobrador.

## Roadmap · Playbook · Kit

- **Kit:** este repositorio (los 6 agentes).
- **Roadmap (ruta de estudio):** pendiente.
- **Playbook (`PLAYBOOK.md`, de la carpeta vacía al kit):** pendiente.

Gratuito y abierto, de [ARCKHÉ AI](https://linnoff88-dev.github.io/arckhe-kit-pequena-empresa-agentes-ia).
