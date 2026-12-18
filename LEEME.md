# Cafetería Shalom (SH82)

Tres pantallas que trabajan juntas en tiempo real con **Firebase**:

| Archivo | Para quién | Qué hace |
|---|---|---|
| `index.html` | Todos | Página de inicio para elegir la pantalla. |
| `shalom-caja.html` | Caja | Toma el pedido y lo manda **directo a Cocina**. Avisa con sonido cuando Cocina lo marca como listo. |
| `shalom-cocina.html` | Cocina | Recibe los pedidos al instante (con sonido), marca cada producto, cambia productos y avisa a la caja cuando está listo. |
| `sh82-caja-wpp.html` | Caja (opción simple) | Igual que la Caja, pero el pedido se abre en **WhatsApp** para mandarlo al grupo. Úsala si en cocina hay alguien que todavía no usa la pantalla de Cocina. |

Las dos cajas comparten **el mismo menú, los mismos números de pedido y las mismas ventas**. Un pedido hecho por WhatsApp también aparece en la pantalla de Cocina (con la etiqueta *WhatsApp*), así se pueden mezclar sin problema.

Todos los pedidos se siguen registrando en **Google Sheets** como antes.

## Cómo es el flujo

1. **Caja** arma el pedido → *Enviar a cocina* (o *Enviar por WhatsApp*).
2. **Cocina** ve el pedido nuevo con sonido, marca cada producto con ✓ o toca *Todo listo*.
3. **Caja** recibe el aviso 🔔 *Pedido #N está LISTO*. Al entregarlo, toca el chip *Listo · tocar al entregar*.
4. Al final del día, **Caja** → *Pedidos* → *Cerrar día*: archiva en Sheets y limpia la lista de Caja y Cocina.

> El botón *Cerrar día* está solo en la Caja, para que nadie en cocina borre por error pedidos que todavía falta cobrar.

## Configuración de Firebase (una sola vez)

En la [consola de Firebase](https://console.firebase.google.com/), proyecto `cafeteria-sh82-772a1`:

1. **Authentication → Método de acceso → Anónimo → Activar.**
2. **Realtime Database → Reglas**, pega esto y publica:

   ```json
   {
     "rules": {
       "sh82": {
         ".read": "auth != null",
         ".write": "auth != null"
       }
     }
   }
   ```

3. Si la app dice *"No se pudo conectar con Firebase"*, revisa el punto 1 y que el dominio donde está publicada la app (por ejemplo `tu-usuario.github.io`) esté en **Authentication → Configuración → Dominios autorizados**.

La configuración (`firebaseConfig`) ya está dentro de los tres archivos.

## Cambiar algo de la caja

Las dos cajas son **el mismo código**; solo cambia una línea:

```js
const MODO = 'cocina';    // en shalom-caja.html
const MODO = 'whatsapp';  // en sh82-caja-wpp.html
```

Si cambias el menú base (`MENU`) o el diseño en una, copia el mismo cambio en la otra. Los productos y precios que se cambian desde **⚙️ Menú del día** no necesitan esto: se guardan en Firebase y se ven en las dos cajas al instante.
