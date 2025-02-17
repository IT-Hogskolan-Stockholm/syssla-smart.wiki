# SysslaSmart - Product backlog och tickets

## Product backlog

### **Kärn-PBI:er (User stories & features)**

#### **A. Grundfunktionalitet**
1. **Skapa och hantera sysslor**  
   - "Som användare vill jag kunna lägga till en syssla med titel och beskrivning så att jag kan lägga till hushållssysslor i appen"  
   - "Som användare vill jag kunna ta bort eller redigera en osläppt syssla så att listan hålls uppdaterad och aktuell."  
   - "Som användare vill jag se en lista över alla sysslor som finns att göra så att jag får en överblick över hushållets sysslor"
   - "Som användare vill jag kunna sortera listan på användare eller deadline för att få en bättre översikt vad som behöver göras av vem eller i närtid"

2. **Tilldela sysslor**   
   - "Som användare vill jag kunna tilldela en syssla till en person så att ansvaret är tydligt"  
   - "Som användare vill jag kunna slumpa tilldelning av alla osläppta sysslor så att fördelningen blir rättvis."

#### **B. Påminnelser & deadline**  
1. "Som användare vill jag kunna sätta en deadline för en syssla så att alla vet när den ska vara klar"  
2. "Som användare vill jag få en pushnotis en stund innan deadline så att jag kommer ihåg att utföra min syssla om jag glömt den" 
3. "Som användare vill jag se en markering vid sysslor där deadline passerat för att tydligt kunna se vilka sysslor som inte blivit gjorda"  
4. "Som användare vill jag se en lista över 'försenade' sysslor så att jag kan planera och omfördela sysslor"

#### **C. Status & belöningar**  
5. "Som användare vill jag kunna markera en syssla som 'klar' med en checkruta för att registrera den som färdig"  
6. "Som användare vill jag se en progressbar som visar % klara sysslor denna vecka för att se hur långt jag kommit"  
7. "Som användare vill jag kunna se en historik över vem som gjort vad så att jag kan se att arbetet fördelats rättvist"  
8. "Som användare vill jag kunna skapa en 'belöningspott' (t.ex. '2/5 sysslor klara för pizza') för att motivera mig själv att utföra sysslor"

#### **D. Delning & synk**  
9. "Som användare vill jag ange en hushållskod (t.ex. 'HSH-1234') för att synka sysslor mellan enheter så att hela hushållet kan använda listan"  
10. "Som användare vill jag kunna exportera sysslor till en .ics-fil för att läsa in i Google Calendar/Outlook så att jag alltid kan se i min privata kalender vad som ska göras"

---

## **Tekniska PBI:er (Infrastruktur)**  
1. Sätt upp en GitHub-repo med Projects board och Wiki  
2. Sätt upp en grundläggande Vue-app  
   - Importera Vue Router  
   - Skapa en grundlayout med 2 views: Sysslor och Belöningar
   - Installera Vuetify 
3. Initiera Pinia och mocka en databas  
   - Mockad databas för användare  
   - Mockad databas för sysslor

---

## **Förberedelser**  
- Utveckla **mobile-first**  
- Skapa en **Figma-skiss**  
- Skapa en **Wiki-sida** med backlog.  
- Skapa ett **GitHub Project** med kolumner: *Backlog, To Do, In Progress, (Review?), Done*.

---

## **Sprintplanering och agilt arbete**  
- **Prioriteringsregler:**  
  - Alltid ha minst 5 klarprioriterade PBI:er i backlogen.  
  - Varje PBI ska kunna genomföras på ≤ 2 dagar.
  - Vilket PBI ger mest synligt värde för användaren?
     - _Exempel: "Skapa sysslor" är viktigare än "Exportera till kalender"._
  - Finns tekniska beroenden?
     - _Exempel: Kan inte implementera pushnotiser utan att först ha deadline-funktionalitet._
  - Vilket PBI minskar risken för misslyckande?
     - _Exempel: Testa "dra-och-släpp"-bibliotek tidigt för att se om det fungerar. _
       **!** _2025-02-17: Skrotar idén med drag-and-drop då det inte är idealt på mobila enheter UX-mässigt. _

- **Föreslagna sprintmål:**  
  - **Sprint 1:** Grundläggande funktionalitet: Skapa, redigera, UI och enklare interaktioner.  
  - **Sprint 2:** Deadline-funktionalitet, notifieringar, ta bort sysslor, och tilldelning.  
  - **Sprint 3:** Belöningssystem, hushållskod, kalendersynk, historik.  
  - **Sprint 4:** Feedback, buggfixar och optimeringar.  

- **Dokumentation:**  
  - Använd GitHub Projects "Notes"-funktion för dagliga standups.  
  - Skapa en "Retrospective"-wiki-sida efter varje sprint.

---

## **Exempel på tickets**  

### **Grundläggande funktionalitet**  
- **Skapa en ny syssla** (Formulär med input för syssla + deadline med Vue Datepicker)  
- **Lista sysslor** (Visa alla sysslor med redigera/ta bort-knappar)  
- **Markera syssla som klar** (Checkbox för att markera syssla som klar)  
- **Redigera sysslor** (Redigera-knapp)   
- **Ta bort sysslor** (Swipea vänster via vue3-touch-events)
- **Synka hushåll** (Mocka synkning via hushållskod-input)  
- **Navigationsmeny** (Statisk version, utan funktion)  

### **Fördelning av sysslor**  
- **Tilldela syssla till person** (Klicka på syssla och få upp en modal för att välja användare)  
- **Sortera lista efter deadline/person** (Knappar för sortering)  
- **Slumpa tilldelning av sysslor** (Använd Math.random)  
- **Omfördela sysslor** (Möjlighet att byta ansvarig) 
- **Implementera localStorage** ()  

### **Påminnelser & notifieringar**  
- **Kalender för datumvisning** (Använd vue-cal, skapa ny route: Kalender)  
- **Pushnotis vid deadline** (Toast-komponent för påminnelser)  
- **Lista över överskridna sysslor** (Filtrering av passerade deadlines)  
- **Historik över genomförda sysslor** (Separat historik-array i Pinia)  
- **Exportera kalender-fil** (Mocka .ics-export via knapp)  

### **Gamification & belöningar**  
- **Poängsystem** (Variabel i Pinia för belöningspoäng)  
- **Skapa belöning** (Input för rubrik, beskrivning, bildlänk)  
- **Progress bar** (Visa framsteg för belöning)  
- **Pop-up vid uppnådd belöning** (Animerad notis)  

---

## **Stretch goals**  
- Statistik-sida med mest aktiva användare  
- Inställningar för användare (Skapa ny route: Inställningar)
- Färgteman  
- Snyggare progress bar för belöning, cirkel
- Progress bar för veckans sysslor