# NIUAGENT IA

Plugin de [NIUAGENT](https://www.niuagent.com) para **Claude Code** y **Codex**. Conecta tu IA a tu cuenta de NIUAGENT
para **conciliar pagos**: lee tu cartera y tu cobranza, la compara contra el reporte o el portal de tu aseguradora y deja
pagados, con su fecha real, los recibos que ya se cobraron. Siempre te enseña la lista antes de marcar.

Necesitas una cuenta de NIUAGENT con plan de pago. Guía completa, qué datos ve la IA y cómo desconectarla:
<https://www.niuagent.com/ia/>

## Instalar

```bash
# Claude Code
claude plugin marketplace add Mikespace/niuagent-ia
claude plugin install niuagent-ia@niuagent
# luego, dentro de Claude Code: /mcp → niuagent → Authenticate

# Codex
codex plugin marketplace add Mikespace/niuagent-ia
# luego, dentro de Codex: /plugins → instalar «NIUAGENT IA»
```

Al autenticar se abre NIUAGENT en tu navegador: pica «Permitir». Si tu cuenta tiene verificación en dos pasos, te pide
tu código primero.

¿Solo quieres el conector, sin el plugin? Su dirección es `https://www.niuagent.com/api/mcp` (HTTP con OAuth).

## Qué trae

- **Conector MCP** (`niuagent-ia/.mcp.json`): cuatro lecturas (buscar pólizas, ficha de póliza, cobranza, resumen de
  cobranza), una guía de conciliación y `registrar_pagos`, que solo marca recibos como pagados con tu confirmación.
- **Skills** (`niuagent-ia/skills/`): conciliar contra un reporte (Excel, CSV o PDF), contra el portal de tu aseguradora
  y contra el portal de agentes de Seguros Monterrey New York Life.
- **Ejemplo** (`niuagent-ia/ejemplos/reporte-aseguradora-ejemplo.csv`): un reporte de aseguradora ficticio para probar.

## English

NIUAGENT IA is the official NIUAGENT plugin for Claude Code and Codex. It connects your AI assistant to your NIUAGENT
account so it can reconcile insurance premium payments: it reads your policy portfolio and collections, compares them
against your insurer's payment report or agent portal, shows you the list of receipts that were already paid, and marks
them as paid in NIUAGENT, with their real payment date, only after you confirm. It never deletes or edits policies. A
NIUAGENT account with a paid plan is required. Documentation, data handling and support: <https://www.niuagent.com/ia/>.

## Soporte

<contacto@niuagent.com> · [Aviso de privacidad](https://www.niuagent.com/legal/aviso-privacidad.html#niuagent-ia) ·
[Términos](https://www.niuagent.com/legal/terminos.html)

Licencia [MIT](LICENSE).
