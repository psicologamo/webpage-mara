# Tarea: heredar el sitio web de Mara Orozco

> **Para Claude Code:** este archivo te lo entrega la persona con la que vas a trabajar. Es el hermano de Andrés y está aprendiendo a usar Claude Code. Desde ahora él va a ser el responsable del sitio web de Mara Orozco (psicóloga). Tu trabajo es **guiarlo paso a paso** por las tareas de abajo.

## Cómo trabajar con él (léelo primero)

- **Todo en español**, en palabras sencillas. Cuando aparezca algo nuevo (repo, token, DNS, deploy, MCP), explícalo en una o dos frases antes de usarlo.
- **Un paso a la vez.** Das el paso, esperas a que él diga que lo hizo y lo **compruebas tú** con un comando (`gh`, `git`, `netlify`, `dig`, `curl`) antes de pasar al siguiente. Si algo falla, explícale qué pasó y arréglenlo juntos antes de seguir.
- **Las cuentas son de él.** Los inicios de sesión los hace él en el navegador. Usa siempre los flujos de login por navegador (`gh auth login`, `netlify login`) para que nunca tenga que pegar contraseñas ni tokens en el chat. No inventes credenciales. Si hace falta algo de otra persona (Andrés o Mara), dile exactamente qué pedir y a quién.
- **Nada a producción sin que él lo confirme**, por lo menos hasta que te diga lo contrario.
- Al terminar cada tarea, hagan un resumen corto de lo que aprendió. Sugiérele guardar en tu memoria o en un `CLAUDE.md` del proyecto lo importante (dónde vive el sitio y cómo se publica), para que la próxima sesión arranque sabiendo todo.

## Contexto del proyecto

| | |
|---|---|
| Qué es | Sitio web estático de Mara Orozco, psicóloga. Es HTML y CSS puro, sin framework ni build. |
| Archivos | `index.html`, `politica-datos.html`, `netlify.toml` (`publish = "."`), `assets/` (fotos y favicon), `README.md` |
| Repo actual | `Andresdn14/mara-orozco-psicologa` (GitHub, **privado**, rama `main`). El dueño todavía es Andrés. |
| Hosting | **Netlify de Mara** (cuenta de ella). Sitio `merry-malabi-f78d0b.netlify.app`. Hoy NO está conectado a GitHub; se publicó a mano. |
| Dominio | **marapsicologa.com**, comprado en **Porkbun**. El DNS está en Porkbun: `ALIAS` en el raíz → `apex-loadbalancer.netlify.com` y `CNAME www` → `merry-malabi-f78d0b.netlify.app`. |
| Estado (26-nov-2026) | ✅ En vivo en https://marapsicologa.com con SSL válido (raíz y www). `www` redirige al dominio raíz. |
| Correo | Hoy el dominio tiene el **reenvío de correo de Porkbun** (`MX fwd1/fwd2.porkbun.com`, `TXT v=spf1 include:_spf.porkbun.com ~all`). No hay buzones reales. |
| Viejo | Andrés tiene un sitio temporal en *su* Netlify (`mara-orozco-psicologa.netlify.app`). **No es tuyo; no lo toques.** |

---

## Tarea 1. Conectar GitHub y heredar el repo

Objetivo: que el repo quede en **su** cuenta de GitHub y que tú (Claude) puedas trabajar con él desde su computador.

1. **Cuenta de GitHub.** Pregúntale si ya tiene una. Si no, que la cree en github.com y active la verificación en dos pasos (2FA).
2. **Instalar y conectar GitHub CLI.** Revisa si está `gh` (`gh --version`). Si no está:
   - En Mac: `brew install gh`.
   - En otro sistema: usa el instalador oficial de cli.github.com.

   Después, que él corra `gh auth login` y elija: GitHub.com → HTTPS → login con el navegador. Compruébalo con `gh auth status`.
