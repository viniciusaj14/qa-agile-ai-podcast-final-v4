# 🎙️ Guia — Edição do Podcast no Audacity (QA + Ágil + IA)

Passo a passo para refinar seu episódio e manter padrão de qualidade.

## Etapas
1. **Importe** a locução/áudio.
2. **Reduza ruído** (Noise Reduction: 8 dB / 6 / 3).
3. **Normalize** a -1.0 dB (remover DC).
4. **Compressão leve** (threshold -18 dB, ratio 2:1, attack 0.2s, release 1s, make-up gain).
5. **Cortes & crossfades** (fades de 5–10ms em transições).
6. **HPF 80 Hz** (filtro passa-alta).
7. **Exporte** `audio/podcast-qa-agile-ai.wav` em 44.1 kHz/16-bit.

### Padrão de saída
- Formato: WAV (ou MP3 128kbps)
- Sample rate: 44.1 kHz
- Bit depth: 16-bit
- Alvo: ~-14 LUFS
