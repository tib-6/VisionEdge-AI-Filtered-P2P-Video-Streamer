# VisionEdge — Personne 1 : Client WebRTC (Frontend)

## Fichiers
```
index.html     ← Tout le client (HTML + CSS + JS en un seul fichier)
README.md      ← Ce fichier
```

## Ce que ce client fait

| Fonctionnalité | Détail |
|---|---|
| **Capture webcam** | `getUserMedia` 1280×720 @ 30fps |
| **RTCPeerConnection** | STUN Google, ICE gathering automatique |
| **Signaling HTTP** | POST `offer` → reçoit `answer` du serveur Python |
| **DataChannel** | Canal `control` pour envoyer les préférences des modules AI |
| **Flux retour** | Affichage du flux vidéo traité par le serveur AI |
| **Stats live** | FPS, Bitrate, Latence RTT, Paquets perdus via `getStats()` |
| **Codec** | Préférence VP8 (compatible `aiortc` Python) |
| **SDP manuel** | Fallback debug : coller le SDP Answer à la main |

## Lancer le client

Ouvrez simplement `index.html` dans un navigateur moderne **via un serveur local** (requis pour getUserMedia) :

```bash
# Option 1 — Python
python3 -m http.server 3000
# → http://localhost:3000

# Option 2 — Node
npx serve .
# → http://localhost:3000
```

> ⚠️ `getUserMedia` ne fonctionne pas sur `file://`. Il faut `localhost` ou HTTPS.

## Interface avec le serveur Python (Personne 2)

Le client envoie une requête POST à l'URL configurée (par défaut `http://localhost:8080/offer`) :

```json
// Corps de la requête (POST /offer)
{
  "sdp":  "v=0\r\n...",
  "type": "offer",
  "modules": {
    "privacy":   true,
    "gesture":   true,
    "bandwidth": true
  }
}
```

```json
// Réponse attendue du serveur
{
  "sdp":  "v=0\r\n...",
  "type": "answer"
}
```

## Interface avec Personne 5 (Bandwidth Optimizer)

Les stats WebRTC sont exposées globalement pour que le module d'optimisation puisse les lire :

```js
window.__visionEdgeStats = {
  fps:     "28",
  bitrate: "1250 kbps",
  latency: "42 ms",
  packets: "0",
};
```

## Toggles des modules AI

Les trois modules (Privacy Masking, Gesture Streamer, Bandwidth Optimizer) sont activables/désactivables via des toggles dans l'interface. Les préférences sont envoyées au serveur via le **DataChannel** à chaque changement :

```json
{
  "type":      "module_prefs",
  "privacy":   true,
  "gesture":   false,
  "bandwidth": true
}
```

## CORS côté serveur (Personne 2)

Le serveur Python doit autoriser les requêtes cross-origin :

```python
# Dans aiortc / aiohttp
headers = {
    'Access-Control-Allow-Origin': '*',
    'Access-Control-Allow-Headers': 'Content-Type',
}
```
