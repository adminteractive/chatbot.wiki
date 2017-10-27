Card https://github.com/adminteractive/chatbot/projects/1#card-5368318

# Darkside
Toivol on tume pool, mis avaldub kui talle mainida erinevaid võlusõnu. Toivole saab neid sõnu õpetada ning ka seda, mis ta sellistes olukordades vastama peaks.

### Lisa peidetud emotsioon (IN 1-1 CHAT: Owner, Member)
* Trigger: darkside
* BOT: "The first rule of darkside is: you do not talk about darkside"
* BOT: "Millise fraasi peale ma peaksin reageerima?"
* USER: [fraas]
* BOT: Mis ma peaksin ütlema kui keegi mainib [fraas]?
* User: [sisu]
* BOT: "ok ;)"

### Eemalda peidetud emotsioon (IN 1-1 CHAT: Owner, Member)
* Trigger: unusta darkside
* BOT: "Mida ma unustama pean? IF Owner[List of phrases as Thumbnailcards as Horizontal carousel layout with delete buttons] ELSE [List of phrases as Thumbnailcards as Horizontal carousel layout with delete buttons that this user has added]"
* USER: [Valib emotsiooni]
* BOT: "OK, kustutatud {kurb}"

### Näita peidetud emotsiooni
Kui keegi vestluses mainib fraasi siis Bot vastab fraasi sisu ja vestlus jätkub edasi nii nagu script ette näeb.