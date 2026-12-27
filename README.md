# Auto body shop website demo

A one-page website for shops that do body repair, paint and paint protection film (PPF). It is designed for the phone first: customers see what the shop does, answer two short questions, and send the finished message with two photos on WhatsApp. The shop books the inspection from there.

**[Open the live demo](https://raulciolea.github.io/auto-body-shop-demo/)** in Romanian, the main language, or **[in English](https://raulciolea.github.io/auto-body-shop-demo/en/)**.

[![The first screen: a black coupe in a garage under lit tubes, with the headline “Light shows everything.”](screenshots/desktop.jpg)](https://raulciolea.github.io/auto-body-shop-demo/en/)

## What you can try

### The same hood, before and after

The light comes on over a hood damaged by hail, then the bar crosses to the repaired one. After that the bar is yours: drag it with a finger, the mouse or the arrow keys. Hail damage shows up in the reflections: their edges turn wavy. After the repair, the reflections run straight across the whole hood. The dents are simulated on a photograph, and the page says so.

![The same hood: hail damage to the left of the bar, repaired to the right of it](screenshots/before-after.jpg)

### The full process

Below the hood, primer, base coat, clear coat and film go on a strip of bodywork, one after the other, once. Each of the five numbered steps lights up when its coat is there. After that the light follows the scrolling and the mouse. The dull coats blur the tubes on the ceiling, the clear coat and the film reflect them as sharp lines. The page draws the strip itself, and the footer says it is an illustration.

![A strip of bodywork under light tubes, from bare metal to film, with five numbered steps under it](screenshots/coats-of-paint.jpg)

### How much the film covers

Choose one of the three options and see on the car which panels are covered: they are lit, the others stay in shade. The option you choose goes into the WhatsApp message, and the button under the options shows that message on the page.

![A gray coupe with the film-covered panels lit and the others in shade, next to the three options](screenshots/film-coverage.jpg)

### The WhatsApp message

Two questions write the message: how the shop can help, and which car it is. A link under a service answers the first one by itself. “I am not sure” clears the other answers, names them and offers them back with one press. The page shows how much of the message is ready, and the photos are attached in WhatsApp. Nothing leaves the page until the customer presses the button. The demo has no shop phone number, so here the button shows the message instead of opening WhatsApp.

### Romanian and English

The language link in the header opens the same section in the other language. All texts, image descriptions and prepared messages exist in both.

## On the phone

<p>
<img src="screenshots/phone-romanian.jpg" width="32%" alt="The first screen on a phone, in Romanian">
<img src="screenshots/phone-questions.jpg" width="32%" alt="The first question on a phone, with one answer chosen and the progress in the bar at the bottom">
<img src="screenshots/phone-message.jpg" width="32%" alt="The prepared WhatsApp message on a phone, with the steps that follow">
</p>

## How the page guides the visitor

- One main button on every screen, always orange. No other text, line or control uses that color.
- On the phone, the button is large and a bar at the bottom keeps it within reach of the thumb.
- Small groups: five steps in the process, three film options, five answers to choose from, four steps to the estimate.
- Every press gets an answer at once, with a finger or a mouse, and the progress towards the message is always visible.
- The last section says what happens next and that a message commits the customer to nothing.

## How the page is made

- Plain HTML, CSS and JavaScript, without a framework. Both languages share the same style, script, fonts and photographs, so changing the language loads only the new text.
- The photographs come in several sizes, and each screen loads only the size it needs.
- No requests to other servers, no cookies, no analytics or advertising tools. What the visitor chooses or types stays in the page and leaves it only as the WhatsApp message.
- It can be used with the keyboard alone, and the text can be enlarged to 200%.
- It follows the reduced motion setting of the device and stays readable without JavaScript.
- It is tested automatically in Chrome at 13 widths from 320 to 1920 px, and separately in WebKit, the engine Safari uses, also with touch at phone size.

## What changes for a shop

The page does not belong to a company. The name, city, phone number, address, hours and legal details are in square brackets and are replaced with the shop’s own. The film options and the answers to the common questions are confirmed with each client. There are no prices, reviews or statistics, because those can only come from the shop.

## Contact

Made by Raul Ciolea. For a page like this for your shop:

- WhatsApp: [+40 755 801 102](https://wa.me/40755801102)
- Email: [raulciolea862@gmail.com](mailto:raulciolea862@gmail.com)

## Rights

© 2026 Raul Ciolea. All rights reserved. The page, its texts and its code can be viewed, but not copied or reused without written permission. The terms are in [LICENSE.md](LICENSE.md).

The photographs and the typefaces belong to their authors. They are listed, with their licenses, in [licenses](licenses/README.md).
