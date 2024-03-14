## 4 maart - briefing

Vandaag hebben we de briefing met de opdrachtgever TuMi Mundo gehad.
--> link naar briefing

## 5 maart - setup

ik heb geprobeerd om de ontwikkelomgeving op te zetten, maar dit lukte niet. dus gestopt. gehuild. en begonnen met de wiki opzetten en de huisstijl kleuren en elementen inventariseren. 

## 6 maart - setup poging twee

Met hulp van Wing en Yujing is het gelukt om alles te installeren en klaar te zetten. Door ```sudo npm install --no-cache``` te gebruiken in de terminal werkte het nu wel. Ook de helper map moest er nog in. 

## 6 maart - begin bouw en directus

Ik heb een aantal verhalen toegevoegd in directus en ben begonnen met het bouwen.
Ik heb de nav in een partial gezet.

```html
<nav>
    <ul>
        <li>
            <a href="/" <% if (current=='/' ) { %> class="active" <% } %>>Home</a>
        </li>
        <li>
            <a href="/stories" <% if (current=='/stories' ) { %> class="active"<% } %>>Stories</a>
        </li>
        <li>
            <a href="/playlists" <% if (current=='/playlists' ) { %> class="active"<% } %>>Playlists</a>
        </li>
    </ul>
</nav>
```

door de if loopjes krijgt de pagina waar je op dat moment bent de class active. 


### progress

![Scherm­afbeelding 2024-03-06 om 17 01 26](https://github.com/lisagjh/tumi-mundo-server-side-website/assets/131701505/c346da18-8c80-48c2-b9fd-a26819e72cb7)


## 7 maart

hele dag gecodeerd, van alles geprobeerd. ging best soepel tot ie ineens zei /playlists not defined (was zeker wel defined). Met hulp van Anne het weer aan de praat gekregen.

## 8 maart - code/design review!

Met Suus en medestudenten van het TM team een code/design review gedaan. Feedback enzo te vinden bij [testen](https://github.com/lisagjh/tumi-mundo-server-side-website/wiki/5.-Testen-%F0%9F%A7%AA#0803---codedesign-review)


## 11 maart

home page beter responsive gemaakt, is nu zo goed als af. Begonnen met de pages van stories en playlists

```css
@media (min-width: 530px) {
  main {
    display: grid;
    justify-content: center;
  }

  .playlist-wrapper,
  .story-wrapper {
    width: 100%;
    max-width: 40rem;
    --space-big: 2.2rem;
    padding: 0 var(--space-big);
  }

  .playlist-container {
    width: 100%;
  }

  .story-container {
    display: grid;
    place-items: center;
    grid-template-columns: 1fr 1fr;
    gap: 0 1rem;
  }

  .story {
    display: grid;
    place-items: center;
    width: 100%;
    max-width: 21rem;
    height: 28rem;
  }

  .story .story-extras {
    display: flex;
    flex-direction: row;
    align-self: flex-end;
    justify-self: center;
  }
}

@media (min-width: 630px) {
  header {
    --space-big: 3rem;
    nav {
      padding-left: var(--space-big);
    }

    .top-content {
      padding-right: var(--space-big);
    }
  }
}
```

## 12 - verder met responsive

Ik heb nog een paar kleine dingetjes aangepast om het beter eruit te laten zien op verschillende schermen.

Ook ben ik begonnen met het maken van een detail pagina van de stories. 

## 13 maart - /stories/:slug

```js
app.get("/stories/:slug", function (request, response) {

  fetchJson(`${apiUrl}/tm_story?filter[slug][_eq]=${request.params.slug}`).then((data) => {
    console.log(data)
    // response.render("story", {
    // })
  })
})
```

Ik wil niet de id in de url hebben staan, maar de slug. dit bleek nog een heel probleem te zijn. maar, met dit stukje code zou ik het volgende sprint werkend moeten hebben. Voor nu laat ik het hierbij, en neem ik dit mee voor volgende sprint.

Hier heb ik hulp bij gehad van Justus en Joost.
