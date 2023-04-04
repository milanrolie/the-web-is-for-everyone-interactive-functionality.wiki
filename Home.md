


````
<%- include('./partials/head') %>

<main>
  <div class="commentary-tool-wrapper">
    <h1>UltiTV Commen- tary tool</h1>
  </div>

  <div class="random-facts-wrapper">placeholder fact</div>

  <div class="score-wrapper">
    <div class="team1 teams">
      <h2><%= data1.team1Name %></h2>
    </div>
    <div class="score">
      <span><%= data2.team1Score %></span>-<span><%= data2.team2Score %></span>
    </div>
    <div class="team2 teams">
      <h2><%= data1.team2Name %></h2>
    </div>
  </div>

  <div class="game-stats-wrapper">
    <table cellspacing="10" cellpadding="0">
      <thead>
        <tr>
          <td>pass</td>
          <td>turn</td>
          <td>O/D</td>
          <td>Score</td>
          <td>O/D</td>
          <td>turn</td>
          <td>pass</td>
        </tr>
      </thead>

      <tbody>
        <% data2.scoredPoints.forEach(point => { %> <% if (point.scored ===
        point.team1Name) { %> <% if (point.team1OorD === "O") { %>
        <tr class="score-info">
          <td><%= point.team1Passes %></td>
          <td><%= point.team1Turnovers %></td>
          <td><%= point.team1OorD %></td>
          <td><%= point.team1Score %> - <%= point.team2Score %></td>
          <td><%= point.team2OorD %></td>
          <td><%= point.team2Turnovers %></td>
          <td><%= point.team2Passes %></td>
        </tr>
        <% } else {%>
        <tr class="score-info-team-1 green">
          <td><%= point.team1Passes %></td>
          <td><%= point.team1Turnovers %></td>
          <td><%= point.team1OorD %></td>
          <td><%= point.team1Score %> - <%= point.team2Score %></td>
          <td><%= point.team2OorD %></td>
          <td><%= point.team2Turnovers %></td>
          <td><%= point.team2Passes %></td>
        </tr>
        <% } %> <% } else { %> <% if (point.team1OorD === "D") { %>
        <tr class="score-info-team-1 dark-red">
          <td><%= point.team1Passes %></td>
          <td><%= point.team1Turnovers %></td>
          <td><%= point.team1OorD %></td>
          <td><%= point.team1Score %> - <%= point.team2Score %></td>
          <td><%= point.team2OorD %></td>
          <td><%= point.team2Turnovers %></td>
          <td><%= point.team2Passes %></td>
        </tr>
        <% } else {%>
        <tr class="score-info-team-1 red">
          <td><%= point.team1Passes %></td>
          <td><%= point.team1Turnovers %></td>
          <td><%= point.team1OorD %></td>
          <td><%= point.team1Score %> - <%= point.team2Score %></td>
          <td><%= point.team2OorD %></td>
          <td><%= point.team2Turnovers %></td>
          <td><%= point.team2Passes %></td>
        </tr>
        <tr class="score-info-team-1 red">
          <td><%= point.team1Passes %></td>
          <td><%= point.team1Turnovers %></td>
          <td><%= point.team1OorD %></td>
          <td><%= point.team1Score %> - <%= point.team2Score %></td>
          <td><%= point.team2OorD %></td>
          <td><%= point.team2Turnovers %></td>
          <td><%= point.team2Passes %></td>
        </tr>
        <tr class="score-info-team-1 red">
          <td><%= point.team1Passes %></td>
          <td><%= point.team1Turnovers %></td>
          <td><%= point.team1OorD %></td>
          <td><%= point.team1Score %> - <%= point.team2Score %></td>
          <td><%= point.team2OorD %></td>
          <td><%= point.team2Turnovers %></td>
          <td><%= point.team2Passes %></td>
        </tr>
        <tr class="score-info-team-1 red">
          <td><%= point.team1Passes %></td>
          <td><%= point.team1Turnovers %></td>
          <td><%= point.team1OorD %></td>
          <td><%= point.team1Score %> - <%= point.team2Score %></td>
          <td><%= point.team2OorD %></td>
          <td><%= point.team2Turnovers %></td>
          <td><%= point.team2Passes %></td>
        </tr>
        <% } %> <% } %> <% }) %>
      </tbody>
    </table>
  </div>

  <div class="team1-players-wrapper">
      <% data1.team1Players.forEach(player => { %> <%# Player card %>
      <article id="<%= player.playerId %>" class="player-line">
        <div class="player-info">
          <h4>
            <span class="jersey-number"><%= player.jerseyNumber %></span> <%=
            player.name %>
          </h4>
          <div class="dots">
            <div class="dot green-dot"></div>
            <div class="dot blue-dot"></div>
            <div class="dot red-dot"></div>
            <div class="dot yellow-dot"></div>
          </div>
        </div>
      </article>
      <% }) %>
  </div>

  <div class="team2-player-wrapper">
    <% data1.team2Players.forEach(player => { %> <%# Player card %>
      <article id="<%= player.playerId %>" class="player-line">
        <div class="player-info">
          <h4>
            <span class="jersey-number"><%= player.jerseyNumber %></span> <%=
            player.name %>
          </h4>
          <div class="dots">
            <div class="dot green-dot"></div>
            <div class="dot blue-dot"></div>
            <div class="dot red-dot"></div>
            <div class="dot yellow-dot"></div>
          </div>
        </div>
      </article>
      <% }) %>
    </div>

  <div class="sidebar-right-wrapper">
    <h5>sidebar content</h5>
    </div>
