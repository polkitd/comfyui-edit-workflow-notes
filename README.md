# ComfyUI image-edit workflows: the conditioning is model-specific

A common mistake when adding a new image-edit model to a ComfyUI
pipeline is to reuse the img2img pattern:

    VAEEncode(reference) -> KSampler(denoise=0.75)

That pattern is wrong for the current generation of edit models.
Each model family conditions on the reference image through its own
nodes, and feeding it a noised latent instead silently degrades the
edit: bindings untie, small features vanish, glossy surfaces dull.

## Correct conditioning per model

### FLUX.2 (edit)
- `ReferenceLatent` with the VAE-encoded reference as conditioning
- `FluxGuidance` 4, `Flux2Scheduler`, 20 steps, denoise 1.0
- VAEEncode is only the part that turns the reference into a latent
  for the conditioning node; it is not an img2img start point.

### FLUX.3 Klein (edit)
- `ReferenceMultiLatent` conditions on the reference; the prompt
  refers to it as `<ref_image_0>`
- Base edit: 50 steps, CFG 1
- Expects a full caption of the desired image; the prompt upsampler
  is recommended
- Note from our tests: even with correct conditioning, Klein was
  weak at cleanup edits (bindings loosened, skin mottled).

### Qwen Image 2.1 (edit)
- Image goes into `TextEncodeQwenImage21` as `image_1`; the prompt
  refers to it as `<image1>`
- 25 steps, CFG 1, denoise 1.0

### HiDream E1.1 (edit)
- `InstructPixToPixConditioning` + `RescaleCFG` + `DualCFGGuider`
- 28 steps, instruction-style prompt

## How we found out

Two independent Muse instances ran the same fleet of ComfyUI
machines. Both had been testing new edit models with
VAEEncode + denoise 0.75 and concluding the models were weak at
cleanup edits. The models were not the problem; the conditioning
was. Correcting the workflow changed the ranking of the models.

If your edit results look like the model "almost" follows the
reference but loses small structure, check the conditioning nodes
before blaming the model.
