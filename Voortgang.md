Welkom bij de ArtAtHome Wiki. 

Hieronder vind je per week mijn voortgang bij het vak WAFS.

### Week 1,2

Ik ben begonnen met het maken van een een wireframe en breakdown schets. Ik heb ervoor gekozen om eerst de data uit de API te fetchen. Ik heb nog nooit met een API gewerkt dus dit is allemaal nieuw voor mij. Uiteindelijk is het me gelukt om wat kunst uit de API te fetchen en te tonen op mijn website. Het volgende probleem was dat ik moest fixen dat de data van de API op de juiste plek weergegeven werd. Dit was mij gelukt doormiddel van QuerySelector en insertAdjacentHTML. Daarna ben ik aan de slag gegaan met de CSS en wat Javascript voor de zoekbalk.

### Sketches
First wireframe

<img width="673" alt="Schermafbeelding 2022-02-18 om 13 10 09" src="https://user-images.githubusercontent.com/70572501/154680509-42d12d95-e919-4179-9eed-0b096f337c53.png">

States wireframe

<img width="646" alt="Schermafbeelding 2022-02-18 om 13 11 42" src="https://user-images.githubusercontent.com/70572501/154680738-9145a065-58b5-409a-8c7d-5d25b5988be1.png">
                                                               
Loading state uitgewerkt  

<img width="617" alt="Schermafbeelding 2022-02-18 om 13 13 27" src="https://user-images.githubusercontent.com/70572501/154681007-5ae34d71-b0f5-44a4-a457-374d1e5e4621.png">

Eerste versie van de website uitgewerkt (einde week 2)

<img width="1031" alt="Schermafbeelding 2022-02-18 om 13 14 35" src="https://user-images.githubusercontent.com/70572501/154681153-939c11e3-7672-439d-a3da-e797131056c2.png">

### Week 3

Ik ben begonnen met een search functie te maken. Dit heb ik gefixed door de url aan te passen en het ingevulde gedeelte van de input er neer te zetten. 
```javascript
export function search(searchBar) {
    let searchTerm = searchBar.value;
    let url =
        "https://www.rijksmuseum.nl/api/nl/collection?key=2mU4mudb&q=" + searchTerm + "&ps=5";
    console.log(url);
    getData(url);
}
```

De rest van de dag ben ik bezig geweest met refactoren. Dit hield voornamelijk in dat ik namen van functions veranderd heb, de code structuur wat veranderd heb en een begin gemaakt aan het omzetten van de API en Render HTML function naar meerdere functions zodat het in modules gebruikt kan worden.

Ik ben begonnen met het maken van modules. Dit was aan het beginnen een enorm gedoe omdat ik weer naar mijn hele structuur moest kijken. Na veel trail and error is het me uiteindelijk wel gelukt. Ik heb mijn GetAndRenderData function opgesplitst in twee aparte functies. In de GetData Functie haal ik de API data op en in de RenderData functie Render ik de data die ik laat zien op mijn pagina. Ik zie het nut wel in van de modules aangezien mijn javascript een stuk overzichtelijker is geworden. 

```javascript
export function getData(url) {
    const data = fetch(url)
        .then(response => response.json())
        .then(data => {
            testSection.innerHTML = ""
            searchError(data)
            renderData(data)
        })
        /* ------------------------------------------------Gebruiker word op de hoogte gesteld van een error */
        .catch(err => {
            flyIn()
            testSection.insertAdjacentHTML('afterbegin',
                `
            <article>
                <p>Oeps, er is iets fout gegaan.</p> 
                <h1>Herlaad de pagina om het opnieuw te proberen</h1>
            </article>
        `)
        })
}
```
```javascript
function renderData(data) {
    hideLoading()
    flyIn()
    header()
    console.log(data)
    data.artObjects.forEach(kunst => {
        testSection.insertAdjacentHTML('afterbegin',
            `
            <article>
                <p>${kunst.title}</p> 
                <p>${kunst.principalOrFirstMaker}</p>
                <img src="${kunst.webImage.url.slice(0, -3)+"=s1000"}">
            </article>
        `)
    })
}
```

