# Windows-komentotulkki
Windows- järjestelmässä voidan suorittaa käyttöjärjestelmän komentoja komentotulkin avulla. Komennot muistuttavat pitäkälti vanhoja **DOS**käyttöjärjestelmän (Disk operating System) komentoja. Tästä syystä puhutaan usein DOS-komennoista.

# PowerShell-tulkki
Nykyisin Windows-käyttöjärjestelmän mukana tulee oma ohjelmointikileli, jonka on tarkoitus korvata vanhempi komentotulkki, josta puuttavat kunnolliset ohjelmarakenteet. kuten silmukat. PowerShell on tarkoitettu komentojen suorittamisen automatosointiin ja siinä voi halutessaan käyttää varsinaisten. PowerShell-komentojen sijaan tutumpia DOS- tai Linux-komentoja.
#
| CMD/DOS | PowerShell | DOS | Linux | Tarkoitus |
|---|---|---|---|---|
| md | mkdir | mkdir | Luo uuden hakemiston esim. `md libraries`
| cd | Set-Location | cd | Vaihteaa hakemistoa, esim. `cd C:\User\Adm` `.` on nykyinen hakemisto, `..` ylemmän tasoon hakemisto.
| rd | Remove-Item | rmdir | Poisraa hakemiston, esim. `rd huuhaa`
dir | Get-Childitem | ls | Näyttää hakemiston sisällön, esim `dir C\User\Adm\Pictures`
Type | Get- Content | cat | Tuolostaa tekstitiedostojen sisällön, esim `type requirements.txt`
copy | Copy-Item | cp | Kopioi tiedoston toiseen hakemistoon, esim. `Copy requirements.txt C:\Varmistukset\requirements.old`
del | Remove-Item | rm | Poistaa tiedoston , esim. `del requirements.txt`

Tarkempia ohjeita PowerShell-skri

> :Warning: Samasta PowerShell komentosovelmasta (Commandlet) saattaa olla useita aliaksia.
Esimerkiksi Remove-Item poistaa sekä hakemistoja että tiedostoja. Siksi siihen on tehty aliakset sekä tiedoston että hakemiston poistamista varten. Alekupueräisessä DOS-käyttöjärjestelmässä tarvittiin erilliset komennot ja tiedoston kansio poistamiseen.

| :bulb: PowerShell mandollistaa myös CMD-komentojen ja ohjelmien suoittamisen `&`-merkin avulla, esim. `&Exell`tai `&Exell.exe`käynnistää Exell-sovelluksen.

## ohjelmerkit
Komentotulkissa, PowerShell-skripteissä ja Linux-terminaalissa käytetään ohjausmerkkejä. Ne ilmenevät seuraavasta taukoset.
| Symboli | Suomi | Englanti | Käyttötarkoitus |
|---|---|---|---|
&#124; | Pukki(tus) | Pipe(line) |Komennon tulosten ohjaaminen seuraavalle komennolle 
`>`  | uudelleen ohjaus | redirect | komennon tulosten ohjaaminen tiedostoon
`<`  | tiedoston luku | read | komennon syötteen lukeminen tiedostosta (ei btoimi kaikkein komentojen yhtehdessä)
`.`  | nykyinen hakemisto | current directory | vittattaan siihen hakemistoon. jossa olln. Tarvitaan esim. `.ps1`-tiedostojen ajamisen, esim. `Activate.ps1`
`..` | isäntähakemisto |parent directory | kättataan siirryttäessä ylemmän tas hakmeistoon `cd ..`
`~`| kotihakemisto | home directory | Windows: käyttäjän profiilipolku, Linux käyttäjän  Home-kansio
`$`  | dollari | dollat | muuttujan tunniste, esim. | `$FileName` 
`&` | et- merkki | and sing | ulkoisten ohjelmien suoritus, esim. `& Notepad.exe`
`/` | kauttaviiva | alash | hakemistoerotin Linux ja html-ohjemointi, DOS-komentojen valitsimet
`\´ | kenoviiva | backslash | Hakemistoeroitin Windows
`|` | Putki(tus) | Pip(line) | komennon tuosten ohjaaminen seuraavalle komennolle `>