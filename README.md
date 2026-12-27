# Auto body shop website demo

A one-page website for shops that do body repair, paint and paint protection film (PPF). It is designed for the phone first: customers see what the shop does, send two photos of the car on WhatsApp, and the shop books the inspection from there.

**[Open the live demo](https://raulciolea.github.io/auto-body-shop-demo/)** in Romanian, the main language, or **[in English](https://raulciolea.github.io/auto-body-shop-demo/en/)**.

[![The first screen: a black coupe in a garage under lit tubes, with the headline “Light shows everything.”](screenshots/desktop.jpg)](https://raulciolea.github.io/auto-body-shop-demo/en/)

## What you can try

### The coats of paint

Scroll to the services: primer, base coat, clear coat and film go on a strip of bodywork, one after the other, once. After that the light follows the scrolling and the mouse. The dull coats blur the tubes on the ceiling, the clear coat and the film reflect them as sharp lines. The page draws the strip itself, and the footer says it is an illustration.

![A strip of bodywork under light tubes, from bare metal to film, with the name of each coat under it](screenshots/coats-of-paint.jpg)

### The same hood, before and after

Drag the bar across the hood with a finger, the mouse or the arrow keys. Hail damage shows up in the reflections: their edges turn wavy. After the repair, the reflections run straight across the whole hood. The dents are simulated on a photograph, and the page says so.

![The same hood: hail damage to the left of the bar, repaired to the right of it](screenshots/before-after.jpg)

### How much the film covers

Choose one of the three options and see on the car which panels are protected. The option you choose is added to the WhatsApp message.

![A gray coupe with the film-covered panels colored orange, next to the list of panels](screenshots/film-coverage.jpg)

### The lights in the garage

When the page opens, the tubes come on one after another, once. The “Turn the lights off” button switches them off, and only the tail lights stay on.

### The WhatsApp message

Customers get a message that is already written. They fill in the make, the model and what happened, then attach the photos. The demo has no shop phone number, so the button shows the message instead of opening WhatsApp.

### Romanian and English

The language link in the header opens the same section in the other language. All texts, image descriptions and prepared messages exist in both.

## On the phone

<p>
<img src="screenshots/phone-romanian.jpg" width="32%" alt="The first screen on a phone, in Romanian">
<img src="screenshots/phone-english.jpg" width="32%" alt="The first screen on a phone, in English">
<img src="screenshots/phone-message.jpg" width="32%" alt="The prepared WhatsApp message on a phone">
</p>

## How the page is made

- Plain HTML, CSS and JavaScript, without a framework. Both languages share the same style, script, fonts and photographs, so changing the language loads only the new text.
- The photographs come in several sizes, and each screen loads only the size it needs.
- No requests to other servers, no cookies, no forms, no analytics or advertising tools.
- It can be used with the keyboard alone, and the text can be enlarged to 200%.
- It follows the reduced motion setting of the device and stays readable without JavaScript.
- It is tested automatically in Chrome at 13 widths from 320 to 1920 px, and separately in WebKit, the engine Safari uses.

## What changes for a shop

The page does not belong to a company. The name, city, phone number, address, hours and legal details are in square brackets and are replaced with the shop’s own. The film options and the answers to the common questions are confirmed with each client. There are no prices, reviews or statistics, because those can only come from the shop.

## Contact

Made by Raul Ciolea. For a page like this for your shop:

- WhatsApp: [+40 755 801 102](https://wa.me/40755801102)
- Email: [raulciolea862@gmail.com](mailto:raulciolea862@gmail.com)

## Rights

© 2026 Raul Ciolea. All rights reserved. The page, its texts and its code can be viewed, but not copied or reused without written permission. The terms are in [LICENSE.md](LICENSE.md).

The photographs and the typefaces belong to their authors. They are listed, with their licenses, in [licenses](licenses/README.md).
