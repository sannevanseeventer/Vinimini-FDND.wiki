<h3> Bouwfase 1 </h3>
Ik was iets te snel begonnen met bouwen en had een eigen map aangemaakt op mijn laptop om eerst zelf even te oefenen met het installeren van Node en Express. Omdat ik niet meer goed wist hoe dit nou moest kreeg ik het in de eerste instantie niet voor elkaar om het mapje node_modules te installeren. Uiteindelijk kregen wij woensdag hier een duidelijke uitleg over en is het uiteindelijk gelukt om het te installeren. Ik was gewoon iets te snel begonnen. Hierdoor had ik wel al de basis van de navigatiebalk gemaakt met CSS en JS en dit scheelde mij later werk.

Ik heb uiteindelijk server-side-rendering geforkt en in deze nieuwe map npm init en npm install uitgevoerd. Het is gelukt om met het voorbeeld de database van Vini Mini te linken in index.js.

<h4> Code JS van de navigatie (client-side):</h4>

```js

/*===== MENU SHOW =====*/
if(navToggle){
    navToggle.addEventListener('click', () =>{
        navMenu.classList.add('show-menu')
    })
}

/*===== MENU HIDE =====*/
if(navClose){
    navClose.addEventListener('click', () =>{
        navMenu.classList.remove('show-menu')
    })
}
```

<br>

<h4> Code productpagina</h4>

Ik kreeg steeds een error in de terminal waardoor de plaatjes niet zichtbaar werden in mijn design. Ik begreep hier niks van en had echt alles al geprobeerd. Uiteindelijk hebben studenten uit het tweede leerjaar mij hierbij kunnen helpen, ondanks dat dit voor hun ook een hersenkraker bleek. Omdat de in de database bij sommige producten geen URL naar een plaatje was ingevoerd, kreeg ik bij alle plaatje een null melding door.
Door onderstaande code is dit nu uiteindelijk opgelost: 

```html
                    <!-- dit zorgt ervoor dat je plaatjes uit de database krijgt, ook als er geen plaatje is ingevoerd -->
                        <% if(product.plaatjes.length) { %>
                            <a href="/detail/?detailSlug=<%= product.slug %>"><img src="<%= product.plaatjes[0].url %>"
                                    alt="plaatje" class="plaat" /></a>
                            <!-- Als er bij een product geen url naar een plaatje is, laat dan deze placeholder image zien-->
                            <% }else{ %>
                                <img src="/img/placeholder.png" alt="Placeholder pinda" class="plaat" />
                                <% } %>

                                    <div class="product-data">
                                        <h3 class="product-name">
                                            <!-- laat de product titel zien op de pagina-->
                                            <%= product.titel %>
                                        </h3>
                                        <span class="product-price">
                                            <!-- laat de prijs zien op de pagina-->
                                            € <%= product.prijs %>
                                        </span>
                                    </div>
```

<br>

<h4> Error Detailpagina </h4>
Het is mij uiteindelijk niet gelukt om te linken naar een bepaald product. Bij navragen bleek dit waarschijnlijk een probleem te zijn in de database, omdat deze niet bestond. Er was een ingewikkelde manier om het alsnog voor elkaar te krijgen, maar dit is mij helaas niet gelukt. Onderstaand de error die nog opgelost moet worden in de volgende print:
<br>
<br>

<img width="1023" alt="Schermafbeelding 2023-03-16 om 21 37 56" src="https://user-images.githubusercontent.com/112857444/225747523-f3e7bf0c-7053-4ef5-9cf1-e9dd328aa0d8.png">


<br>

<h4> Comments Node.js (server-side)</h4>

```js

// Overzichtspagina
app.get('/producten', (request, response) => {
    let orderBy = request.query.orderBy || 'titel' // sorteren op titel
    let productenUrl = url + '/producten' + '?orderBy=' + orderBy + '&direction=ASC' // 'mij-eerste-ei' als eerste tonen ipv 'pinda-presentje'
    
    fetchJson(productenUrl).then((data) => {
      response.render('producten', data)
    })
  })

  // Detail pagina -> nog niet gelukt om te laten zien
app.get('/detail', (request, response) => {
  let slug = request.query.detailSlug || 'titel'
  let detailUrl = url + '/producten/' + slug
  fetchJson(detailUrl).then((data) => {
    // console.log(data)
    response.render('detail', data)
  })
})
```