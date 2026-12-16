<h1 align="center">TypeToTalk</h1>

<p align="center"><b>Type it, pick a feeling, and your iPhone says it.</b></p>

<p align="center">Created by <a href="https://medusalabs.us"><b>Medusa Labs L.L.C.</b></a></p>

<p align="center">
  <img alt="platform" src="https://img.shields.io/badge/platform-iOS%2017%2B-000000">
  <img alt="language" src="https://img.shields.io/badge/language-Swift-F05138">
  <img alt="interface" src="https://img.shields.io/badge/interface-SwiftUI-635BFF">
  <img alt="languages" src="https://img.shields.io/badge/English%20%2F%20Espa%C3%B1ol-4CCC93">
</p>

> **Status:** in private beta testing. Not yet on the App Store.

---

## Demo

<p align="center">
  <img src="media/typetotalk-demo.gif" width="258" alt="Typing a sentence, picking the Excited feeling and tapping Speak">
</p>

<p align="center"><a href="https://www.linkedin.com/feed/update/urn:li:activity:7539070014109409281/"><b>▶ Watch the full 55-second demo, with sound, on LinkedIn</b></a></p>

---

## The problem

Many people cannot rely on their own speech, some always and some only on hard days. A lot of communication apps are large, costly or slow to learn, and the voice often sounds flat. "I got the job!" and "I'm hurt" should not sound the same.

TypeToTalk is deliberately small: a text box, a Speak button and a row of feelings.

---

## The app

| | | |
|:--:|:--:|:--:|
| <img src="screenshots/feelings.png" width="230" alt="A typed sentence with the Excited feeling selected"> | <img src="screenshots/favorites.png" width="230" alt="Favorite and recent phrases"> | <img src="screenshots/voices.png" width="230" alt="List of voices in Settings"> |
| **Say it with feeling**: ten to choose from | **One tap**: favorites and recent phrases | **Find your voice**: nearly 30, across genders, ages and accents |

Also:

- English and Spanish.
- Light and dark, portrait and landscape.
- AI voices are for adults 18 and over, based on the user's own answer. Everyone else hears the iPhone's voice.

---

## The hard constraint: it has to speak, even offline

Expressive voices need a network connection. A communication app cannot go silent because the signal dropped.

- If the expressive voice cannot speak, the iPhone's own voice says the phrase, and a short note explains why. Feelings are hidden when the iPhone voice is selected, because it cannot express them.
- Audio for recently used phrases is kept on the phone, so repeating one is instant and works offline.

---

## Architecture

```mermaid
flowchart LR
    subgraph P["iPhone"]
        UI[Screens]
        SC[Speech controller]
        AC[Saved audio]
        LV[iPhone voice]
    end
    subgraph C["Cloud"]
        S[Voice server]
        V[Speech provider]
    end
    UI --> SC
    SC --> AC
    SC --> LV
    SC --> S
    S --> V

    style P fill:#4CCC9322,stroke:#4CCC93
    style C fill:#635BFF22,stroke:#635BFF
```

| Part | Job |
|---|---|
| Screens | Typing, feelings, favorites, recents, settings |
| Speech controller | Chooses the voice, plays one thing at a time, handles failures |
| Saved audio | Replays recent phrases without a new request |
| iPhone voice | The fallback that works with no connection |
| Voice server | Keeps service credentials off the device and limits use |
| Speech provider | Turns text into expressive speech |

### Decisions

- **No service keys in the app.** Anything shipped inside an app can be extracted, so the phone talks only to our own server.
- **A voice over silence.** When something fails, the phrase is still spoken.
- **Deleting a phrase deletes its audio,** unless it is still in your other list.

---

## Privacy

Favorites and recent phrases are stored on the phone and in its backups. With an AI voice, each phrase is sent through our server to a speech provider, which may keep a copy. Our server does not save phrase text.

---

## About

Built by [Medusa Labs L.L.C.](https://medusalabs.us) The source for TypeToTalk is private.

Copyright 2026 Medusa Labs L.L.C. All rights reserved.
