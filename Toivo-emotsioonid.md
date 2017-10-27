Card https://github.com/adminteractive/chatbot/projects/1#card-5366008

Toivo, nagu me kõik, on emotsionaalne aga ei oska seda ise väljendada. Me saame teda selles aidata!

Toivo emotsioonigrupid:
* rõõmus
* kurb
* üllatunud
* vastumeelne
* vihane
* hirmul
* vaimustuses
* rahulolematu
* murelik

### Õpeta emotsioone (IN 1-1 CHAT: Owner, Member)
* Trigger: Õpi ennast väljendama
* BOT: "Millist emotsiooni sa tahad mulle õpetada? [List of emotiongroups as Thumbnailcards as Horizontal carousel layout with Select buttons]
* USER: [Valib emotsioonigrupi]
* BOT: Mis ma peaksin ütlema kui olen [user selected emotiongroup]?
* USER: [sisestab emotsiooni]
* BOT: Äge
* BOT: Tänud! {vaimustuses}

Proto https://xd.adobe.com/view/6dd67a13-9b6a-44af-bb42-393ec441ea5a/screen/6380b853-6859-498f-ab3c-653d9679588b/-peta-emotsioone

### Näita emotsiooni (IN CHANNEL: Owner, Member)
* Trigger: @toivo on {emotsioonigrupp}
* BOT: IF emotiongroup exist [random emotion from user callout {emotsioonigrupp}] ELSE "Olen vist emotsioonitu kivi ja ei tea, mis see tähendab :("

Proto https://xd.adobe.com/view/6dd67a13-9b6a-44af-bb42-393ec441ea5a/screen/330a0ab4-d812-4823-b180-ab8b6ff092e8/N-ita-emotsiooni

### Kustuta emotsioon (IN 1-1 CHAT: Owner)
* Trigger: "Kustuta emotsioon"
* BOT: "Millist ma jälle kustutama pean? [List of emotions as Thumbnailcards as Horizontal carousel layout with delete buttons]"
* USER: [Valib emotsiooni]
* BOT: "OK, kustutatud {kurb}"

Proto: https://xd.adobe.com/view/6dd67a13-9b6a-44af-bb42-393ec441ea5a/screen/36baf5fd-12e4-454a-a80a-b2a0f4bc77c3/Kustuta-emotsioon

### Lisa emotsioon
Kõikide Toivo vestluste node-des asendame {emotsioonigrupp} suvalise emotsiooniga sealt emotsioonigrupi seest