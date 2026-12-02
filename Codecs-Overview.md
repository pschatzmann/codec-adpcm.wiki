# Codecs Overview

Every codec has a decoder and an encoder. The classes are created with `ADPCMDecoderFactory::create(id)` and `ADPCMEncoderFactory::create(id)`, and both return `nullptr` for an unknown ID.

Notes on channel counts and framing:

- `SBPRO_2` and `SBPRO_4` support mono and stereo. `SBPRO_3` supports mono only.
- The first SBPRO packet is shorter than the others: it carries one raw sample per channel and the largest sample count the packet size rule allows within one frame. The encoder carries the leftover samples (at most 3 per channel) into the next packet, so the stream stays continuous.
- `begin(sampleRate, channels)` takes the frame size from the matching encoder. `begin(sampleRate, channels, frameSize)` sets it explicitly. Use it when no encoder is available to derive the frame size from.
- `EA_R1`, `EA_R2` and `EA_R3` share `EncoderADPCM_EA_RX`, and all three SBPRO IDs share `EncoderADPCM_SBPRO_X`.

| ID | Decoder Class | Encoder Class |
|----|---------------|---------------|
| `AV_CODEC_ID_ADPCM_4XM` | `DecoderADPCM_4XM()` | `EncoderADPCM_4XM()` |
| `AV_CODEC_ID_ADPCM_AFC` | `DecoderADPCM_AFC()` | `EncoderADPCM_AFC()` |
| `AV_CODEC_ID_ADPCM_AGM` | `DecoderADPCM_AGM()` | `EncoderADPCM_AGM()` |
| `AV_CODEC_ID_ADPCM_AICA` | `DecoderADPCM_AICA()` | `EncoderADPCM_AICA()` |
| `AV_CODEC_ID_ADPCM_ARGO` | `DecoderADPCM_ARGO()` | `EncoderADPCM_ARGO()` |
| `AV_CODEC_ID_ADPCM_CT` | `DecoderADPCM_CT()` | `EncoderADPCM_CT()` |
| `AV_CODEC_ID_ADPCM_DTK` | `DecoderADPCM_DTK()` | `EncoderADPCM_DTK()` |
| `AV_CODEC_ID_ADPCM_EA` | `DecoderADPCM_EA()` | `EncoderADPCM_EA()` |
| `AV_CODEC_ID_ADPCM_EA_MAXIS_XA` | `DecoderADPCM_EA_MAXIS_XA()` | `EncoderADPCM_EA_MAXIS_XA()` |
| `AV_CODEC_ID_ADPCM_EA_R1` | `DecoderADPCM_EA_R1()` | `EncoderADPCM_EA_RX()` |
| `AV_CODEC_ID_ADPCM_EA_R2` | `DecoderADPCM_EA_R2()` | `EncoderADPCM_EA_RX()` |
| `AV_CODEC_ID_ADPCM_EA_R3` | `DecoderADPCM_EA_R3()` | `EncoderADPCM_EA_RX()` |
| `AV_CODEC_ID_ADPCM_EA_XAS` | `DecoderADPCM_EA_XAS()` | `EncoderADPCM_EA_XAS()` |
| `AV_CODEC_ID_ADPCM_IMA_ACORN` | `DecoderADPCM_IMA_ACORN()` | `EncoderADPCM_IMA_ACORN()` |
| `AV_CODEC_ID_ADPCM_IMA_ALP` | `DecoderADPCM_IMA_ALP()` | `EncoderADPCM_IMA_ALP()` |
| `AV_CODEC_ID_ADPCM_IMA_AMV` | `DecoderADPCM_IMA_AMV()` | `EncoderADPCM_IMA_AMV()` |
| `AV_CODEC_ID_ADPCM_IMA_APC` | `DecoderADPCM_IMA_APC()` | `EncoderADPCM_IMA_APC()` |
| `AV_CODEC_ID_ADPCM_IMA_APM` | `DecoderADPCM_IMA_APM()` | `EncoderADPCM_IMA_APM()` |
| `AV_CODEC_ID_ADPCM_IMA_CUNNING` | `DecoderADPCM_IMA_CUNNING()` | `EncoderADPCM_IMA_CUNNING()` |
| `AV_CODEC_ID_ADPCM_IMA_DAT4` | `DecoderADPCM_IMA_DAT4()` | `EncoderADPCM_IMA_DAT4()` |
| `AV_CODEC_ID_ADPCM_IMA_DK3` | `DecoderADPCM_IMA_DK3()` | `EncoderADPCM_IMA_DK3()` |
| `AV_CODEC_ID_ADPCM_IMA_DK4` | `DecoderADPCM_IMA_DK4()` | `EncoderADPCM_IMA_DK4()` |
| `AV_CODEC_ID_ADPCM_IMA_EA_EACS` | `DecoderADPCM_IMA_EA_EACS()` | `EncoderADPCM_IMA_EACS()` |
| `AV_CODEC_ID_ADPCM_IMA_EA_SEAD` | `DecoderADPCM_IMA_EA_SEAD()` | `EncoderADPCM_IMA_EA_SEAD()` |
| `AV_CODEC_ID_ADPCM_IMA_ISS` | `DecoderADPCM_IMA_ISS()` | `EncoderADPCM_IMA_ISS()` |
| `AV_CODEC_ID_ADPCM_IMA_MOFLEX` | `DecoderADPCM_IMA_MOFLEX()` | `EncoderADPCM_IMA_MOFLEX()` |
| `AV_CODEC_ID_ADPCM_IMA_MTF` | `DecoderADPCM_IMA_MTF()` | `EncoderADPCM_IMA_MTF()` |
| `AV_CODEC_ID_ADPCM_IMA_OKI` | `DecoderADPCM_IMA_OKI()` | `EncoderADPCM_IMA_OKI()` |
| `AV_CODEC_ID_ADPCM_IMA_QT` | `DecoderADPCM_IMA_QT()` | `EncoderADPCM_IMA_QT()` |
| `AV_CODEC_ID_ADPCM_IMA_RAD` | `DecoderADPCM_IMA_RAD()` | `EncoderADPCM_IMA_RAD()` |
| `AV_CODEC_ID_ADPCM_IMA_SMJPEG` | `DecoderADPCM_IMA_SMJPEG()` | `EncoderADPCM_IMA_SMJPEG()` |
| `AV_CODEC_ID_ADPCM_IMA_SSI` | `DecoderADPCM_IMA_SSI()` | `EncoderADPCM_IMA_SSI()` |
| `AV_CODEC_ID_ADPCM_IMA_WAV` | `DecoderADPCM_IMA_WAV()` | `EncoderADPCM_IMA_WAV()` |
| `AV_CODEC_ID_ADPCM_IMA_WS` | `DecoderADPCM_IMA_WS()` | `EncoderADPCM_IMA_WS()` |
| `AV_CODEC_ID_ADPCM_MS` | `DecoderADPCM_MS()` | `EncoderADPCM_MS()` |
| `AV_CODEC_ID_ADPCM_MTAF` | `DecoderADPCM_MTAF()` | `EncoderADPCM_MTAF()` |
| `AV_CODEC_ID_ADPCM_PSX` | `DecoderADPCM_PSX()` | `EncoderADPCM_PSX()` |
| `AV_CODEC_ID_ADPCM_SBPRO_2` | `DecoderADPCM_SBPRO_2()` | `EncoderADPCM_SBPRO_X()` |
| `AV_CODEC_ID_ADPCM_SBPRO_3` | `DecoderADPCM_SBPRO_3()` | `EncoderADPCM_SBPRO_X()` |
| `AV_CODEC_ID_ADPCM_SBPRO_4` | `DecoderADPCM_SBPRO_4()` | `EncoderADPCM_SBPRO_X()` |
| `AV_CODEC_ID_ADPCM_SWF` | `DecoderADPCM_SWF()` | `EncoderADPCM_SWF()` |
| `AV_CODEC_ID_ADPCM_THP` | `DecoderADPCM_THP()` | `EncoderADPCM_THP()` |
| `AV_CODEC_ID_ADPCM_THP_LE` | `DecoderADPCM_THP_LE()` | `EncoderADPCM_THP()` |
| `AV_CODEC_ID_ADPCM_XA` | `DecoderADPCM_XA()` | `EncoderADPCM_XA()` |
| `AV_CODEC_ID_ADPCM_XMD` | `DecoderADPCM_XMD()` | `EncoderADPCM_XMD()` |
| `AV_CODEC_ID_ADPCM_YAMAHA` | `DecoderADPCM_YAMAHA()` | `EncoderADPCM_YAMAHA()` |
| `AV_CODEC_ID_ADPCM_ZORK` | `DecoderADPCM_ZORK()` | `EncoderADPCM_ZORK()` |
