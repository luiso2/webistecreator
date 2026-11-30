# Outreach draft: Kate's Grooming

**Negocio:** Kate's Grooming
**Direccion real:** 34 S Federal Hwy, Unit B, Dania Beach, FL 33004 (a una cuadra de Hollywood, FL)
**Telefono:** (754) 295-1265
**Rating:** 5.0 estrellas, 48 resenas en Google
**Idioma principal:** en (ingles)
**Canal de contacto:** sin Instagram publico, sin email publico, sin plataforma de booking (Booksy/Vagaro/Fresha) encontrada. El unico canal verificado es el telefono y la ficha de Google Maps.
**has_own_site:** false
**Demo:** https://siteforge-demos.odd-forest-9504.workers.dev/kates-grooming/

Nota: em-dash check = 0 en index.html y en este documento (grep -c em-dash output/kates-grooming/index.html = 0).

---

## Email / mensaje largo (ingles, idioma principal del negocio)

Subject: A sample website for Kate's Grooming (Dania Beach)

Hi,

I came across Kate's Grooming while looking at pet groomers near Hollywood, FL. Your Google listing stood out: 5.0 stars across 48 reviews, with customers specifically mentioning how patient your team is with puppies on their first groom and with large, harder to handle dogs.

I didn't find a website linked anywhere (just the Google Maps listing), so I put together a sample page using your real photos, your real reviews and your phone number:

https://siteforge-demos.odd-forest-9504.workers.dev/kates-grooming/

A few things worth knowing:
- It doesn't touch your phone line, your Google listing or how people currently reach you. It's just an extra page.
- The photos are the ones already public on your Google profile (your storefront, and pets from your actual work).
- If you like it, I can put it on your own domain (kates-grooming.com or similar) and connect it properly. If it's not useful to you, just reply "no" and I won't follow up again.

No pricing is listed on the page since I couldn't find a published price list anywhere; it just invites people to call for a quote, the same way your shop already works.

Best,
Michael Vargas
Merktop

---

## DM / WhatsApp version

Dado que no hay Instagram ni WhatsApp publico verificado para este negocio, el mensaje de abajo esta pensado para enviarse por SMS/llamada al (754) 295-1265 o por el mensaje directo de la ficha de Google Business si el dueno lo habilita.

```
Hi! Found Kate's Grooming on Google, 5.0 stars with 48 reviews. No website linked, so I built a quick sample page with your real photos and reviews:

https://siteforge-demos.odd-forest-9504.workers.dev/kates-grooming/

Doesn't touch your phone or bookings, just a page for people to find you. Want it on your own domain, or not useful? Just let me know.

Michael Vargas, Merktop
```

Caracteres (dm_message, sin contar backticks): 378 (limite 450 OK).

---

## Pendientes para una sesion de aprobacion humana
- No hay email publico verificado: el envio por email NO puede hacerse via Resend. El unico contacto confirmado es telefonico.
- outreach queda en `pending_manual`: requiere llamar al (754) 295-1265 o visitar la tienda para entregar el link, o intentar el mensaje directo de Google Business si el dueno responde ahi.
- Si en el futuro se encuentra un Instagram o email real del negocio, actualizar `ig_url`/`ig_handle`/`social_label` en content.json y volver a correr derive.py + gate.py.
