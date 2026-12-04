# my wee twee podcast web

A static mock-up of a podcast app inspired by the twee aesthetic and indie pop, built with HTML5 and CSS3 only.

**Live demo:** https://diegojosealonso.github.io/podcaster/

## Why I made it this way

I love taking a handcrafted, artisanal approach to coding, and I am deeply inspired by the **IndieWeb** philosophy—the idea that hosting and owning our own content, rather than relying on corporate social media platforms, gives us much more freedom to express ourselves authentically. The **twee** aesthetic and indie pop music feel like a natural extension of my own personality and creative voice, so building a cozy, personal corner of the web dedicated to them was the most genuine way to bring this project to life.
## About this demo

This project is a **static prototype** (mock-up). Because it does not use JavaScript or a database, all album cards on the main page currently link to a single sample podcast (*The Maybellines*), and all tracks in the episode list link to a single sample episode (*Sleep Over*). For now, the audio player features a short music sample from that album rather than a full podcast episode but I hope you enjoy the song hehe (it is cut because of copyright, obvi)

## How it's built

* **Languages:** Pure **HTML5** and **CSS3** (no JavaScript, frameworks, or preprocessors).
* **Layout & Styling:** Built using semantic HTML tags, **CSS Grid** for the 4-column catalog, and **Flexbox** for the header and detail views. It includes custom `:root` variables, `@keyframes` animations for the loader, interactive states (`:hover`, `:focus-visible`, `:active`), and a responsive `@media` breakpoint for mobile screens.
* **Custom properties & data attributes in `index.html`:** In `index.html`, I also took the opportunity to practice and review specific HTML attributes/properties we covered in class (such as `lang` attributes for accessibility/language switching, `aria-label`, and semantic structure). *(Nota: si te referías a atributos concretos como `lang="ja"`, `aria-label`, o variables CSS `:root`, puedes dejarlo así o ajustar el nombre exacto de lo que visteis en clase).*
* **Media hosting:** All images, decorative stickers, and audio samples are hosted on **Cloudinary**.

## Folder structure

```text
podcaster/
├── index.html      # Podcast list
├── podcast.html    # Podcast detail
├── episode.html    # Episode detail
├── css/
│   └── styles.css
├── screenshots/    # index.png, podcast.png, episode.png
└── README.md
````

## Figma Prototype

<img width="491" height="763" alt="Screenshot 2026-12-03 233532" src="https://github.com/user-attachments/assets/e11b7cfb-7979-4616-8c4d-5e3f00ce82bc" />

<img width="779" height="556" alt="Screenshot 2026-12-03 233542" src="https://github.com/user-attachments/assets/913e6863-6977-4749-8838-bf81fa29c59e" />

<img width="781" height="555" alt="Screenshot 2026-12-03 233547" src="https://github.com/user-attachments/assets/949ffcc4-441c-4c36-9f38-66504cac914d" />


## W3C

Just a quick note! It passes the W3C validator :)

<img width="1880" height="106" alt="image" src="https://github.com/user-attachments/assets/adca34f0-6201-4504-81cc-2d0b94a84386" />
