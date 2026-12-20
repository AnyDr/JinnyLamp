# JinnyLamp — light, touch and voice

## December 2025 · Making one button reliable

We began with microphone calibration and I2S audio (ed51efa), then ran the LED matrix alongside the microphone array (529a761). A single touch pad had to distinguish a short tap, a series of taps and a long hold.

### ERR-001 — Losing one edge changed the meaning of a touch

The original interrupt handler queued each change on the TTP223 pin. When the queue filled, a press or release could disappear. A missing release could spoil an entire gesture.

We switched to reading the level every 10 ms and accepting a change only after it stayed steady (03b5f19). A held button now had one timer and could produce one long-press event. The next checkpoints recorded stable clicks and holds (04ad2ca, c03ba90). For this slow human input, regularly checking the level simplified recovery.

## January 2026 · Making the flame and sound work together

### OPT-001 — Tune the tip separately

The fire effect went through several passes. We adjusted how quickly the tip moved, then the colour gradient and the shapes below it (049298c, d64a6a3, ba656df). Saving intermediate versions let us return to a previous look. The final choice was visual.

### DEC-001 — Give soft off an explicit meaning

After the wireless and OTA work, we added sound direction and reworked audio for WakeNet (0159dd2, 8aff693). Turning off the light remotely now had to leave a way to turn it on again. We released the LED driver on soft off and limited the commands handled in that state (eec80d8). This does not establish standby current.

## February 2026 · A voice interaction in stages

We tested the wake word, linked it to a visible response (418c480, c1b90d7), then added a recorded voice pack and ADPCM playback (fedd831). MultiNet integration followed on 10 February (ad53ed8). The checkpoints separate hearing the wake word, responding to it and recognising the command. No measured recognition rate was recovered from those checkpoints.

---

The initial review on 20 December 2026 covers the evidence available so far. Earlier costs and hours remain incomplete.
