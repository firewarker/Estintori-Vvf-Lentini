# 🧯 VVF Lentini - Gestione Estintori

Sistema intelligente per la gestione degli estintori con controllo automatico delle scadenze per il Distaccamento VVF di Lentini.

## 🚀 Caratteristiche Principali

- ✅ **Gestione Completa Estintori**: CO2 e Polvere
- 🔔 **Alert Scadenze Automatici**: Badge rosso/giallo lampeggianti
- 📅 **Scadenzario Intelligente**: Lista ordinata con indicatori colorati
- 📤 **Invio Manutenzione**: Traccia invii in revisione con turni (A/B/C/D)
- 📥 **Carico Manutenzione**: Aggiorna automaticamente data scadenza
- 📋 **Storico Movimenti**: Cronologia completa di tutte le operazioni
- ☁️ **Sincronizzazione Cloud**: Firebase Realtime Database
- 📱 **PWA**: Installabile come app nativa su smartphone
- 🌐 **Multi-dispositivo**: Sincronizzazione automatica tra dispositivi
- 💾 **Offline-first**: Funziona anche senza connessione

## 🎯 Funzionalità Alert Scadenze

### Badge sulla Navbar:
- 🔴 **Rosso lampeggiante**: Estintori SCADUTI
- 🟡 **Giallo**: Estintori IN SCADENZA (entro 30 giorni)
- ⚪ **Nessun badge**: Tutto OK

### Stati Estintori:
- 🔴 **SCADUTO**: Oltre la data di scadenza (animazione lampeggiante)
- 🟡 **IN SCADENZA**: Mancano 30 giorni o meno
- 🟢 **OK**: Oltre 30 giorni dalla scadenza

## 📊 Dashboard

### Caricamento Estintori
- Tipo: CO2 / Polvere
- Matricola univoca
- Capacità (kg)
- Data scadenza
- Ubicazione/Mezzo

### Statistiche in Tempo Reale
- Totale CO2
- Totale Polvere
- Numero scaduti
- Numero in scadenza

## 🔄 Gestione Manutenzioni

### Invio Revisione
1. Seleziona turno responsabile (A/B/C/D)
2. Seleziona estintore
3. Registra invio
4. Movimento salvato nello storico

### Rientro Revisione
1. Seleziona turno responsabile
2. Seleziona estintore
3. **Inserisci nuova data scadenza**
4. Sistema aggiorna automaticamente la scadenza
5. Movimento salvato nello storico

## 🎨 Design

- **Tema**: Dark con palette fuoco (rosso, arancio, giallo)
- **Font**: Bebas Neue (titoli) + Mukta (corpo)
- **Effetti**: Animazioni fiamma, glow su badge, pulse su scaduti
- **Completamente distintivo**: Diverso dalle app bombole e bar

## 📱 Installazione

### Accesso Web
Visita: [https://TUO-USERNAME.github.io/vvf-estintori/](https://TUO-USERNAME.github.io/vvf-estintori/)

### Installazione Smartphone
**iPhone/iPad:**
1. Apri in Safari
2. Condividi → Aggiungi a Home

**Android:**
1. Apri in Chrome
2. Menu → Aggiungi a schermata Home

L'icona 🧯 EST apparirà sulla home!

## 🛠️ Setup Tecnico

### Firebase
Database già configurato:
```
https://estintori-vvf-lentini-default-rtdb.europe-west1.firebasedatabase.app/
```

### Regole Database
```json
{
  "rules": {
    ".read": true,
    ".write": true
  }
}
```

### File per GitHub Pages
- `index.html` (app principale)
- `manifest.json` (configurazione PWA)
- `icon-192.png` (icona piccola)
- `icon-512.png` (icona grande)

## 📖 Documentazione

Consulta [INSTALLAZIONE-ESTINTORI.md](INSTALLAZIONE-ESTINTORI.md) per:
- Setup passo-passo
- Configurazione Firebase
- Guida utilizzo
- Risoluzione problemi

## 🔧 Tecnologie

- HTML5 + CSS3 + JavaScript Vanilla
- Firebase Realtime Database
- PWA (Progressive Web App)
- Responsive Design
- Google Fonts (Bebas Neue, Mukta)

## 💡 Esempio Utilizzo

```javascript
// 1. Carica estintore
Tipo: CO2
Matricola: EST-001
Capacità: 6 kg
Scadenza: 2025-12-31
Ubicazione: APS 001

// 2. Sistema calcola automaticamente:
// - Giorni alla scadenza
// - Stato (OK/IN SCADENZA/SCADUTO)
// - Aggiorna badge alert

// 3. Invio in manutenzione
Turno: A
Estintore: EST-001
→ Registrato nello storico

// 4. Rientro da manutenzione
Turno: A
Estintore: EST-001
Nuova scadenza: 2026-12-31
→ Scadenza aggiornata automaticamente
→ Badge alert aggiornato
```

## 🔒 Sicurezza

Per ambiente di produzione:
1. Implementa autenticazione Firebase
2. Restringe regole database
3. Limita accesso solo a personale autorizzato

## 📄 Licenza

Uso interno VVF Lentini

## 👨‍🚒 Supporto

Per assistenza tecnica: contattare il team IT del distaccamento

---

🧯 Sviluppato per il Corpo Nazionale dei Vigili del Fuoco - Distaccamento di Lentini

**Mantieni sempre sotto controllo le scadenze dei tuoi estintori!** 🔥
