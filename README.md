# CodeNest - site de prezentare pentru un start-up IT

Proiect realizat pentru laboratorul **L#3: Bootstrap**. Este o pagina de tip *one-page* care prezinta
o companie IT fictiva, construita cu **Bootstrap 5.3** si resursele din arhiva "Start-up IT".

## Structura proiectului

```
startup-it-site/
├── index.html        pagina principala
├── css/style.css     stilurile proprii
└── images/           imaginile redimensionate pentru web + logo
```

## Ce contine pagina

- meniu de navigatie fix, responsive, cu logo care duce la `index.html`;
- header de tip carusel (efect *fade*) cu 5 imagini;
- sectiuni: Despre noi, Servicii, Pachete, Portofoliu, Echipa, Cum lucraam, Cariere, Contact;
- 4 carduri cu imagine, titlu, tipul serviciului, pret si badge-uri pentru oferte/disponibilitate;
- layout pe 2, 3 si 4 coloane folosind grila Bootstrap;
- footer cu copyright, date de contact si linkuri catre retelele sociale;
- extra: intrebari frecvente cu `<details>`, validarea formularului, buton "inapoi sus".

## Fara JavaScript

Site-ul foloseste doar HTML si CSS (inclusiv CSS-ul Bootstrap, dar nu si JavaScript-ul lui):

- meniul pentru mobil se deschide cu un checkbox ascuns si un `label` (`:checked`);
- caruselul schimba imaginile singur, cu `@keyframes` si `animation-delay`, si se opreste la hover;
- intrebarile frecvente folosesc elementele `<details>` si `<summary>`;
- formularul este validat de browser (`required`, `type="email"`, `minlength`) si colorat cu `:user-invalid`.

## Rulare

Nu are nevoie de instalare: se deschide `index.html` in browser.

## Publicare pe GitHub Pages

1. Se creeaza un repository nou pe GitHub si se urca fisierele din acest folder.
2. in repository: **Settings → Pages → Branch: `main` / `(root)`** → Save.
3. Dupa un minut site-ul este disponibil la `https://<utilizator>.github.io/<repository>/`.

## Resurse

- [Bootstrap 5](https://getbootstrap.com/) si [Bootstrap Icons](https://icons.getbootstrap.com/)
- Fonturile Montserrat si Source Sans 3 de pe [Google Fonts](https://fonts.google.com/)
- Imaginile provin din arhiva pusa la dispozitie la curs.
