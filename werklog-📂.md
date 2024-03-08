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




