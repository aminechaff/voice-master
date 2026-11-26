# Voice Master

Une application Windows pour transcrire le micro et le son du PC avec Faster-Whisper. Le traitement audio se fait localement, après téléchargement du modèle.

## Utilisation

Choisir le micro, le son du PC ou les deux, lancer la capture puis récupérer le texte. Les interventions sont ordonnées selon leurs horodatages ; les étiquettes correspondent aux sources audio, pas à une identification des personnes.

## Installation depuis les sources

Windows et Python 3.11 ou 3.12 sont nécessaires.

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
.\.venv\Scripts\python.exe -m voicemaster
```

Le premier chargement du modèle nécessite Internet. La vitesse de transcription dépend du matériel et du modèle choisi.

## Organisation

- `audio.py` : capture et conversion des pistes audio.
- `transcription.py` : intégration de Faster-Whisper.
- `dialogue.py` : ordonnancement et fusion des segments.
- `app.py` : interface Windows.

Les tests couvrent notamment le mixage des pistes et la fusion du texte :

```powershell
.\.venv\Scripts\python.exe -m pytest
```

Cette copie contient les sources et les tests. Le lanceur de mise à jour et les exécutables distribués ne sont pas inclus. Aucun enregistrement personnel n'est fourni.
