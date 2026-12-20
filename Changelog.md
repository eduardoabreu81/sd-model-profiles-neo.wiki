# Changelog

See also the [releases](https://github.com/eduardoabreu81/sd-model-profiles-neo/releases).

## v0.3.0 - Checkpoints That Open a Preset

On a Forge Neo with the new presets, choosing a checkpoint now switches only to a preset you tied it to. A checkpoint you tried once on Forge's own preset no longer pulls you back to that preset.
- **Checkpoints that open this preset** - a new entry in the **⋯** menu lists every checkpoint by folder: check the ones that should open the preset on screen, or a **whole folder** (*MOSS Image*), the checkpoints you put in it later included
- **Save as preset** and **Update** add the checkpoint in use to the list, so a *Turbo* preset still opens with its turbo checkpoint
- **Only your choices count** - Forge saves every checkpoint you pick into the preset on screen; those saves no longer decide where a checkpoint takes you, so you can try any checkpoint on your preset and stay on it
- **One preset per checkpoint** - checking a checkpoint or a folder that opens another preset moves it, and the panel says so; a checkpoint checked on its own wins over a folder
- **The checkpoint you chose stays selected** - the preset you switch to opens with it, not with the one it had saved
- **Your presets keep working** - after the update, each of your presets is opened by the checkpoint it has saved (unless two of them have the same one); Forge's own presets start with none

## v0.2.0 - Native Presets on the New Forge Neo

On a Forge Neo with the [presets update](https://github.com/Haoming02/sd-webui-forge-classic/pull/1680), presets of your own are native: several presets per model (a normal and a turbo one, for example), each with its own checkpoint, VAE / Text Encoder and Low Bits. Model Profiles now works on top of them; an older Forge Neo keeps the profiles exactly as before.
- **💾 Save as preset** - next to **UI Preset**: the sampler, schedule, steps, CFG, Shift and Hires. fix values on screen, with the checkpoint and files in use, become a new preset of the model on screen and are selected at once, with no Reload UI. Works for every model, the ones added by extensions too, which Forge's **Preset Editor** cannot create
- **⋯ menu** - update the selected preset from the screen, prompt tokens / LoRA per preset (added when you choose it, removed when you leave it), the presets suggested by your model extensions (**Add** turns one into a preset), history of the presets the extension changed, and export / import of your presets
- **Checkpoint follows preset** - choosing a checkpoint that one of your presets uses switches to that preset
- **Your old profiles** - on the first start, Model Profiles offers to turn them into presets; the old file is kept as it was
- **Backups** - a daily copy of your preset files and `config.json` before the extension writes them
- **Generation parameters** - `Preset: <name>` records which of your presets made the picture
- **Settings** - in **Settings > System > Model Profiles**, next to Forge's Preset Editor

## v0.1.0 - First Release

Several setups per UI Preset in Forge Neo - Base and Turbo, SDXL and Pony, a fast draft and a final pass - switched in one click.

- **One dropdown** under the model row with the profiles of the preset on screen
- **Where a profile applies**: this checkpoint, this preset, or every preset
- **★ Default per preset**: leaving a preset puts its starred profile back
- **Prompt tokens / LoRA**: a profile can add words to the prompt, and switching away removes exactly what it added
- **History and backups**: previous versions of presets and profiles, and a daily copy of `config.json` (14 days)
- **Export / Import**, a "modified" mark, and the profile name in the generation parameters
- **Suggestions** from Forge's factory values and from any `model_profiles.json` shipped by an extension
