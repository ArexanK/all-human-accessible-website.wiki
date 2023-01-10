# 🖇 Analyseren
De feedback die ik kreeg van de opdrachtgever was om mijn website toegankelijk te maken. Ik heb besloten om helemaal opnieuw te beginnen met een mobile first-aanpak. Deze sprint staat in het teken van het toepassen van toegankelijkheid. 



# ⭐️ Ontwerpen
Ik heb een aantal kleine aanpassingen aan het ontwerp gemaakt. Ik heb carousel weggehaald omdat het niet toegankelijk was voor screenreaders, vervolgens heb ik een slider gebruikt wat ik ook niet goed ging bij het gebruik van een tab-order. Ik heb nu een 3 box containers gebruikt met buttons in, op dit moment ben ik bezig om vragenlijst verder af te maken en het ook toegankelijk te maken met buttons en veen progressbar voor screenreaders.

# 🛠 Bouwen

Bij het bouwen van container boxen heb ik bij alle images een alt text toegevoegd voor de screenreaders. 



```
 <div class="container">
        <div class="box">
          <img src="images/les foto.jpeg" alt="cursussen">
          <a href="https://www.oba.nl/cursus.html"><button>Cursus nepnieuws </button></a>
        </div>
        <div class="box">
          <img src="images/budget.jpeg" alt="Budgetteren">
          <a href="https://www.oba.nl/OBA-helpt/hulp-bij-geldzaken.html"><button>Budgetteren</button></a>
        </div>
        <div class="box">
          <img src="images/studio.jpeg" alt="Oba studio">
          <a href="https://www.youtube.com/playlist?list=PL34JxPnBsdqRHFB0CxVViH8JVOUMX1YPY"><button>Oba studio</button></a>
        </div>
      </div>
```
# 🔎 Integreren

De site staat online op Github en kan worden bekeken. (https://arexank.github.io/all-human-accessible-website/)

# ✏️ Testen

### Automatische test van kleurcontrast, toegankelijkheid en tab- order.

Ik heb een automatisch test gedaan via Lightroom voor toegankelijkheid en kleurcontrast. Voor toegankelijkheid heb ik 96% gescoord, ik moet de buttons kleuren aanpassen omdat licht grijs met witte letters niet leesbaar is voor gebruikers.  

<img width="1434" alt="Screenshot 2023-01-10 at 09 46 05" src="https://user-images.githubusercontent.com/94745953/211507395-3017967f-34d9-4d82-a750-d117eaa8fad4.png">

Tab-order:


