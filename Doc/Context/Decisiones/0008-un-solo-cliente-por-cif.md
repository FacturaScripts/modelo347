# 0008. Los importes de un solo cliente se piden por CIF/NIF

- Fecha: 2026-12-28
- Commits: pendiente
- Estado: vigente

## Contexto

Otros plugins, como un portal de clientes, necesitan los importes y la carta de un único cliente. `loadCustomersData()` calcula todos y carga la ficha y la dirección de cada uno, y el texto de la carta solo se componía dentro del worker al enviarla.

## Decisión

`Lib/Modelo347::getCustomerByCifnif()` devuelve la fila de un cliente con las mismas consultas del cálculo general y el CIF/NIF como filtro añadido. Se busca por CIF/NIF, y no por código o subcuenta, porque es el dato que identifica al declarado ante la AEAT: un cliente con varias fichas recibe la suma de todas. `Lib/Modelo347Email::letter()` compone la carta, y la usa también el worker.

## Consecuencias

- El cálculo sigue en un único sitio ([0004](0004-calculo-en-lib-compartido.md)): un cambio de filtros afecta también a este método.
- Coincide con la pantalla cuando esta agrupa por CIF/NIF. Si agrupa por cliente y hay fichas duplicadas, la pantalla da una fila por ficha y el método, la suma.
- No aplica el importe mínimo: quien lo usa compara `total` con `amount`.
- Sin CIF/NIF devuelve un array vacío, para no mezclar a los clientes que no lo tienen.
- Con origen contable, una subcuenta compartida por varios clientes cuenta solo para el primero, igual que en el cálculo general.
- `letter()` compone la carta aunque la notificación esté desactivada, porque eso solo impide el envío. Si no existe, devuelve un array vacío.
