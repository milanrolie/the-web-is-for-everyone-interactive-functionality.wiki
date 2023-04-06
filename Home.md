## Analyseren

In de analysefase heb ik onderzocht hoe ik dit project het beste aan kon gaan pakken. Ik heb de instructions gelezen en gelijk even gekeken wat de DOD's zijn. Hierdoor had ik al snel door wat er in deze sprint gedaan moest worden. Ik heb mijn planning al snel in het project om moeten gooien omdat de API die wij gebruikte nog niet volledig functioneel was. 

Ik wilde dit project mijzelf uitdagen maar ook een goed project opleveren voor de opdrachtgever. Tijdens het analyseren heb ik een combinatie kunnen vinden tussen het grafisch uitdagen van mijzelf maar ook een passende oplossing voor de opdrachtgever op te leveren.

De analysefase heb ik ook gebruikt om de richting van mijn project te bepalen. Ik heb onderzoek gedaan naar verschillende dashboards die ik heb gevonden op het internet.

<img width="1334" alt="image" src="https://user-images.githubusercontent.com/112857190/226204814-d432ec94-9a21-4ba0-8395-c93d2f63c411.png">
<img width="1431" alt="image" src="https://user-images.githubusercontent.com/112857190/226204869-f40517d9-76b2-4e37-b50b-35b4f29c89c9.png">
<img width="1312" alt="image" src="https://user-images.githubusercontent.com/112857190/226204919-a74bd95e-3189-4b82-bed1-73483c746189.png">

<img width="997" alt="image" src="https://user-images.githubusercontent.com/112857190/230071625-cc0ec8cd-f067-4686-a742-fb98b6ebee3a.png">
<img width="725" alt="image" src="https://user-images.githubusercontent.com/112857190/230072558-7e417406-812d-461c-8943-0e6f1ac4cdfb.png">

In de sitemap en control flow hierboven staat mijn website in de grote lijnen. Door dit te doen is mij veel duidelijk geworden over hoe mijn website nou echt in elkaar zit. 

## Ontwerpen

Ik wilde graag gebruik maken van grid in dit project. Er zijn ontzettend veel gegevens die ingeladen moeten worden in de pagina. Hierdoor ben ik gaan schetsen. 

<img width="762" alt="image" src="https://user-images.githubusercontent.com/112857190/226842232-1c6ae139-8ff3-44f3-8184-08035167298e.png">
<img width="1440" alt="image" src="https://user-images.githubusercontent.com/112857190/226581353-102f21cf-5442-4e16-b18f-62b208bc776b.png">
<img width="450" alt="image" src="https://user-images.githubusercontent.com/112857190/230360952-d293245e-288a-4ad3-adb2-93e397e9ab68.png">

In deze schetsen heb ik globaal alle gegevens weergegeven zodat ik tijdens het bouwen een goed idee had waar ik alles kon plaatsen. 

Mijn inspiratie voor dit project komt vanuit de stijl die mij de afgelopen weken heeft geinspireerd. Omdat er zo veel gegevens weergegeven moesten worden wilde ik graag een industriele stijl gebruiken omdat dat niet afleid van de gegevens die weergegeven worden. Door typografisch onderscheid te maken tussen de verschillende elementen heb ik rust proberen te creëren.

<img width="501" alt="image" src="https://user-images.githubusercontent.com/112857190/229836956-2c840c3d-b529-4710-8b31-4dd6ce752683.png">
<img width="486" alt="image" src="https://user-images.githubusercontent.com/112857190/229837136-3494fe96-a3a8-4c85-8b05-4e59e5ff5471.png">


## Bouwen 
Tijdens het bouwen heb ik gebruik gemaakt van Node, Express, Ejs, Server side JS, CSS en client side Javascript. Ik ben begonnen met het opzetten van het document door alle onderdelen te installeren binnen mijn omgeving. Verder heb ik gebruik gemaakt van een redelijk complex grid om alle gegevens duidelijk in de pagina te verwerken. 

```CSS
main {
    position: relative;
    height: 100%;
    width: 100%;
    background-color: var(--main-offwhite);
    display: grid;
    grid-template-columns: repeat(12, 1fr);
    grid-template-rows: repeat(12, 1fr);
    grid-column-gap: 0px;
    grid-row-gap: 0px;
    transition: .5s;
    box-shadow: rgba(17, 17, 26, 0.05) 0px 4px 16px, rgba(17, 17, 26, 0.05) 0px 8px 32px;
}
```

In dit grid heb ik in ieder blok gebruik gemaakt van flexbox om de gegevens goed te lijnen met de pagina. 

Ik heb alle data in de pagina uit een statische JSON gehaald die is aangeleverd door UltiTV. Omdat de data uit meerdere bestanden moest komen heb ik in mijn code de urls van de API's gecombineerd met deze code: 

```javascript
const url = ["https://raw.githubusercontent.com/fdnd-agency/ultitv/main/ultitv-api"];
const postUrl = "https://api.ultitv.fdnd.nl/api/v1/players";
const apiUrl = "https://api.ultitv.fdnd.nl/api/v1/questions";

const urls = [
  url + "/game/943.json",
  url + "/game/943/statistics.json",
  url + "/facts/Player/8607.json",
  postUrl,
  apiUrl
];
```

Verder heb ik een formulier gecodeerd waarin er spelers toegevoegd kunnen worden aan de API. Deze heb ik opgebouwd zonder CSS zodat ik gebruik maak van progressive enhancement. Hierdoor functioneert de website ook prima op het moment dat de CSS niet zou werken. 

Het formulier kan posten door deze code: 

```javascript
app.post("/", (request, response) => {
  
  request.body.answers = [
    {
      content: request.body.content,
      questionId: request.body.question
    }
  ];
  console.log(request.body)
  
  postJson(postUrl, request.body).then((data) => {
    let newPlayer = { ...request.body };
    if (data.success) {
      response.redirect("/?memberPosted=true");
    } else {
      const errormessage = `${data.message}: De lul.`;
      const newplayer = { error: errormessage, values: newPlayer };
      console.log(errormessage);
      response.redirect("/");
    }
  });
});
```

## Integreren
Mijn website is gemaakt in Node.JS, hierdoor kan GitHub Pages de website niet gebruikt worden. Door middel van Cyclic wordt "npm start" uitgevoerd in de serveromgeving, waardoor je de website kunt bekijken. Dit was voor dit project nog een uitdaging omdat mijn gratis licentie niet voldoende was om meer dan drie projecten te uploaden. Hierdoor heb ik helaas mijn vorige project moeten verwijderen


## Testen 

Vandaag heb ik met het groepje van UltiTV gezeten om mijn website te testen op verschillende browsers en devices. Hier heb ik veel aan gehad. Mijn website was nog niet volledig responsive op de meeste devices. Hiervoor heb ik issues aangevraagd bij mijn UltiTV collega's. Door deze tests uit te voeren heb ik de volgende ondervondingen gedaan.

Mijn website was niet responsive op alle devices.
De inputvelden in mijn website zijn op alle devices net anders, dit is lastig in mijn ontwerp aangezien dit grote impact heeft op de uitstraling van mijn website.
Darkmode werkt helaas niet op het moment dat client side JS uit staat.
Ik moet waarschijnlijk gebruik gaan maken van een overflow scroll terwijl ik dit in eerste instantie niet heb bedacht.
Door de punten hierboven heb ik weer veel werk gekregen om mijn website goed te maken voor alle devices. Wel ben ik blij met de testresultaten omdat dit mij heeft laten inzien wat er nog moet gebeuren en wat ik de volgende keer anders aan ga pakken.
