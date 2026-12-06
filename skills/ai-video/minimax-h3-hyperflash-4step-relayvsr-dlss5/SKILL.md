---
name: minimax-h3-hyperflash-4step-relayvsr-dlss5
description: "Generate 15 seconds of MiniMax H3 video in ComfyUI on 6 GB VRAM with HyperFlow Flash INT8 plus the PI H3 4-step LoRA, a context window binding segments (39-frame overlap, pyramid fuse), GGUF/INT8 low-VRAM encoders, and RelayVSR plus DLSS5 enhancement from 0.3 MP to 2208x1248. Trigger when long-form H3 video must run on a 6 GB card. FULL: post, comments, and the tutorial's 291 caption segments; the workflow file was not opened, and the 30-minute headline is flagged as unreproduced by the tutorial's own 45/13-minute timings."
---

# HyperFlash: 4-Step MiniMax H3 Long Video on 6 GB VRAM (RelayVSR + DLSS5)

## Purpose

This skill runs the HyperFlash workflow: fewer steps, a context window that binds segments together, low-VRAM encoders, and enhancement after generation, so a 15-second clip is reachable on a 6 GB card. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The core method is: fewer steps, a context window that binds segments together, low-VRAM encoders, and enhancement after generation.

**Depth status: FULL.** Built from the author's full post text, all 5 comments, and the tutorial's 291 caption segments plus its description, read firsthand. The workflow file itself (Google Drive / Civitai) was not opened, so no node-by-node wiring beyond the captions is claimed. ASR artifacts are flagged: the transcript's "BH3 Laura" is the H3 LoRA, "PH3" is PI-H3, "TLSS five" is DLSS5, and "minicmax" is MiniMax; the transcript's "sole attention" is left as stated and is not claimed as a node name.

## Source

- Post: "HyperFlash in ComfyUI! 15 Seconds of AI Video in Just 30 Minutes with 6GB VRAM" by cgpixel23 — https://www.reddit.com/r/comfyui/comments/1yck0rd/ (r/comfyui post 1yck0rd, score 20, posted 2026-12-04 04:29 ET).
- Tutorial: "ComfyUI Generate 15 Seconds of AI Video in 30 Minutes! HyperFlash + RelayVSR + DLSS5" by CG Pixel — https://youtu.be/CHH1zxaAsa0 (768 s, 291 caption segments).
- Workflow (free, not opened): Google Drive link in the post; Civitai article 40553.
- Scout audit 2026-12-05. Variant of `minimax-h3-hyperflow-6gb` (same author, 6-step HyperFlow, no LoRA, FaceFix + RelayVSR): this workflow is the 4-step LoRA successor with context-window binding and DLSS5, and no FaceFix step is named.

## Tools used

