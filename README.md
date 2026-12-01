> **Split.** Musicgen and MAGNeT now have their own extensions, each in its own process and with its own page: [tts_webui_extension.musicgen](https://github.com/rsxdalv/tts_webui_extension.musicgen) and [tts_webui_extension.magnet](https://github.com/rsxdalv/tts_webui_extension.magnet). This package keeps the old two-tab Gradio page and is no longer in the extension list.

# Extension adapter for Audiocraft

License - the source code within this repository is licensed under the MIT license.

This extension provides MusicGen and MAGNeT models for high-quality music and audio generation.

## Features

### MusicGen
- Generate music from text descriptions
- Support for melody conditioning
- Multiple model sizes (Small, Medium, Large)
- Stereo output options
- Multi-band diffusion for higher quality output

### MAGNeT
- Generate audio from text descriptions
- Advanced control over generation parameters
- Multiple model sizes and durations
- Configurable decoding steps for each stage

## Usage

### MusicGen
1. Enter a text prompt describing the music you want to generate
2. Optionally upload a melody for conditioning
3. Select a model size and adjust parameters
4. Click "Generate" to create music

### MAGNeT
1. Enter a text prompt describing the audio you want to generate
2. Select a model size and duration
3. Adjust generation parameters
4. Click "Generate" to create audio

## About Audiocraft

Audiocraft is a library for audio processing and generation with deep learning, developed by Facebook AI Research. It includes state-of-the-art models for audio generation, including MusicGen for music generation and MAGNeT for general audio generation.

For more information, visit the [official Audiocraft repository](https://github.com/facebookresearch/audiocraft).
