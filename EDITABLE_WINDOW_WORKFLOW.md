# MiniMax H3 editable-window sampling

This mode re-samples an upscaled MiniMax H3 audio/video latent in overlapping windows. It was added because short windows could replay later parts of the prompt too early, and the original single-frame anchor gave the sampler little context at a join. An interior window sees a lead copied from the preceding result and a softly preserved tail from the upscaled input. Its editable middle is appended to the output, and its lead can be crossfaded over the preceding video. A mask can preserve timing already present in the input. If the sampler still introduces a reveal too early in the editable region, use conditioning that describes the action for that part of the timeline.

## Settings and frame ownership

Enable `editable_only` on **Split MiniMax H3 Latent**. The mode is off by default. In this mode, `chunk_length` is the full sampling window, and `overlap` is the number of frames it shares with the next window. Set `fixed_prefix` to the part of `overlap` taken from the previous result. All three are in video frames on the 17-frame H3 grid, with `0 <= fixed_prefix <= overlap < chunk_length`.

| Part of an interior window | Length | Sampler input and mask |
| --- | --- | --- |
| Lead | `fixed_prefix` | Copy the matching prior result and ramp the mask up to `1`. |
| Editable middle | `chunk_length - overlap` | Use the upscaled input and set the mask to `1`. |
| Soft tail | `overlap - fixed_prefix` | Use the upscaled input and taper the mask to `tail_denoise`. |

The first window is editable from frame 0. The final window is editable to the actual end and has no soft tail. A single-window clip is editable throughout. Append emits only the finished range, so every frame is emitted once. The existing crossfade mode still uses a single-frame anchor and an accumulated output.

### Tail controls on Anchor

`tail_denoise` defaults to `0.25` and sets the last tail token's mask. `tail_ramp_power` defaults to `1` for a linear ramp. Values between `0` and `1` lower the mask sooner, while values above `1` lower it later. A power of `0` uses the same `tail_denoise` value throughout the tail. For the `i`th of `N` tail tokens, counting from `1`, the mask is `tail_denoise + (1 - tail_denoise) * (1 - (i / N) ** tail_ramp_power)`.

The current example uses `chunk_length = 68`, `overlap = 34`, `fixed_prefix = 17`, sampler denoise `0.40`, `tail_denoise = 0.10`, and `tail_ramp_power = 0.10`. The resulting interior window has a 17-frame lead, a 34-frame editable middle, and a 17-frame soft tail. H3's five video tokens in the tail cover 1, 4, 4, 4, and 4 frames, so the mask falls from `1` in the middle to `0.234`, `0.179`, `0.145`, `0.120`, and `0.100` across those groups. The mask is separate from the sampler's window-wide denoise setting. Multiplying the two values is only an intuition for relative strength.

Enable `lock_audio` on Anchor to use the original soundtrack as fixed context during sampling. The audio keeps the extracted input across the entire window and receives a zero mask. The video still uses the lead ramp, editable middle, and soft tail. With the toggle off, both streams use the three-part mask.

The lead ramps across all `fixed_prefix` frames. For the `i`th of `N` lead tokens, the mask is `(i / N) ** prefix_ramp_power`, using the same powered progress as the tail. With a 17-frame lead, the five video tokens get `0.20`, `0.40`, `0.60`, `0.80`, and `1.00` at the default power `1`. A power of `2` gives `0.04`, `0.16`, `0.36`, `0.64`, and `1.00`. Values between `0` and `1` rise sooner, and `0` uses full denoising throughout the lead. Unlocked audio ramps over the same timeline on its own token grid.

## Wiring the saved upscale blueprint

The reference workflow is `____BESTBEST.json`. All node IDs below are inside **Minimax H3 Latent 2D Upscale**, except the outer **SaveVideo**. Restart ComfyUI to load the new widgets and sockets.