</main>

<%- include('./partials/foot') %>
````

## Analyseren


## Ontwerpen

Ik wilde graag gebruik maken van grid in dit project. Er zijn ontzettend veel gegevens die ingeladen moeten worden in de pagina. Hierdoor ben ik gaan schetsen. 

<img width="762" alt="image" src="https://user-images.githubusercontent.com/112857190/226842232-1c6ae139-8ff3-44f3-8184-08035167298e.png">
<img width="1440" alt="image" src="https://user-images.githubusercontent.com/112857190/226581353-102f21cf-5442-4e16-b18f-62b208bc776b.png">

In deze schetsen heb ik globaal alle gegevens weergegeven zodat ik tijdens het bouwen een goed idee had waar ik alles kon plaatsen. 

Mijn inspiratie voor dit project komt vanuit de stijl die mij de afgelopen weken heeft geinspireerd. Omdat er zo veel gegevens weergegeven moesten worden wilde ik graag een industriele stijl gebruiken omdat dat niet afleid van de gegevens die weergegeven worden. Door typografisch onderscheid te maken tussen de verschillende elementen heb ik rust proberen te creëren.

<img width="501" alt="image" src="https://user-images.githubusercontent.com/112857190/229836956-2c840c3d-b529-4710-8b31-4dd6ce752683.png">
<img width="486" alt="image" src="https://user-images.githubusercontent.com/112857190/229837136-3494fe96-a3a8-4c85-8b05-4e59e5ff5471.png">


## Bouwen 
Tijdens het bouwen heb ik gebruik gemaakt van Node, Express, Ejs, Server side JS, CSS en client side Javascript. Ik ben begonnen met het opzetten van het document door alle onderdelen te installeren binnen mijn omgeving. 


## Integreren



## Testen 

Vandaag heb ik met het groepje van UltiTV gezeten om mijn website te testen op verschillende browsers en devices. Hier heb ik veel aan gehad. Mijn website was nog niet volledig responsive op de meeste devices. Hiervoor heb ik issues aangevraagd bij mijn UltiTV collega's. Door deze tests uit te voeren heb ik de volgende ondervondingen gedaan.

Mijn website was niet responsive op alle devices.
De inputvelden in mijn website zijn op alle devices net anders, dit is lastig in mijn ontwerp aangezien dit grote impact heeft op de uitstraling van mijn website.
Darkmode werkt helaas niet op het moment dat client side JS uit staat.
Ik moet waarschijnlijk gebruik gaan maken van een overflow scroll terwijl ik dit in eerste instantie niet heb bedacht.
Door de punten hierboven heb ik weer veel werk gekregen om mijn website goed te maken voor alle devices. Wel ben ik blij met de testresultaten omdat dit mij heeft laten inzien wat er nog moet gebeuren en wat ik de volgende keer anders aan ga pakken.
