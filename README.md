This is Crystal Lam's repository for Project 3: *Binding*, a website "book" for [Typography & Interaction](https://typography-interaction-2627.github.io/project/3/).

The Designed Feeling brings together three texts about how design makes us feel a certain way, and how much of that feeling is designed on purpose. A soft gradient is meant to calm us down, a brand system is built to feel familiar even as it changes, and a mood board exists to sell a feeling before a product. The book asks the reader to notice that while it does the same thing to them.

* **01 · [Gradients](https://lamcrystal.github.io/binding/gradients/)**: Daisy Alioto, 2019. Why soft colour fades are everywhere, and why they're meant to soothe.
* **02 · [Dynamic Identities](https://lamcrystal.github.io/binding/dynamic-identities/)**: Paul Davis, 2015. How identities are designed as systems that change but stay recognisable.
* **03 · [Hooked on a Feeling](https://lamcrystal.github.io/binding/hooked-on-a-feeling/)**: Michael Rock, 2015. Why brands now sell feelings instead of functions.

The order goes from what, to how, to why: a trend, the systems behind it, and why we want designed feelings in the first place. The book ends on Rock's last line, "we're left no choice but to favor what makes us feel", which is close to its title.

## Concept

The book is set up like a paint chip catalogue. Paint is sold by mood, so each chapter is a palette named after the feeling its reading describes: **Calm**, **Customised** and **Chic**. The cover image shows those three palettes pulled off a wall of plain colours, and the cards below it are the same three palettes as chapters you can open.

## Color

Every chapter uses the same three colour roles: a dark, a light and an accent. The dark and light are the calm base, and the accent carries the feeling.

* **Gradients:** indigo, soft pink and lavender. The essay defines gradients as "soft or pastel tones" meant to soothe, so the palette is soft on purpose, using the pinks, purples and blues of bisexual lighting from the text.
* **Dynamic Identities:** navy, cream and marigold. Navy and cream are the fixed parts of an identity, and marigold is the one element let loose, which is how Davis says a dynamic identity works.
* **Hooked on a Feeling:** charcoal, seashell and pink. Rock's first section is "The Head and the Gut". The grey and off-white are the rational head, the neutral colours of luxury branding, and the pink is the gut breaking through.

Sections repeat dark, accent, light as you scroll, so every chapter has the same rhythm in a different mood. The cover stays light and neutral so the three chapter palettes stand out.

## Type

Bebas Neue is used only for big moments: titles, section headings, the nav and quotes. It's tall and condensed, so the titles can fill the screen. Rubik is used for everything you read, because it stays clear at small sizes next to such a loud display face. Both were released in the 2010s, like all three readings.

The main words of each title are set at the full width of the screen, and small connecting words like "on a" drop to half size. Each chapter has one exception that comes from its reading: Gradients sits on the left, Hooked on a Feeling swings across the page like a feeling, and Dynamic Identities sits on the right, so the titles move across the book.

Orphans are fixed with non-breaking spaces between the last two words of each paragraph.

## Layout

Every chapter opens the same way, like a book cover: a title band filling most of the screen, with the title sitting at the bottom, then the author, date and a link to the original. The long texts are broken into sections, using headings taken from phrases in each essay.

The layout is mobile first, with one breakpoint at 700px. Above it, sections become a 12-column grid with the heading on the left and the text on the right. The cover cards sit side by side from 1000px. The nav is sticky and identical on every page, with the current page highlighted in that page's dark and light colours.

## Interaction

Interaction is kept small and only on things you can click. Links that start underlined lose the underline on hover, and links that start without one gain it. Nothing changes colour except the cover cards, which flip to their chapter's dark colour on hover, like the current page in the nav. Each whole card is a link, so it's easy to tap on a phone.

## Image and SVG

* **Image:** the cover illustration of a paint chip wall, with the three chapter palettes pulled out and named Calm, Customised and Chic. It sits between the intro and the chapter cards, so the chips being pulled out lead straight into the chapters.
* **Inline SVG:** a small paint chip next to "Cover" in the nav, linking back to the cover. It's one drawing, coloured by each page's CSS variables, so it shows that chapter's palette on every page, the same idea as Davis's dynamic identity.

## Build

HTML is semantic: `header`, `nav`, `main`, `article`, `section`, `footer`, `blockquote` and `figure`, with `aria-current` on the current nav link and alt text on the image.

`common.css` holds the whole design system. Every size and space is built from one base size, `--text-body`, so the book scales from one number. Each chapter's own `style.css` only holds its palette and its one exception. Cascade layers (reset, common, page) mean a page's own file always wins. Flexbox is used for the nav and title bands, and grid for the sections, the cover and the cards.

Text colours were checked for contrast on every band, and headings switch to the dark colour on light bands where the accent was too pale.

## Credits

Designed and coded by Crystal Lam for [Typography & Interaction](https://typography-interaction-2627.github.io/), Parsons School of Design, 2026–2027.

Texts by Daisy Alioto ([Vox](https://www.vox.com/the-goods/2019/3/1/18241592/gradients-facebook-coachella-daily-fading-pastel-design-trend)), Paul Davis ([Medium](https://pdtv.medium.com/dynamic-identities-85abb28fef2c)) and Michael Rock ([2x4](https://2x4.org/ideas/2015/hooked-on-a-feeling/)).

Typefaces: Bebas Neue (Dharma Type) and Rubik (Hubert & Fischer), both under the SIL Open Font License.

All design decisions are my own. I used Claude to explain some CSS concepts and create the cover image. Links to those chats are in the code as comments.
