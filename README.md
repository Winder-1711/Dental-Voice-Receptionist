# 🦷 AI Voice Receptionist for Dental Clinics (Demo)

**Telnyx · Make · MCP (Composio) · Google Sheets**

> **Estado: demo / proyecto personal.** Probado de extremo a extremo con llamadas telefónicas reales, pero **todavía no está desplegado con clínicas de pago**. Este repositorio documenta la arquitectura y lo que aprendí construyéndolo.
>
> *English summary:* a Spanish-speaking AI phone receptionist for dental clinics. It answers calls, collects the caller's details, flags urgent cases, logs every call in Google Sheets and routes by opening hours. Built with Telnyx AI Assistants, Make and MCP. Personal demo, not deployed with paying clients.

![Diagrama de flujo de llamadas](assets/flow-diagram.png)

## 🎯 El problema

Las clínicas pequeñas pierden pacientes cada día porque nadie contesta el teléfono mientras el equipo atiende en consulta. Una recepcionista de voz con IA contesta siempre, recoge los datos y avisa de lo urgente.

## ⚙️ Qué hace

- **Contesta llamadas reales en español** a través de un número de teléfono.
- **Recoge los datos de la persona que llama** y el motivo de la llamada.
- **Detecta casos urgentes** y los marca para que una persona los atienda.
- **Registra cada llamada** en una hoja de Google Sheets mediante MCP.
- **Distingue horario de apertura y fuera de horario** con un webhook de Make.
- **Mantiene límites seguros:** no da precios ni consejo médico, y deriva a una persona cuando corresponde.

## 🧩 Arquitectura

| Pieza | Herramienta | Función |
|---|---|---|
| Asistente de voz | Telnyx AI Assistant | Atiende la llamada y conversa en español |
| Modelo de lenguaje | Kimi-K2.6 (vía Telnyx) | Razonamiento y respuestas |
| Enrutado por horario | Make (webhook) | Comprueba si la clínica está abierta |
| Registro de llamadas | MCP con Composio → Google Sheets | Guarda cada llamada y sus datos |

### Decisión de diseño: *fail-open*

Si la comprobación de horario falla, el asistente **sigue atendiendo** en lugar de colgar o quedarse en silencio. Es mejor atender una llamada con información incompleta que perderla.

## 🧪 Pruebas

- Llamadas reales de extremo a extremo.
- Varias personas llamando a la vez para comprobar que el asistente responde en paralelo.

## 📚 Lo que aprendí

- Un agente de voz necesita **protocolos claros y límites** más que "personalidad".
- Cualquier dependencia externa (horarios, hojas de cálculo) debe tener un **plan B** que no pare la llamada.
- La parte difícil no es el modelo, sino el **flujo de la conversación y la derivación a una persona**.

## 🚧 Pendiente

- Piloto con una clínica real.
- Informe mensual de llamadas recuperadas.
- Revisión legal de la información que se recoge (RGPD) antes de usarlo con datos reales.

## 🔒 Seguridad

Este repositorio **no contiene claves, tokens ni datos de pacientes**. Las credenciales se gestionan fuera del código.

## 📫 Contacto

**Winder Jesús** · AI Automation Specialist · Valencia, España
[Perfil de Upwork](https://www.upwork.com/freelancers/~01097e7ac9fa2712d5) · [LinkedIn](https://www.linkedin.com/in/winder-delgado-ai)

## Licencia

MIT — ver [LICENSE](LICENSE).
