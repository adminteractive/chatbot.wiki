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
* BOT: Äge :) 
* BOT: Tänud! {vaimustuses}

### Näita emotsiooni (IN CHANNEL: Owner, Member)
* Trigger: @toivo on {emotsioonigrupp}
* BOT: IF emotiongroup exist [random emotion from user callout {emotsioonigrupp}] ELSE "Olen vist emotsioonitu kivi ja ei tea, mis see tähendab :("

### Kustuta emotsioon (IN 1-1 CHAT: Owner)
* Trigger: "Kustuta emotsioon"
* BOT: "Millist ma jälle kustutama pean? [List of emotions as Thumbnailcards as Horizontal carousel layout with delete buttons]"
* USER: [Valib emotsiooni]
* BOT: "OK, kustutatud {kurb}"

### Lisa emotsioon
Kõikide Toivo vestluste node-des asendame {emotsioonigrupp} suvalise emotsiooniga sealt emotsioonigrupi seest