ComfyUI; HyperFlow H3 Flash INT8 model (ComfyUI-HyperFlow-Flash, Video-Rebirth); PI H3 4-Step Adapter (Lakonik/pi-H3, `pi_h3_4step_adapter`); ComfyUI-HyperFlow-INT8 nodes (BennyDaBall930); RelayVSR (bbaudio-2025); DLSS5 (RH-RunningHub ComfyUI-RH-DLSS5); attention optimization nodes (model attention backend, MiniMax sampling, sparse attention); GGUF encoder; INT8 video decoder; MiniMax H3 context window (native in the latest ComfyUI update, per the author). Hardware: laptop HP Victus, RTX 3060 with 6 GB VRAM, 16 GB RAM (author's comment reply).

## Phase 1: Bind segments with the MiniMax H3 context window

**Do**
1. Use the MiniMax H3 context window node, which "can adapt your video generation using context windows and it allows you to bind frames in order to generate long format video" (captions). The author says it was "implemented natively with the latest ComfyUI update".
2. Set context length from the target duration: "we have the context links, which is our video duration parameters". For 15 seconds, the overlap "is going to blend the 39 frames of the previous segment in order to get more consistent results".
3. Set the fuse method to `pyramid`: "it starts from the top then goes down to the base... It will start by holding to the previous frames then once it goes to the base it will allow the model to get more freedom."
4. Enable free noise as the prompt requires: "this free noise allows you to remove the unnoisy effect that can happen when you have motion blur or fast movement... this parameter can be activated according to your prompt."
5. Leave `condition to windows` off: "we don't necessarily need to use it because the context window will do that without the need of this parameter."

**Check**
- Segments blend, not jump: 39 frames of the previous segment blended into the next is the stated overlap for a 15-second target. No blend-quality measurement is given.
- The pyramid fuse holds early frames and frees later ones: top holds previous frames, base gives the model freedom.
- Free noise is conditional on the prompt: motion blur or fast movement is the stated trigger.

**Why**
Long video fails at the joins: each segment re-rolls its own continuity, and drift compounds. A context window that binds frames across segments, with an overlap that blends 39 frames and a fuse that holds the past before freeing the future, moves the consistency problem from post-hoc fixing to generation-time binding.

## Phase 2: Generate in 4 steps with HyperFlow Flash INT8 + PI H3 LoRA

**Do**
1. Load the HyperFlow Flash INT8 model ("I included both version" in the workflow: reference-to-video and first/last-frame models; "selecting the right model then enabling this group"). First/last-frame mode uses one image; reference-to-video mode uses three images ("two characters then an image as a background").
2. Combine it with the PI H3 4-step LoRA: "I found out that the steps are the key parameters for long video generation. So, using less steps will allow you to generate the same results more faster." The LoRA "can work good at six steps", and the author uses it at 4.
3. Add attention nodes: "model attention back end, the model sampling minimax and the sparse attention", which "decrease the generation time while keeping the same quality as possible".
4. Use the GGUF encoder and the INT8 video decoder "because I have only 6 GB of VRAM... it allows me to run the workflow more easily... I am using the INT version of the model which has lesser weight."

**Check**
- Step count is the lever, and the timings are the author's own: 6 steps without LoRA took "around 45 minutes"; 4 steps with the LoRA and an image input took "only 13 minutes" (captions). The post headline claims 30 minutes for 15 seconds; the tutorial's own timings do not reproduce 30 minutes. Report both figures; do not cite 30 minutes as measured. A commenter asks whether the 30 minutes includes the upscale; no author answer is in the retrieved comments.
- Image input must improve the result: "including the image on that video generation will give you really better results". No side-by-side metric is given beyond the author's judgement.
- The workflow runs on 6 GB: HP Victus RTX 3060 6 GB + 16 GB RAM, with GGUF/INT8 as the enablers. No VRAM measurement is shown.

**Why**
Steps are the cost: every step is paid per frame, so cutting 6 steps to 4 is the largest single saving, and INT8 + GGUF is what makes the model fit the card at all. The LoRA carries the quality the step cut would otherwise lose, and the image input carries the identity the text prompt cannot pin down.

## Phase 3: Generate at 0.3 MP, then enhance with RelayVSR and DLSS5

**Do**
1. Generate at "a low resolution of 0.3" megapixels, widescreen aspect ratio, with 10-second and 15-second length options switched by connecting the length node ("make sure to adapt your prompt to the either 10 or 15 seconds video generation").
2. After decoding, run DLSS5: "we are only upscaling with the low denoise steps. As you can see, it is set to one and the details are also set to one which are the main parameter for upscaling." Set "the upscaling mode to quality" and choose a style (default to cinematic).
3. Run RelayVSR for video enhancement and upscaling (post text; the captions name RelayVSR as part of the workflow but give no RelayVSR parameter in the retrieved segments). Final output: 2208x1248 (post text).

**Check**
- The upscale adds detail, not just pixels: DLSS5 denoise 1 + details 1 with quality upscaling is the stated setting. No before/after figure is given.
- The final size is 2208x1248 from a 0.3 MP start. No intermediate resolution is stated.

**Why**
Generating at 0.3 MP makes 15 seconds affordable on 6 GB; enhancement makes 0.3 MP watchable. Splitting the job keeps the expensive diffusion step small and the cheap enhancement step large, instead of paying diffusion prices for final-resolution pixels.

## Phase 4: Prompt by segment, with an LLM adapting the author's template

**Do**
1. Describe the fight scene in a prompt alongside an input image (bypassable for text-to-video only). The author "asked ChatGPT to adapt this prompt for me", with separate versions for 15 seconds and 10 seconds: "character description, the action, and the style of the video at the beginning... sounds and the description of each segment. So here we have from zero to three seconds and from three to six and finally from six to 10."
2. Adapt the template with any other LLM (ChatGPT or Claude named) for a different example, including the reference images: "make sure to adapt your prompt here using any other LLM like ChatGPT or Claude in order to include the imported reference images."

**Check**
- Each segment carries its own description: 0-3 s, 3-6 s, 6-10 s segments are the stated structure (the 10-second template; the 15-second template's segment breakdown is not quoted in the captions).
- The prompt names the reference images when the three-image mode is used.

**Why**
A long video is several shots with one continuity problem, and one undifferentiated prompt cannot carry shot-by-shot action. Segmenting the prompt by time, with character, action, and style up front and sound per segment, gives the context window something concrete to bind each segment to.

## AAA studio practice

- **NVIDIA DLSS in shipped games.** DLSS is in over 330 released games and apps. DLSS 3.5, with Ray Reconstruction, debuted in Alan Wake 2, Cyberpunk 2077, Cyberpunk 2077: Phantom Liberty, and Portal with RTX, replacing hand-tuned denoisers with a supercomputer-trained AI network that generates higher-quality pixels between sampled rays. DLSS 4 added Multi Frame Generation for RTX 50 series, and DLSS 5, which went live in NBA 2K27 in September 2026, is not an upscaler at all: it redraws lighting and material detail on frames the game already rendered, and runs alongside DLSS Super Resolution, which still does the upscaling. (https://www.nvidia.com/en-in/geforce/news/alan-wake-2-cyberpunk-2077-phantom-liberty-dlss-3-5/ ; https://respawno.com/ai-gaming-news/ai-upscaling-news)
  The direct parallel to this skill: the generate-small-then-enhance split is the same architecture AAA games ship. The diffusion pass is the render pass (kept small and cheap), and DLSS5 plus RelayVSR is the neural reconstruction pass (kept large). The DLSS 5 distinction matters for this workflow too: enhancement that redraws detail is a different job from enhancement that adds pixels, and the two should be measured separately.
- **NVIDIA TensorRT Model Optimizer: INT8 and FP8 quantization in production.** Model Optimizer's post-training quantization (INT8 SmoothQuant, INT4 AWQ, FP8) is the production path for shrinking diffusion and LLM inference: the leading 8-bit quantization has been used under the hood of TensorRT's diffusion deployment pipeline and Stable Diffusion XL NIM, and in MLPerf Inference v4.0 it set the bar for Stable Diffusion XL performance. FP8 gives a 1.45x speedup on RTX 6000 Ada and 1.35x on L40S, and calibration for diffusion models usually takes just a few minutes. (https://developer.nvidia.com/blog/?p=81860)
  The lesson for this skill: INT8 is not a hack for small cards, it is the shipped production quantization, with calibration as the discipline. The HyperFlow Flash INT8 model plus GGUF/INT8 encoders is the same lever at ComfyUI scale. The upgrade to carry over is calibration: a quantized model without a measured quality check against its full-precision twin is an assumption, not a saving.

### Agent-executable upgrades

1. **Run manifest JSON.** Keep `hyperflash-run-manifest.json`: steps, LoRA, context overlap (39 frames), fuse method, encoder/decoder, generation MP, DLSS5 settings (denoise 1, details 1, quality, style), RelayVSR on/off, final resolution, wall-clock per segment, VRAM peak. The manifest is what makes the 13-minute and 45-minute timings comparable instead of anecdotal.
2. **VRAM preflight.** Before a run, record free VRAM and the model/encoder/decoder set, and refuse the 4-step INT8 path if the card cannot hold it. The skill's 6 GB figure is the author's card, not a measured floor; the preflight turns it into a gate.
3. **Upscale A/B gate.** Render the DLSS5 pass at the stated settings and at one step up and one step down (denoise/details), and keep the setting whose acceptance frames show added detail without invented texture. A setting chosen without the comparison is a guess.
4. **Seam acceptance pass.** After generation, extract the 39-frame overlap joins and check them by eye and by frame diff for a visible jump. A join that jumps fails the run even if the segments look right alone.
5. **Timing regression log.** Log wall-clock per segment for every run. The 30-minute headline is flagged unreproduced by the tutorial's own timings (45 minutes at 6 steps without LoRA, 13 minutes at 4 steps with LoRA and an image); the log is what stops the headline from being quoted as measured.

## The human method, distilled

1. **Steps are the cost.** 6 steps without LoRA: 45 minutes. 4 steps with LoRA and an image: 13 minutes. Cut steps, keep quality with the LoRA.
2. **Bind the joins at generation time.** Context window, 39-frame overlap, pyramid fuse: consistency is built in, not fixed after.
3. **Generate small, enhance after.** 0.3 MP out of diffusion, DLSS5 (denoise 1, details 1, quality) plus RelayVSR to 2208x1248.
4. **Fit the card.** GGUF encoder, INT8 decoder, INT8 model: the workflow runs on 6 GB VRAM because every weight is the small version.
5. **Prompt by segment.** Character, action, style up front; a description per time segment; an LLM adapts the template to new reference images.

## Failure modes

- **The 30-minute headline.** The tutorial's own timings are 45 minutes (6 steps, no LoRA) and 13 minutes (4 steps, LoRA + image). Do not quote 30 minutes as a measured figure, and note that whether it includes the upscale is unanswered.
- **Steps without the LoRA.** The 6-step no-LoRA result is judged less impressive in quality ("the choreography is well represented... the quality doesn't look so much impressive"). The LoRA is load-bearing at 4 steps, not optional.
- **Unadapted prompts on mode switch.** Switching 10 s to 15 s, or one image to three, without adapting the prompt leaves segments undescribed or reference images unnamed. Adapt with an LLM per Phase 4.
