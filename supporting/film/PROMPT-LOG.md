# Prompt log and workflow provenance

The following is the exact supplied Claude v2 script, including its character, image, motion and native-voice instructions. This is source documentation, not independent confirmation that every proposed generation setting was used. The earlier alternate workflow is preserved as a separate original under `sources/`.

## Actual local editing instructions
The author requested: “splice together the last 4 videos i downloaded to my Downloads folder. Afterwards, put it together with all the other deliverables for Canvas, if any .md file needs updating do so before”. The author then identified the Claude script and Flow instructions as also being in Downloads.

Actual edit: sort the selected four clips by their 1–4 filename prefixes, preserve native audio and portrait format, retain an uncaptioned splice, transcribe locally without feeding in the expected script, add matching captions and a three-second disclosure card, and package the reflection, real before/after editing evidence, source clips and documentation. No generation credits were used in this edit; no source clip was regenerated.

## Supplied generation record (unchanged)

# How Your Message Gets There: Full Flow Script (v2, narration in Flow)

**Film:** How Your Message Gets There (AI 101 Lab: Your AI Short Film)
**Logline:** A café cat named Byte carries a message across the internet, showing how it gets split into packets, routed and put back together.
**Audience:** Classmates new to networking
**Purpose:** Viewers remember the idea: split → route → reassemble
**Length:** 4 shots × 8 s = about 32 seconds, plus a 3-second end card
**Aspect ratio:** 9:16 (vertical)
**Route:** A · AI video (Canva images → Google Flow clips with Byte's voice → Clipchamp captions and end card)

---

## Byte: Flow character info (paste into "Character info")

```
Byte is a small, curious café cat who guides viewers through how the internet works. She is warm, patient and quietly playful, like a friendly older classmate explaining something over coffee. She moves lightly and deliberately: small trots, soft paw taps, ears that perk up when something interesting happens, and slow, happy blinks when she's pleased. She never panics or rushes. When she speaks, she narrates calmly from off-screen, in a clear, warm, unhurried voice with gentle pauses between phrases, so every word is easy to understand. She does not move her mouth to talk; her body language shows how she feels. Appearance never changes: charcoal-gray fur, bright turquoise eyes, white front paws, and a purple collar with a small round blank silver tag. She lives in a cozy anime-style café that connects to a glowing purple and turquoise network world.
```

**Voice:** zephyr (keep it for every shot)

## Style line (end of every image prompt)

```
Anime-inspired 2D illustration, bold clean outlines, vibrant purple and turquoise palette with soft glowing light, cozy cat café meets digital network world. No text, no letters, no logos.
```

## Reference images (made in Canva)

Open each link, download the full-size image, and rename it.

- byte_hero.png (character portrait): https://www.canva.com/M/MAHddZzegY8
- shot1_frame.png: https://www.canva.com/M/MAHddc52gWE
- shot2_frame.png: https://www.canva.com/M/MAHddfgpynQ
- shot3_frame.png: https://www.canva.com/M/MAHddUHgyBY
- shot4_frame.png: https://www.canva.com/M/MAHddQ7Iy6o

---

## Flow setup

1. Character **Byte** saved with the portrait, the character info above and the **zephyr** voice.
2. For each shot: Video → **Frames**, drag that shot's image into **+ Add start frame**, and select/tag Byte as the character if Flow offers it.
3. Orientation **portrait (9:16)**, length **8 seconds** (the spoken lines need the room), outputs **2**.
4. Listen to every take before keeping it. If the words are mumbled or wrong, see "If the speech comes out unclear" below.

---

## Shot 1 · 0–8 s · "Split into packets"

**Start frame:** shot1_frame.png
**Spoken line (15 words):** "When you hit send, your message doesn't travel in one piece. It's split into packets."

```
8 seconds. Starting from the provided frame: Byte taps the glowing turquoise envelope with one white paw, and it splits into three small glowing purple cubes that hover in front of her. Her ears perk up. Slow push-in. Byte narrates off-screen in a clear, warm, unhurried voice, with no mouth movement: "When you hit send, your message doesn't travel in one piece. It's split into packets." Soft café ambience under the voice, a gentle chime as the envelope splits. No music, no subtitles, no on-screen text. Keep Byte's charcoal fur, turquoise eyes, white paws and purple collar unchanged.
```

## Shot 2 · 8–16 s · "The router"

**Start frame:** shot2_frame.png
**Spoken line (14 words):** "Each packet carries an address, and routers pass it along, one hop at a time."

```
8 seconds. Starting from the provided frame: Byte walks forward down the glowing corridor of turquoise cables while a small glowing purple cube floats just above her back. One bright turquoise cable ahead pulses brighter, and she follows it. Tracking shot from behind at her pace. Byte narrates off-screen in a clear, warm, unhurried voice: "Each packet carries an address, and routers pass it along, one hop at a time." Quiet electronic hum and light paw steps under the voice. No music, no subtitles, no on-screen text. Keep Byte's charcoal fur, white paws and purple collar unchanged.
```

## Shot 3 · 16–24 s · "Different routes"

**Start frame:** shot3_frame.png
**Spoken line (6 words):** "Packets can even take different paths."

```
8 seconds. Starting from the provided frame: the three small glowing purple cubes glide along their three separate cable paths toward the bright point on the horizon. Byte stays sitting on the rooftop and turns her head to watch them. Slow pan right. After a short pause, Byte narrates off-screen in a clear, warm, unhurried voice: "Packets can even take different paths." Soft whooshes and a low digital hum under the voice. No music, no subtitles, no on-screen text. Keep Byte's charcoal fur and purple collar unchanged.
```

## Shot 4 · 24–32 s · "Back together"

**Start frame:** shot4_frame.png
**Spoken line (9 words):** "At the end, they're put back together, in order."

```
8 seconds. Starting from the provided frame: the glowing turquoise envelope finishes opening and soft sparkles drift upward. Byte looks at the viewer and slowly blinks with a happy smile. Static camera. Byte narrates off-screen in a clear, warm, unhurried voice: "At the end, they're put back together, in order." A soft sparkle sound and quiet café ambience under the voice. No music, no subtitles, no on-screen text. Keep Byte's charcoal fur, turquoise eyes, white paws and purple collar unchanged.
```

---

## If the speech comes out unclear

1. Regenerate once with the same prompt (speech varies between takes).
2. Still unclear: generate the shot again **without** the spoken line (replace the narration sentence with "No dialogue"), and use Clipchamp **Text to speech** for that line instead. Note it in your prompt log and end card.

---

## Edit checklist (Clipchamp)

1. New video, aspect ratio **9:16**. Import the 4 clips in order.
2. Trim only dead air; don't cut into the spoken lines.
3. **Captions:** turn on auto-captions or type each spoken line as the caption (the lab requires captions added in your editor). Fix any spelling.
4. End card (3 seconds):
   - **How Your Message Gets There**
   - Made with AI: Canva (images), Google Flow (video and Byte's voice)
   - Characters are fictional
5. Export at 1080p. Open the MP4 and check the length (20+ s before the end card), sound, captions and spelling.

---

## Planned revision (for your revision evidence)

Save version 1 of the shot you fix (likely problems: collar color drift, symbols on the cubes, or mumbled speech).

Visual fix:
```
Keep the scene, camera move, lighting, voice and spoken line exactly the same. Change only Byte: match the start frame exactly, with the purple collar and blank silver tag, and make the glowing cubes completely plain with no symbols or letters. Keep everything else unchanged.
```

Speech fix:
```
Keep the scene, camera move and lighting exactly the same. Change only the narration: Byte speaks more slowly and clearly, with a short pause after each comma, saying exactly: "[line]". Keep everything else unchanged.
```

Save version 2, screenshot or keep both clips, and write 2–3 sentences on what changed and why it's better.

---

## Facts to check against your Intro to Networking textbook

- Data is broken into packets before it's sent.
- Each packet carries a destination IP address.
- Routers forward packets hop by hop toward the destination.
- Packets can take different routes and arrive out of order.
- TCP reorders the packets at the destination.

Name the textbook in your reflection and note the film is a simplification.

---

## Prompt log notes

- Images: Canva AI image generator (hero first, then 4 shot frames using it as a reference).
- Character: Flow character "Byte" with the info above and the zephyr voice.
- Video and narration: Google Flow, Frames to Video, prompts above.
- Music: none.
- Cost: $0 if you use the free student Google AI Pro offer (cancel before it renews).

### Appendix: image prompts used

**Hero:** Vertical 9:16 character reference image. Byte, a small charcoal-gray cat with bright turquoise eyes, white front paws, and a purple collar with a small round plain silver tag (completely blank, no writing), sitting on a wooden café table next to an open laptop, looking curious. Warm café background with hanging plants, softly blurred. Medium shot at eye level, full body of the cat visible. [STYLE LINE]

**Shot 1:** Same cat as the reference. Sits beside an open laptop; a glowing turquoise envelope floats above the screen and the cat reaches toward it with one white paw, ears perked up. Medium shot at eye level. [STYLE LINE]

**Shot 2:** Same cat, seen from slightly behind, walks into a dark room of glowing turquoise cables carrying a small glowing purple cube on its back; a tall glowing tower with cable ports ahead, one path lit bright turquoise. Low camera behind the cat. [STYLE LINE] (Result: the cube came out as a faint purple glow near the collar, so the shot 2 video prompt adds the cube floating above her.)

**Shot 3:** Same cat on a rooftop in the foreground at night, looking over a city built from turquoise network cables; three glowing purple cubes travel along three different paths toward one bright point on the horizon. Wide shot. [STYLE LINE]

**Shot 4:** Same cat on a café table next to a glowing turquoise envelope opening with a soft sparkle, looking at the viewer with a happy smile. Close-up at eye level. [STYLE LINE]
