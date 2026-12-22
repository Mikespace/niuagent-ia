# NIUAGENT IA

Conecta Claude a tu cuenta de [NIUAGENT](https://www.niuagent.com) para conciliar pagos. La IA lee tu
cartera y tu cobranza, la compara contra el reporte o el portal de tu aseguradora y te enseña qué recibos ya se
cobraron. Los marca como pagados, con su fecha real, solo cuando tú le dices que sí. Nunca borra ni cambia pólizas.

Necesitas una cuenta de NIUAGENT con plan de pago. La primera vez, conecta tu cuenta cuando Claude te lo
pida y pica «Permitir».

## Datos

- **Qué corre:** el plugin trae un conector y tres guías, sin programas propios. Para revisar un portal, Claude maneja
  tu navegador con una herramienta como Claude in Chrome y con la sesión que tú abriste. En el portal de Seguros
  Monterrey también corre JavaScript en esa pestaña para mandar la consulta de recibos y leer la tabla.
- **Qué lee de NIUAGENT:** pólizas y recibos, con el nombre del cliente abreviado (primer nombre e iniciales). Nunca
  el nombre completo, RFC, CURP, correo, teléfono, domicilio, fecha de nacimiento ni notas.
- **Qué lee del reporte o del portal:** lo que traiga el archivo que le des o las páginas del portal que
  abre para buscar los recibos: póliza, recibo, fechas, montos, el nombre completo del contratante y, si vienen ahí,
  su teléfono o correo.
- **Qué guarda en NIUAGENT:** solo la fecha y el monto de cada pago que tú apruebas. El monto es el del reporte
  o portal, o el que el recibo ya tenía en NIUAGENT; al conciliar en el portal de Seguros Monterrey siempre es este último.
- **Qué sale a otro servicio:** al conciliar contra el portal de tu aseguradora, la IA solo lee el portal. Lo único
  que manda ahí son búsquedas del propio portal: un número de póliza, fechas y filtros, cuando un paso lo pide. En
  Seguros Monterrey van con el resto del formulario de esa página, tal como el portal lo trae. Lo que Claude
  lee lo procesa Anthropic, con tu cuenta y bajo sus términos. Los datos de NIUAGENT no se mandan a ningún otro lado.

[Guía, datos que ve la IA y soporte](https://www.niuagent.com/ia/) ·
[Privacidad](https://www.niuagent.com/legal/aviso-privacidad.html#niuagent-ia) ·
[contacto@niuagent.com](mailto:contacto@niuagent.com)
