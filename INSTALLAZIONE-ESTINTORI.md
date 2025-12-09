# 🧯 VVF ESTINTORI - INSTALLAZIONE RAPIDA
## Gestione Estintori con Controllo Scadenze

---

## ✅ FIREBASE GIÀ CONFIGURATO!

Il database Firebase è già configurato nell'app:
```
https://estintori-vvf-lentini-default-rtdb.europe-west1.firebasedatabase.app/
```

**IMPORTANTE**: Verifica le regole del database Firebase!

1. Vai su https://console.firebase.google.com/
2. Apri il progetto `estintori-vvf-lentini`
3. Vai su "Realtime Database" → Tab "Regole"
4. Assicurati che le regole siano così:

```json
{
  "rules": {
    ".read": true,
    ".write": true
  }
}
```

5. Clicca "Pubblica"

---

## 🎯 FUNZIONALITÀ PRINCIPALI

### 🧯 Dashboard Caricamento
- Aggiungi estintori (CO2 / Polvere)
- Matricola, capacità, scadenza, ubicazione
- Modifica ed elimina estintori

### 🔔 Alert Scadenze Automatici
- **Badge rosso lampeggiante** = Estintori scaduti
- **Badge giallo** = In scadenza (entro 30 giorni)
- Visibili sulla tab "Scadenzario"

### 📅 Scadenzario Intelligente
- Lista ordinata per data di scadenza
- Filtri per tipo (CO2/Polvere)
- Indicatori colorati stato:
  - 🔴 SCADUTO (lampeggiante)
  - 🟡 IN SCADENZA (entro 30 gg)
  - 🟢 OK (oltre 30 gg)

### 📤 Invio Manutenzione
- Registra invio in revisione
- Seleziona turno (A/B/C/D)
- Traccia estintore inviato

### 📥 Carico Manutenzione
- Registra rientro da revisione
- **Aggiorna automaticamente data scadenza**
- Associa turno responsabile

### 📋 Storico Movimenti
- Cronologia completa invii/carichi
- Filtri per turno e tipo estintore
- Tracciabilità totale

---

## 📦 FILE DA CARICARE SU GITHUB

1. **index.html** ⚡ (Firebase già configurato!)
2. **manifest.json**
3. **icon-192.png** (tema fuoco rosso/arancio)
4. **icon-512.png**

---

## 🚀 3 PASSI PER L'INSTALLAZIONE

### **PASSO 1: Crea Repository GitHub**
1. Vai su https://github.com
2. Crea nuovo repository: `vvf-estintori`
3. Carica i 4 file sopra elencati

### **PASSO 2: Attiva GitHub Pages**
1. Nel repository → Settings → Pages
2. Source → Seleziona "main"
3. Clicca Save
4. Aspetta 2-3 minuti

### **PASSO 3: Usa l'App!**
Apri: `https://TUO-USERNAME.github.io/vvf-estintori/`

---

## 📱 INSTALLAZIONE SU SMARTPHONE

### iPhone/iPad:
1. Apri in **Safari**
2. Tocca Condividi 📤
3. "Aggiungi a Home"
4. Conferma

### Android:
1. Apri in **Chrome**
2. Menu ⋮
3. "Aggiungi a schermata Home"
4. Conferma

**Icona:** 🧯 EST su sfondo rosso-arancio fuoco

---

## 🎨 DESIGN DISTINTIVO

✅ **Palette Fuoco**: Rosso, arancio, giallo
✅ **Font**: Bebas Neue (titoli) + Mukta (corpo)
✅ **Tema**: Dark con effetti fiamma animati
✅ **Badge Scadenze**: Lampeggianti con glow
✅ **Completamente diverso** da bombole (blu) e bar (rosso classico)

---

## 💡 ESEMPIO D'USO

### 1. Carica gli Estintori
Dashboard → Compila form:
- Tipo: CO2 o Polvere
- Matricola: EST-001
- Capacità: 6 kg
- Scadenza: 2025-12-31
- Ubicazione: APS 001

### 2. Monitora le Scadenze
- Vai su "Scadenzario"
- Vedi badge rosso se ci sono scaduti
- Lista ordinata per scadenza

### 3. Invia in Manutenzione
- Tab "Invio"
- Seleziona turno (A/B/C/D)
- Seleziona estintore
- Registra invio

### 4. Registra Rientro
- Tab "Carico"
- Seleziona estintore
- **Inserisci NUOVA data scadenza**
- La scadenza viene aggiornata automaticamente!

### 5. Controlla lo Storico
- Tab "Storico"
- Vedi tutti i movimenti con data/ora/turno

---

## 🔔 FUNZIONALITÀ ALERT

### Badge Scadenze sulla Tab
- Se ci sono estintori **SCADUTI**: badge **ROSSO** lampeggiante con numero
- Se ci sono estintori **IN SCADENZA**: badge **GIALLO** con numero
- Se tutto OK: nessun badge

Il badge è sempre visibile nella barra di navigazione per un controllo immediato!

---

## ☁️ SINCRONIZZAZIONE

- **Automatica ogni 5 secondi**
- Multi-dispositivo: tutti vedono gli stessi dati
- Funziona **offline**: sincronizza quando torna la connessione
- Backup locale + cloud Firebase

---

## 📊 DIFFERENZE CON LE ALTRE APP

### vs Bombole/Maschere:
- ❌ NO giacenze previste/reali
- ✅ SI controllo scadenze con alert
- ✅ SI aggiornamento scadenza al rientro
- 🎨 Tema rosso/arancio vs blu/ciano

### vs Bar:
- ❌ NO vendite/crediti
- ✅ SI movimenti manutenzione
- ✅ SI tracciamento estintori
- 🎨 Tema fuoco vs rosso classico

---

## ⚠️ RISOLUZIONE PROBLEMI

### App non si connette
- Verifica regole Firebase (lettura/scrittura aperte)
- Controlla URL in index.html
- Ricarica la pagina

### Badge scadenze non appare
- Controlla se ci sono estintori scaduti/in scadenza
- Badge appare solo se necessario
- Ricarica per aggiornare

### Date scadenze sbagliate
- Formato corretto: AAAA-MM-GG
- Usa il selettore data nel form
- Controlla fuso orario browser

---

## 🎯 CHECKLIST FINALE

✅ Firebase configurato con regole aperte
✅ File caricati su GitHub (index.html, manifest.json, 2 icone)
✅ GitHub Pages attivato
✅ App accessibile via URL
✅ Installata su smartphone
✅ Primo estintore caricato per test
✅ Verificato funzionamento alert scadenze

---

## 🎊 PRONTO!

La tua app VVF Estintori è operativa!

✅ Controllo scadenze automatico
✅ Badge alert visibili
✅ Gestione manutenzioni con turni
✅ Storico completo movimenti
✅ Sincronizzazione cloud
✅ Installabile su qualsiasi dispositivo

**Buon lavoro! 🧯🔥**

---

📧 Per supporto: verifica Firebase e GitHub Pages prima!