Ook is mijn loading state om een of andere reden verdwenen. Ik ga nu proberen een nieuwe loading state te maken zodat de gebruiker alsnog op de hoogte is.

### Week 4

Ik ben begonnen met het uitzoeken hoe het precies werkt met routing. Ik ben aan de slag gegaan met route. Ik heb een nieuw js bestandje aangemaakt genaamd routie.js Daarin heb ik de code gekopieerd die op de routie site stond. vervolgens heb ik in mijn script.js mapje het volgende neergezet:

```javascript
routie({
    '': () => {
         console.log('werkt neef')
        /* ------------------------------------------------loading state aanzetten */
        showLoading()
        /* ------------------------------------------------API data fetchen */
        getData(url)
    }
});
```

Hier zeg ik eigenlijk dat als de hash niks bevat dan gaat hij dan verbinding maakt met de API. 

De volgende stap zou dan nu zijn dat ik per schilderij een id kan meegeven die dan in de hash te vinden is. Ik ga proberen dit te fixen maar ik weet niet of dit gaat lukken binnen de tijd.

Ik heb ook een nieuwe file genaamd States.js. Hierin hebben ik de error handling en andere States die uitgevoerd worden. Zo is mijn api.js bestand nog meer overzichtelijk.

### Hieronder wat documentatie over het proberen met id's

Ik probeer in eerste instantie de id van elke individueel schilderij in de url te zetten. Dat is mij eindelijk gelukt door in de Render html een link te zetten om het hele schilderij heen. Als je op het schilderij klikt dan verschijnt de juiste ID bij het schilderij in de url.
```css
<article>
     <a href="#kunst/${kunst.id}">
        <p>${kunst.title}</p> 
        <p>${kunst.principalOrFirstMaker}</p>
        <img src="${kunst.webImage.url.slice(0, -3)+"=s1000"}">
     </a>
</article>
```

De volgende stap is dus die id mee nemen naar de getData zodat ik wat kan doen met die id. 
```css
const renderData = (data, id) => {
    if (!id) {
        hideLoading()
        flyIn()
        header()
        data.artObjects.forEach(kunst => {
            htmlSection.insertAdjacentHTML('afterbegin',
                `
                    <article>
                    <a href="#kunst/${kunst.id}">
                            <p>${kunst.title}</p> 
                            <p>${kunst.principalOrFirstMaker}</p>
                            <img src="${kunst.webImage.url.slice(0, -3)+"=s1000"}">
                    </a>
                    </article>
            `)
            console.log(kunst.id)
        })
    } else {
        details(data, id)
    }
}
```
Hier zeg ik als er geen id staat dat hij gewoon normaal de pagina moet laden en als er wel een id staat moet hij wat anders gaan doen.

Het punt alleen is dat ik er niet achter kom waarom er geen id wordt meegegeven als er wel een id staat in de url hash. Ik heb een aantal dingen geprobeerd maar ik kom er niet echt uit. Ook qua tijd ga ik het niet redden maar het is wel een leuke issue voor later dus ik houdt hem tussen mijn issue's op GitHub.

### Reflectie leerproces

Voordat ik aan dit vak begon had ik nog nooit gewerkt met een API. Ik vind het heel gaaf hoe ik in 4 weken tijd heb kunnen leren hoe ik verbinding maak met een API, kan filteren wat ik uit de API wil halen en het kan renderen op mijn pagina. Voor mijn gevoel ben ik nog een beginnende javascript developer waardoor ik misschien wat minder snel werk als andere mensen. Daarom vond ik het fijn dat ik zo nu en dan wat kon vragen aan mede studenten of aan de leraar. Ik heb enorm veel geleerd op javascript gebied en kan deze kennis heel goed mee nemen naar andere vakken. 


