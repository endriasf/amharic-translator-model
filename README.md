# Amharic to English translator (GGUF, 863 MB)

Translates short everyday Amharic, such as dictated notes, to English. It runs offline on a phone with [llama.cpp](https://github.com/ggml-org/llama.cpp), and was made for the iPhone app Amharic Notes.

## How it was made
- Based on TranslatePsy-AfriSLM 2B by Tether (Apache 2.0), which is based on Qwen3.5 (Apache 2.0).
- Trained further on about 36,000 Amharic sentences translated by the 4B version of the same model, plus about 2,900 written lessons. The sentences come from WAXAL, OPUS-100 and Amharic Wikipedia.
- Its word list was cut to Amharic and English, and its weights stored in 4 bits (IQ4_XS).

## Limits
- It makes mistakes, even when the English reads well. On 180 deliberately hard sentences, 28 translations (16%) had a serious error. The marking was done by an AI model, not a native speaker.
- Weak on medical wording, idioms and less common names. **Don't rely on it for medicines, health, legal or official text.**
- Amharic to English only.

## File
Download it from [Releases](https://github.com/endriasf/amharic-translator-model/releases).

`translator.gguf`: 863,304,864 bytes, SHA-256 `82b2c74b91d2f609e3661fd8433d18d3a707cb19536a2dc03ee3e01c47845b3d`

## Licence
Apache 2.0 (see LICENSE). This is a changed version of TranslatePsy-AfriSLM 2B: trained further, cut to Amharic and English, and stored in 4 bits. Made by Endrias F. Abitte.
