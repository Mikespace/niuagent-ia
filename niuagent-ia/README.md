# NIUAGENT IA

Conecta Claude Code o Codex a tu cuenta de [NIUAGENT](https://www.niuagent.com) para conciliar pagos. La IA lee tu
cartera y tu cobranza, la compara contra el reporte o el portal de tu aseguradora y te enseña qué recibos ya se
cobraron. Los marca como pagados, con su fecha real, solo cuando tú le dices que sí. Nunca borra ni cambia pólizas.

Instálalo en Claude Code con:

```
/plugin install niuagent-ia --marketplace Mikespace/niuagent-ia
```

Necesitas una cuenta de NIUAGENT con plan de pago. Al instalarlo, autentica el conector (`/mcp` → niuagent →
Authenticate en Claude Code) y pica «Permitir» en NIUAGENT.

## Datos

- **Qué lee de NIUAGENT:** pólizas y recibos, con el nombre del cliente abreviado (primer nombre e iniciales). Nunca
  el nombre completo, RFC, CURP, correo, teléfono, domicilio, fecha de nacimiento ni notas.
- **Qué guarda en NIUAGENT:** solo la fecha y el monto de cada pago que tú apruebas.
- **Qué sale a otro servicio:** al conciliar contra el portal de tu aseguradora, la IA solo lee el portal. Lo único
  que escribe ahí es un número de póliza en el buscador del propio portal, cuando un paso lo pide. Los datos de
  NIUAGENT no se mandan a ningún otro sitio, correo ni formulario.

Guía, datos que ve la IA y soporte: <https://www.niuagent.com/ia/> ·
[Privacidad](https://www.niuagent.com/legal/aviso-privacidad.html#niuagent-ia) · <contacto@niuagent.com>
