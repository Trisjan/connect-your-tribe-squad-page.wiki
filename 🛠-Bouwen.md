In de bouwfase zal ik de belangrijke delen van mijn code highlighten en uitleggen.

# EJS
Ik gebruik in mijn code EJS syntax en hiermee kan ik de data uit de API inladen en de partials mee geven in mijn ejs bestand.

![image](https://user-images.githubusercontent.com/74552944/229639743-57ab60e1-4a58-4fd3-9b11-9890211fd72b.png)

## Partial(s)
Met de volgende code laad ik partials in / geef ik ze mee met het ejs bestand. In de partials kan je stukken code zetten waarvan je weet dat dit vaker terug zal komen. Wanneer deze code in een partial staat hoef je hem enkel alleen aan te roepen en mee te geven en zo hoef je maar 1 keer een stuk code te schrijven en kan je deze vaker mee geven met meerdere pagina's.

![image](https://user-images.githubusercontent.com/74552944/229640384-7291a469-0405-4c7b-8b85-b5201d587c1e.png)

![image](https://user-images.githubusercontent.com/74552944/229640396-fa132d52-f52e-4127-9576-f98ad96b038c.png)

## for each loop
In mijn code zit een for each statement. Deze for each loop loopt door de api en geeft "voor elke"/"for each" bestaande member de code die ik in de foreach loop schrijf. Dus dan krijg je voor elke member per squad een kaartje

![image](https://user-images.githubusercontent.com/74552944/229641506-7aa8f599-ea81-46f7-a62b-6acec6b711ca.png)

## if else statements
In mijn code heb ik meerdere if else statements gebruikt. De if else statements dienen hierbij in mijn code als volgt: "Als"/"If" deze data bestaat in de API of als deze ingevuld is, geef dan de data weer die in de API staat. "Anders"/"Else" laat dan dit zien.

![image](https://user-images.githubusercontent.com/74552944/229642102-3e71d4bd-2d26-403e-90e6-611c70f49d0c.png)

![image](https://user-images.githubusercontent.com/74552944/229642123-724ccaf8-b551-4931-b76a-15437a22468a.png)

## Filter
In mijn code heb ik een filter functie aangemaakt. De filter functie is een mix van server-side en client-side code.

### HTML/EJS
Ik heb een unordered list met a tags met een href die een bepaalde url meegeeft die verteld wanneer er gefilterd moet worden op naam of achternaam.

![image](https://user-images.githubusercontent.com/74552944/229642216-92740d9f-0645-4bc7-8401-51dc78dda83d.png)

### Server-side JS
Wanneer de server een request krijgt van de client-side code en ziet dat dit gaat om 

![image](https://user-images.githubusercontent.com/74552944/229643266-839cf213-77d5-4efd-8f6b-41454d383481.png)
