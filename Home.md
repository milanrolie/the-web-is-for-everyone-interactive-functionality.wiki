
<img width="762" alt="image" src="https://user-images.githubusercontent.com/112857190/226842232-1c6ae139-8ff3-44f3-8184-08035167298e.png">
<img width="1440" alt="image" src="https://user-images.githubusercontent.com/112857190/226581353-102f21cf-5442-4e16-b18f-62b208bc776b.png">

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

### Analyseren

### Vragen

## Ontwerpen


## Bouwen 

## Integreren


## Testen 
