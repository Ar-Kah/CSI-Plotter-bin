# Plotter V2
Lataus ohjeet voit katsoa main nimisen branchin README.md tiedostosta. Voit navigoida sinne painamalla V2 lukevaa painiketta vasemmalta yläkulmasta, josta esiintyy valikko, missä lukee main. Paina sitä ja pääset ensimmäisen Plotter ohjelman sivuille. Takaisin V2 tiedoston branchiin pääsee samalla tavalla.
## Käyttöohjeet

Ohjelman käynnistyessä näkyviin tulevat komennot sekä teräs- että komposiittituulettimille prosenttimuodossa.

Ohjelmisto tukee komentojen antamista sekä prosentteina että kilowatteina. Voit määrittää käytettävän yksikön kohdasta "Percentage Settings Config"
valitsemalla "Use percentages" -valinnan. Tämän perusteella ohjelma tietää, käytetäänkö käyrien piirtämiseen prosentti- vai kilowattiarvoja.

### esimerkkikomentoja
#### prosenttit

idle 20% 30sec\
ramp up 30sec\
quench 80% 10sec\
ramp down 20sec\
cooling 65% 30sec\
ramp down 20sec\
idle 20% 30sec

#### kilowatit
idle 50kW 30sec\
ramp up 30sec\
quench 350kW 10sec\
ramp down 20sec\
cooling 150kW 30sec\
ramp down 20sec\
idle 50kW 30sec

## Käyrän piirto

### prosentit

Ennen käyrän piirtämistä ohjelmaan pystyy määrittämään kolme muuttujaa: **maksimitehon**, **minimitehon** ja **maksimitaajuuden**.
Näitä muuttujia käyttäen ohjelma laskee tehon tietylle prosentti lukemalle.

#### Teoreettinen teho lukema

$$P = P_{\min} + P_{\max} \left( \frac{freq}{freq_{\max}} \right)^3$$

missä:
* $P_{\min}$: minimiteho
* $P_{\max}$: maksimiteho
* $freq_{\max}$: maksimitaajuus
* $freq$: käytetty taajuus (prosentteina maksimitaajuudesta)

### Kilowatit

Kun kirjoitetaan komentoja kilowatteina ohjelma käyttää suoraan annettuja lukemia kärien piirtämiseen.