3. **Pedir el repo.** Redáctale un mensaje para que se lo mande a Andrés, con su usuario de GitHub, pidiéndole:
   > Transferir el repo: en `github.com/Andresdn14/mara-orozco-psicologa` → **Settings → General → Danger Zone → Transfer ownership** → escribir mi usuario.

   Explícale que la transferencia mantiene el historial y que GitHub redirige la URL vieja.
4. **Aceptar.** Le llega un correo de GitHub para aceptar la transferencia. Cuando la acepte, compruébalo con `gh repo view <su-usuario>/mara-orozco-psicologa`. Si todavía no aparece, revisen juntos el correo o las notificaciones de GitHub.
5. **Clonar.** Pregúntale en qué carpeta quiere tener sus proyectos y clónalo ahí con `gh repo clone <su-usuario>/mara-orozco-psicologa`. Ábrelo y revisen juntos qué hay. El README explica el proyecto.
6. **Primera práctica (recomendada).** Hagan un cambio pequeño y sin riesgo, por ejemplo una línea en `README.md`: commit, push y verlo en GitHub. Así aprende el ciclo editar → commit → push.

✅ **Listo cuando:** `gh repo view` muestra el repo con **él** como dueño y hay un clon local en el que tú puedes trabajar.

---

## Tarea 2. Que tú (Claude) publiques en el Netlify de Mara

Objetivo: **sin scripts.** Cuando él diga "publica los cambios", tú haces el deploy directamente.

1. **Acceso a la cuenta de Netlify de Mara.** El sitio es de la cuenta de **Mara**. Pregúntale cómo va a entrar:
   - **(Mejor)** Mara lo invita a su equipo de Netlify: **Team settings → Members → Invite**. Así él usa su propio usuario. Si el plan gratis de Mara no permite invitar, explícale la alternativa:
   - Inicia sesión con la cuenta de Mara en el navegador, con permiso de ella, solo para el paso 2.
2. **Instalar y conectar Netlify CLI.** Revisa si está `netlify` (`netlify --version`). Si no está, instálalo con `npm install -g netlify-cli` (necesita Node.js; si no lo tiene, instálalo primero). Que él corra `netlify login`, que abre el navegador. Compruébalo con `netlify status`: **la cuenta o el equipo deben ser los de Mara.**
3. **Enlazar la carpeta con el sitio.** Dentro del clon, corre `netlify link` y elige el sitio `merry-malabi-f78d0b`. Esto crea `.netlify/state.json`; revisa que `.netlify` esté en `.gitignore`.
4. **No publicar el README.** Como `netlify.toml` dice `publish = "."`, al publicar la carpeta del repo también se subiría `README.md` (quedaría visible en `marapsicologa.com/README.md`). Antes del primer deploy, explícale el problema y decidan juntos cómo resolverlo. Por ejemplo, mover el sitio a una subcarpeta `site/` y cambiar `publish`. Prueba el cambio con un borrador.
5. **Deploy de prueba.** Haz un borrador con `netlify deploy --no-build --dir <carpeta>`. Le das el **draft URL** y él lo revisa en el navegador.
6. **Producción.** Solo cuando él confirme: `netlify deploy --prod --no-build --dir <carpeta>`. Comprueben que `https://marapsicologa.com` muestre el cambio.
7. **(Opcional) MCP de Netlify.** Explícale qué es un MCP y que Netlify tiene uno oficial. Busca en la documentación de Netlify cómo se agrega hoy a Claude Code; no lo asumas de memoria. Si él quiere, agrégalo. Con eso puedes revisar deploys, logs y dominios sin salir del chat.
8. **(Opcional, para después) Deploy automático desde GitHub.** Cuando ya domine lo anterior, en el Netlify de Mara se puede conectar el repo en **Project configuration → Build & deploy → Link repository**. Así cada push a `main` publica solo. Explícale la ventaja (no hay que acordarse de publicar) y el riesgo (todo lo que llegue a `main` sale a producción), y que él decida.

✅ **Listo cuando:** él te pide un cambio, tú lo editas, haces commit y push, publicas (primero el borrador y después producción, con su OK), y se ve en `marapsicologa.com`.

**Checklist rápida después de cada deploy** (corre tú los comandos):
- `curl -sI https://marapsicologa.com | head -1` → `HTTP/2 200`
- `curl -s https://marapsicologa.com | grep -c "Preguntas frecuentes"` → mayor que 0
- `echo | openssl s_client -connect marapsicologa.com:443 -servername marapsicologa.com 2>/dev/null | openssl x509 -noout -enddate` → una fecha futura

---

## Tarea 3 (opcional, pero muy interesante). Correo propio con Zoho Mail

Objetivo: un buzón real como **hola@marapsicologa.com** usando **Zoho Mail** y el dominio de Porkbun.

Antes de empezar:
- Pregúntale **quién tiene acceso a la cuenta de Porkbun** donde está el dominio. Todos los cambios de DNS se hacen ahí.
- Busca los planes actuales de Zoho Mail (gratis o pagos). Explícale qué incluye cada uno; por ejemplo, si el gratis permite usar el correo en Gmail o Apple Mail vía IMAP o solo en la web y la app de Zoho. Que él elija.

Pasos:
1. **Crear la cuenta de Zoho Mail** en zoho.com/mail con el dominio `marapsicologa.com`. Ojo con la **región** (zoho.com, zoho.eu, etc.): los valores de DNS cambian según la región. **Usa siempre los que muestre su panel de Zoho**, no los de memoria.
2. **Verificar el dominio.** Zoho da un registro `TXT` (o `CNAME`). Guíalo para crearlo en Porkbun → Domain Management → `marapsicologa.com` → **DNS**. Compruébalo con `dig +short TXT marapsicologa.com` antes de pulsar "Verify" en Zoho.
3. **Quitar el reenvío de Porkbun.** En Porkbun, desactiva **Email Forwarding** y borra los `MX` `fwd1.porkbun.com` y `fwd2.porkbun.com`. Si no se quitan, el correo se reparte entre los dos servicios. Explícale por qué.
4. **Registros de Zoho en Porkbun** (con los valores exactos de su panel):
   - **MX** (normalmente 3, con prioridades distintas).
   - **SPF:** **reemplazar** el `TXT` `v=spf1 include:_spf.porkbun.com ~all` por el de Zoho. **Solo puede haber un registro SPF.**
   - **DKIM:** un `TXT` que se genera en el panel de Zoho.
   - **DMARC (recomendado):** `TXT` en `_dmarc`, empezando suave (`p=none`).
5. **No tocar** el `ALIAS` del raíz ni el `CNAME www`. Son los del sitio web. Cuando termine, comprueba que la web siga en `HTTP/2 200`.
6. **Crear el buzón** `hola@marapsicologa.com` (o los alias que quiera) en Zoho.
7. **Probar:** manda un correo desde Gmail a `hola@` y responde desde Zoho. Que el correo llegue y que la respuesta no caiga en spam. Revisa con `dig +short MX marapsicologa.com` y con la herramienta de verificación de DNS de Zoho.
8. **Cambiar el enlace del sitio (si quiere).** Si quiere que el sitio muestre el correo nuevo, hagan el cambio en el HTML y publíquenlo con el flujo de la Tarea 2.

**¿Se puede conectar Claude con Zoho?** No lo asumas: **busca en la web el estado actual** y explícale lo que encuentres. Revisa en este orden:
- Si Zoho tiene hoy un servidor **MCP** oficial con Zoho Mail y cómo se agrega a Claude Code.
- Si no lo hay, otras opciones como la **API de Zoho Mail** o **IMAP/SMTP** (según el plan).

Explícale qué podría hacer Claude con esa conexión (leer, resumir y redactar correos) y los cuidados: permisos mínimos, y **nunca enviar correos sin que él lo confirme**. Si él quiere, configúrenlo juntos.

✅ **Listo cuando:** `hola@marapsicologa.com` recibe y envía correo sin caer en spam, y el sitio sigue funcionando.
