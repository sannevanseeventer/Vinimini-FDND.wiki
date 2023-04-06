<h3> Bouwfase 1 </h3>
Omdat ik het opzetten van een nieuw project met Node.js en Express onder de knie wilde krijgen heb ik het project the-web-is-for-everyone geforked en geprobeerd om uit mijn hoofd de omgeving en localhost in te richten. Dit is gelukt en dit principe begrijp ik gelukkig nu. Ik heb code van het vorige project gekopieerd, omdat ik hierin verder ben gegaan.

<h4> Post </h4>
Ik wilde eerst graag het posten onder de knie krijgen, omdat ik er in het begin echt niks van begreep. Ik kreeg elke keer errors en ik begreep gewoon niet wat ik fout deed. Uiteindelijk was het probleem dat ik de verplichte onderdelen niet juist had neergezet in server-side JS en was het belangrijk dat de tijd en datum er correct instond. Cathelijne heeft mij best vaak geholpen om errors uit elkaar te plukken en hierdoor zijn we er samen uitgekomen en werkt het posten.

<br>
<br>

```js
// maakt posten van een notitie nodig naar de /notes pagina
app.post('/newnote', function (request, response) {
  const baseurl = "https://api.vinimini.fdnd.nl/api/v1/"
  const url = `${baseurl}`
  request.body.afgerond = false
  request.body.persoonId = 'clemozv3c3eod0bunahh71sx7'
  request.body.datum = request.body.datum + ':00Z';
  request.body.herinnering = ['2023-01-01T01:01:00Z'];
  console.log(request.body)
  postJson(url + '/notities', request.body).then((data) => {
    console.log(JSON.stringify(data))
    let newNotitie = { ... request.body }

    if (data.success) {
      response.redirect('/notes') 

    } else {
      console.log("Post error")
    }
  })
})
```

<h4> Progressive Enhancement</h4>
Toen het posten werkte heb ik mij gericht op de details van de pagina en het mooi maken naar mijn smaak. Toen dit gelukt was wilde ik mij focussen op de Progressive Enhancement. Ik kwam erachter dat dit eigenlijk best een uitdaging was en dat ik de volgorde toch niet heel handig had gevolgd. Ik plaatste een vraag op een Discord kanaal en ik kreeg van meerdere mensen antwoord over hoe ik dit het beste kon aanpakken. Ik kon beter eerst denken vanuit Progressive Enhancement en wanneer Javascript wel werkt het 'mooie' menu pas zichtbaar maken. Met deze info is het uiteindelijk gelukt om een werkend menu te tonen als JS is disabled.

<br>

Hieronder de oplossing voor het zichtbaar maken van een andere navbar als JS niet werkt. 

<br>

Dit verbergt de 'mooie' navbar:

```css
.header{
display: none;
```
Dit laat de toegankelijke navbar zien wanneer JS het niet doet met de <noscript> tag. 

```js
<!--========== NAV WHEN JS IS DISABLED ==========-->
<noscript>
    <header class="header2" id="header2">
        <div class="header-no-js">

            <a href="/" class="nav-logo"><img class="logo3" src="/img/logo.png" alt="logo"></a>

            <nav class="nav-no-js">
                <ul class="nav3">
                    <li>
                        <a href="/producten" class="nav-link3">Account</a>
                    </li>
                    <li>
                        <a href="/producten" class="nav-link3">Berichten</a>
                    </li>
                    <li>
                        <a href="/producten" class="nav-link3">To do list</a>
                    </li>
                    <li>
                        <a href="/producten" class="nav-link3">Kalender</a>
                    </li>
                    <li>
                        <a href="/notes" class="nav-link3">Notities</a>
                    </li>
                    <li>
                        <a href="/producten" class="nav-link3">Uitloggen</a>
                    </li>
                </ul>
            </nav>

            <div class="user-data">
                <img src="/img/pepijn.png" alt="" class="header__img">
            </div>

        </div>
    </header>
</noscript>
```

Dit laat de 'mooie' navbar zien wanneer er wel JS is:

```js
 /* ======= JS DISABLED ======= */
 document.getElementById("header").style.display = "block"
```

<h4> Comments Node.js (server-side)</h4>

```js

// linkt de pagina 'to do' en haalt informatie op
app.get('/todo', (request, response) => {
  response.render('todo')
})

// linkt de pagina 'notes' en haalt informatie op
app.get('/notes', (request, response) => {
  let orderBy = request.query.orderBy || 'titel' // sorteren op titel
  const baseUrl = "https://api.vinimini.fdnd.nl/api/v1/"
  const pepijnId = "notities?id=clemozv3c3eod0bunahh71sx7"
  const url = `${baseUrl}${pepijnId}`

  fetchJson(url).then((data) => {
    response.render('notes', data)
  })

})

```