1. On **Split** (`#15`), enable `editable_only` and set `fixed_prefix` to `17`. Keep the blueprint's `chunk_length = 68` and **Overlap** (`#60`) at `34` for the example. Keep Split's existing `segments_info` and loop index connections to Extract, Anchor, and Append.
2. Keep the existing Extract → Separate AV → per-chunk 2D video upscale chain. Wire **Separate AV Latent** (`#83`) `audio_latent` directly to **Concat AV Latent** (`#112`), bypassing **LTXV Freeze Latent** (`#111`). Enable `lock_audio` on **Anchor** (`#53`) if the video should follow the original audio. Keep the original audio path described below for the exported video.
3. Replace **Concat AV Latent** (`#112`) → **SamplerCustomAdvanced** (`#41`) `latent_image` with **Concat AV Latent → Anchor** (`#53`) `latent`, then **Anchor `latent` → Sampler `latent_image`**. Keep **Extract** (`#16`) `conditioning` → **Anchor** → **BasicGuider** (`#110`). Set the tail controls on Anchor. `anchor_strength` applies only to the original crossfade mode.
4. Wire **Sampler** `output` → **Append** (`#59`) `segment_add`, bypassing **RemoveLatentMask+** (`#113`). Leave Append's `segment_source` empty. Replace the old loop connection with **Append `next_context` → For Loop End** (`#20`) `initial_value2`. Keep **For Loop Start** (`#1`) `value2` → **Anchor** `previous_result`, with For Loop Start `initial_value2` empty.
5. Wire **Append `latent` → VAE Decode** (`#7`) `samples`, replacing the direct sampler connection. Keep **VAE Decode → create segment video** (`#3`), and keep that CreateVideo node's audio input empty. It now turns just the finished range into a clip.
6. On **merge with previous segment** (`#4`), disconnect its `overlap` link from `#60` and set its own overlap to `0`. All three overlap modes append directly at `0`. Keep **For Loop Start `value1` → merge `source_video`** and **create segment video → merge `extend_video`**.
7. Leave **For Loop Start `initial_value1`** empty. Add EasyUse **Compare** with **For Loop Start `index` → `a`** and comparison `a == b`. Leave `b` empty for its default `0`. Send the Boolean to EasyUse **If else**, with **create segment video** on `on_true` and **merge with previous segment** on `on_false`. Send the **If else** output to **For Loop End `initial_value1`**. Its lazy branches let the first real chunk initialize the video without calling the merge on an empty source. The unused **Dummy Initial Video** (`#23`), **Dummy Frame** (`#24`), and dummy frame-count **easy mathInt** (`#77`) can be removed.
8. Keep **For Loop End `value1` → VideoAddAudio** (`#30`) → blueprint output → outer **SaveVideo** (`#153`). Keep **VAEDecodeAudio** (`#8`) connected to the original full source latent and to **VideoAddAudio**. This exports the original audio regardless of the `lock_audio` setting.

### Use the sampled lead at joins

Enable `include_lead` on **Append** (`#59`) and set the overlap on **merge with previous segment** (`#4`) to `fixed_prefix` (17 frames in this blueprint). Keep **Split** overlap at 34. Append then sends the lead plus the editable range to VAE Decode. `cut_source` trims the overlapping frames from the end of the accumulated video and appends the sampled lead and middle. `linear_crossfade` blends that same overlap instead. The first chunk still bypasses the merge. Keep `next_context` on the existing latent loop wire and leave the final audio mux in place. With `include_lead` off, set the merge overlap to zero.

The loop carries only `next_context` on its latent channel. It also carries a `VIDEO` on a separate channel. The FFmpeg merge produces a file-backed video for subsequent iterations and re-encodes the accumulated video each time. That costs time and temporary disk space. Saving each finished chunk and joining the exports afterward avoids re-encoding the growing video on every iteration. The input latent, Split's padded batch, and ComfyUI's execution cache still contribute to total memory use.

## Implementation and continuation

- [`nodes.py`](nodes.py) holds the implementation. Split places contiguous global AV token ranges in `segments_info["finished_tokens"]` using cuts at `0`, each later window's start plus `fixed_prefix`, and the actual final frame. Extract keeps the existing full-window output. Audio cuts use the global video frame boundary rounded to H3's audio token rate.
- Anchor's `_prepare_window` consumes those ranges, copies the previous prefix, and builds broadcastable video and audio masks in the latent's `noise_mask`. In this mode Anchor passes conditioning through. The native H3 model consumes the masks separately from keyframe conditioning. The existing FL2VA checkpoint can use this path through `MiniMaxH3.denoise_mask_conds` and `MiniMaxH3.scale_latent_inpaint` in ComfyUI's `comfy/model_base.py`. No new checkpoint or core model changes were needed.
- Append's `latent` output is a copy of the current finished range, optionally including the sampled lead. `next_context` is a separate copy of the prefix for the next window, so it cannot retain the sampled window's backing storage. When a ramped lead exceeds the window advance, Anchor passes the original committed lead through the sampler's latent dictionary so Append can reuse the overlapping original frames in `next_context`. There is no context output after the last window or when the prefix length is zero.
- The base editable-window change is [0927b42](https://github.com/nistvan86/Comfyui-MiniMax-H3-LatentSplit/commit/0927b420ce1b2c2efbee83c6f3f07891e4c7507a). The [Denoise Explorer](denoise-explorer.html) shows the ramp values and which frames each merge mode uses.
- Verification covered 37 synthetic AV stitching cases, including first and last windows, a short final window, zero-length context, a prefix longer than the window advance, exact coverage, bounded prefix storage, and the original crossfade path. Separate checks covered the video and audio ramp curves and the linear default. Audio lock was verified through native H3 mask preparation and the sampler's masking path with a mock predictor. These checks were run locally as inline scripts. A full FL2VA run with the rewired blueprint remains to be verified, including lip sync, reveal timing, decoded joins, and peak memory.
