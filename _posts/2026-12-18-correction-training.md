---
layout: post
title: "Where to Spend Compute in Diffusion Sampling"
date: 2026-12-18 00:00:00-0800
author: Donghoon Ahn
description: "How an early mistake in a diffusion model’s prediction can persist through sampling, and how we trained a second network to correct it."
permalink: /blog/2026/correction-training/
blog: true
related_posts: false
theme: light
_styles: |
  .post .post-header .post-tags, .post .post-header .post-meta { display:none; }
  .post .post-header, .ct { max-width: 45rem; margin-inline: auto; }
  .post .post-header .post-title { font-size: clamp(2rem, 4.6vw, 2.75rem); line-height:1.12; letter-spacing:-.035em; text-wrap:balance; margin-bottom:.28em; }
  .ct { --blue:#2563a6; --line:#d7e0ea; --muted:#536375; --ink:#20262c; color:var(--ink); font-size:1.09rem; font-weight:400; line-height:1.65; text-align:left; }
  .ct p { margin:0 0 1.06em; text-wrap:pretty; }
  .ct a { color:var(--blue); text-decoration:underline; text-decoration-thickness:1px; text-underline-offset:.17em; }
  .ct a:hover { text-decoration-thickness:2px; }
  .ct :focus-visible { outline:2px solid var(--blue); outline-offset:3px; }
  .ct h2 { color:var(--ink); margin:1.85em 0 .6em; font-weight:600; font-size:1.43em; letter-spacing:-.025em; line-height:1.25; text-wrap:balance; }
  .ct .ct-eq { font:1.3em Georgia,'Times New Roman',serif; text-align:center; margin:.8em auto; }
  .ct p code { color:#1a446e; background:none; padding:0; font-size:.92em; }
  .ct .ct-code { border:0; border-radius:0; border-left:2px solid var(--blue); padding:.42em 0 .42em 1.2em; margin:1.3em 0; background:none; overflow:auto; }
  .ct .ct-code code { padding:0; color:#1a446e; background:none; font: .92rem/1.65 ui-monospace,Consolas,'Liberation Mono',monospace; }
  .ct .ct-caption, .ct figcaption { color:var(--muted); font-size:.84em; line-height:1.5; margin:.7em 0 1.4em; text-align:left; }
  .ct table { width:100%; margin:1.3em 0 0; font-variant-numeric:tabular-nums; border-collapse:collapse; font-size:.93em; }
  .ct table th, .ct table td { padding:.48em .7em; border:0; border-bottom:1px solid var(--line); text-align:right; line-height:1.35; }
  .ct table tr { background:none; }
  .ct table thead th { font-weight:600; border-bottom:1.35px solid #8594a5; }
  .ct table th:first-child { text-align:left; padding-left:0; }
  .ct table tbody th { font-weight:400; }
  .ct table tr td:last-child, .ct table tr th:last-child { padding-right:0; white-space:nowrap; }
  .ct .ct-pairs { width:min(30em,100%); margin:1.55em auto 1.35em; }
  .ct .ct-grid { display:grid; grid-template-columns:auto repeat(3,minmax(0,1fr)); gap:.38rem; text-align:center; align-items:center; font-size:.84em; font-variant-numeric:tabular-nums; color:var(--muted); }
  .ct .ct-grid span { padding-inline:.15em; }
  .ct .ct-sequence div, .ct .ct-grid div {
    width:100%; aspect-ratio:1; background:#fff url("https://sunovivid.github.io/correction-training/assets/sampling-trajectories/figure3-comparison.svg") no-repeat;
    background-size:1080% auto; background-position:99% 23.17%;
  }
  .ct .ct-grid .ct-t1 { background-position-x:11.28%; }
  .ct .ct-grid .ct-t2 { background-position-x:44.03%; }
  .ct .ct-grid .ct-b1 { background-position:21.85% 89.04%; }
  .ct .ct-grid .ct-b2 { background-position:87.36% 89.04%; }
  .ct .ct-grid .ct-b3 { background-position:99% 89.04%; }
  .ct .ct-seq { margin:1.6em 0 1.35em; }
  .ct .ct-seq video { display:block; background:#fff; width:100%; height:auto; aspect-ratio:16/9; max-width:none; }
  .ct .ct-nav, .ct .ct-rail, .ct .ct-stage { display:none; }
  .ct .ct-words { margin:.35rem 0 .55rem; padding:0; }
  .ct .ct-beat { font-size:.95em; margin:0 0 .6em; line-height:1.53; }
  .ct .ct-beat b { color:var(--blue); font-weight:600; display:block; margin:0 0 .2em; }
  .ct .ct-ready .ct-words { display:grid; margin:0; }
  .ct .ct-ready .ct-beat { grid-area:1/1; visibility:hidden; align-self:start; margin:0; }
  .ct .ct-ready .ct-beat[aria-hidden="false"] { visibility:visible; }
  .ct .ct-ready .ct-fallback { display:none; }
  .ct .ct-ready .ct-beat b { display:block; font-size:1.05em; margin:0 0 .2em; }
  .ct .ct-frame { position:relative; margin:.6em 0 0; }
  .ct .ct-error .ct-frame { display:none; }
  .ct .ct-seq button { appearance:none; background:none; border:0; border-radius:0; color:var(--blue); cursor:pointer; text-transform:none; font:inherit; padding:0; box-shadow:none; }
  .ct .ct-ready .ct-nav { display:flex; gap:1.3em; align-items:center; color:var(--muted); font-size:.87em; line-height:1.2; }
  .ct .ct-seq .ct-nav button { display:inline-flex; align-items:center; justify-content:center; min-height:38px; gap:.28em; }
  .ct .ct-ready .ct-count { margin-right:auto; min-width:3em; font-variant-numeric:tabular-nums; }
  .ct .ct-nav svg { width:1.08em; height:1.08em; stroke:currentColor; stroke-width:1.9; stroke-linecap:round; stroke-linejoin:round; fill:none; }
  .ct .ct-nav button:hover:enabled { text-decoration:underline; text-underline-offset:3px; }
  .ct .ct-nav button:disabled { cursor:default; color:#8694a2; }
  .ct .ct-ready .ct-stage { display:block; position:absolute; inset:0; width:100%; height:100%; cursor:pointer; }
  .ct .ct-ready .ct-rail { display:flex; width:100%; gap:5px; }
  .ct .ct-rail button { position:relative; height:23px; flex:1; min-width:0; }
  .ct .ct-rail button::before, .ct .ct-rail i { content:""; position:absolute; background:var(--line); top:calc(50% - 1.5px); left:0; width:100%; height:3px; }
  .ct .ct-rail button[aria-current="true"]::before { background:#a9c5e2; }
  .ct .ct-rail button:hover::before { background:#7aa9d8; }
  .ct .ct-rail i { transform-origin:left; transform:scaleX(0); background:var(--blue); }
  @media(max-width:640px) {
    .ct { font-size:1rem; }
    .ct .ct-code { padding-left:.6em; }
    .ct .ct-code code { font-size:clamp(.68rem,3.2vw,.86rem); }
    .ct .ct-grid { gap:4px; font-size:.79em; }
    .ct .ct-ready .ct-nav { gap:1em; }
    .ct table { font-size:.875em; }
    .ct table th, .ct table td { padding:.55em .35em; }
    .ct .ct-rail button { height:28px; }
  }
  @media print {
    .ct .ct-seq .ct-nav, .ct .ct-seq .ct-words, .ct .ct-seq .ct-rail, .ct .ct-seq .ct-stage { display:none; }
    .ct figure, .ct table { break-inside:avoid; }
    .ct .ct-grid div { print-color-adjust:exact; -webkit-print-color-adjust:exact; }
  }
  .ct .ct-sequence { margin:0 0 1.3em; display:grid; gap:4px; grid-template-columns:repeat(5,minmax(0,1fr)); }
  .ct .ct-sequence div:first-child { background-position-x:21.85%; }
  .ct .ct-sequence div:nth-child(2) { background-position-x:44.03%; }
  .ct .ct-sequence div:nth-child(3) { background-position-x:66.21%; }
  .ct .ct-sequence div:nth-child(4) { background-position-x:76.79%; }
  @media (max-width:500px) {
    .ct .ct-sequence { grid-template-columns:repeat(4,minmax(0,1fr)); gap:3px; }
    .ct .ct-sequence div:nth-child(3) { display:none; }
  }
  @media print {
    .ct .ct-sequence div { print-color-adjust:exact; -webkit-print-color-adjust:exact; }
  }

  .ct .ct-byline { margin:0 0 1.45em; font-size:.92em; line-height:1.5; color:var(--muted); }
---

<div class="ct" markdown="0">
<section>
  <p class="ct-byline"><em>Written by Donghoon Ahn</em></p>

  <figure class="ct-sequence" role="img" aria-label="Successive predictions from a single sampling run. A pale patch across a brown dog’s muzzle develops into a row of teeth, but the mouth keeps its distorted shape.">
    <div></div><div></div><div></div><div></div><div></div>
  </figure>

  <p>The dog’s mouth is already misshapen in the second image. By the last one, the model has drawn individual teeth along that same outline.</p>

  <p>These are successive predictions from a single run of a diffusion model. Each shows the denoiser’s estimate of the finished image.</p>

  <p>If we had more time to generate this image, we could take smaller denoising steps. That usually helps, up to a point. A smaller step lets the sampler follow the model’s prediction more closely, even when the model keeps making the same mistake.</p>

  <p>An alternative is to spend some of those extra forward passes refining the denoiser’s prediction before taking the next sampling step. This is the idea behind correction training.</p>

  <h2>How a mistake carries over</h2>

  <p>In the flow matching setup we use here, we make a training input by mixing a real image <i>x</i> with Gaussian noise <i>ε</i>. The denoiser takes the mixture <i>z<sub>t</sub></i> and the noise level <i>t</i> and tries to recover <i>x</i>.</p>

  <p class="ct-eq"><i>z<sub>t</sub></i> = (1 − <i>t</i>)<i>x</i> + <i>tε</i></p>

  <p>When we generate an image, we start from pure noise. At each step, the sampler uses the denoiser’s estimate of <i>x</i> to construct the next, slightly less noisy input.</p>

  <figure class="ct-seq" aria-label="Training inputs and sampling inputs" data-step="1">
    <div class="ct-words" aria-live="polite" aria-atomic="true">
      <p class="ct-beat" data-from="0" data-to="5.5" aria-hidden="false"><b>Training</b>We know the original photograph, so we can measure the error in the denoiser’s prediction directly.</p>
      <p class="ct-beat" data-from="5.5" data-to="17.5" aria-hidden="true"><b>Sampling</b>The first input is pure noise. At each step we mix the predicted clean image into the next, slightly less noisy input.</p>
      <p class="ct-beat" data-from="17.5" data-to="27.5" aria-hidden="true"><b>The training–inference gap</b>Small errors can push the sampler toward inputs the denoiser rarely saw in training. The curves here are schematic.</p>
      <p class="ct-beat" data-from="27.5" data-to="42" aria-hidden="true"><b>One sampling run</b>Each square is a prediction of the finished image. Follow the light patch across the mouth as the noise level drops.</p>
    </div>
    <div class="ct-frame">
      <video controls playsinline muted preload="metadata" width="1440" height="810" aria-label="Training inputs and sampling inputs" poster="https://sunovivid.github.io/correction-training/assets/motion/gap-steps-poster.jpg" src="https://sunovivid.github.io/correction-training/assets/motion/gap-steps.mp4"></video>
      <button class="ct-stage" type="button" aria-label="Play or pause this step"></button>
    </div>
    <div class="ct-rail" role="group" aria-label="Choose a step">
      <button type="button" aria-label="Step 1. Training" title="Training" aria-current="true"><i></i></button>
      <button type="button" aria-label="Step 2. Sampling" title="Sampling" aria-current="false"><i></i></button>
      <button type="button" aria-label="Step 3. The training–inference gap" title="The training–inference gap" aria-current="false"><i></i></button>
      <button type="button" aria-label="Step 4. One sampling run" title="One sampling run" aria-current="false"><i></i></button>
    </div>
    <div class="ct-nav">
      <span class="ct-count">1 / 4</span>
      <button type="button" class="ct-prev" disabled><svg viewBox="0 0 20 20" aria-hidden="true" focusable="false"><path d="M12.5 4 6.5 10 12.5 16"/></svg>Back</button>
      <button type="button" class="ct-repeat" aria-label="Replay this step"><svg viewBox="0 0 20 20" aria-hidden="true" focusable="false"><path d="M3 4v5h5 M3.8 8a6.5 6.5 0 1 1 .6 5"/></svg>Replay</button>
      <button type="button" class="ct-next">Next<svg viewBox="0 0 20 20" aria-hidden="true" focusable="false"><path d="M7.5 4 13.5 10 7.5 16"/></svg></button>
    </div>
    <figcaption class="ct-fallback"><a href="https://sunovivid.github.io/correction-training/#structural-errors-during-denoising">Training inputs and sampling inputs</a></figcaption>
  </figure>

  <p>By the time the denoiser starts adding teeth, it’s looking at a noisy version of a face it has already drawn incorrectly. During training, the face underneath the noise always came from a real photograph.</p>
</section>

<section>
  <h2>Correcting a prediction at a fixed noise level</h2>

  <p>Every time we train the denoiser on a photograph, we get a useful pair of images for free. We have the model’s prediction, with all its mistakes, and the original photograph.</p>

  <p>We use these pairs to train a second network, the <em>corrector</em>. It sees the denoiser’s prediction and the noise level. Both networks learn to predict the same clean image. Here’s the training code with the class label and loss weights left out.</p>

  <pre class="ct-code" aria-label="Training pseudocode"><code>pred = denoiser(z_t, t)
refined = corrector(pred.detach(), t)
loss = mse(pred, x) + mse(refined, x)</code></pre>

  <p>The pairs change as the denoiser learns. Calling <code>detach()</code> keeps the correction loss from backpropagating through the denoiser’s prediction.</p>

  <figure class="ct-seq" aria-label="One training update and a sampling run with correction" data-step="1">
    <div class="ct-words" aria-live="polite" aria-atomic="true">
      <p class="ct-beat" data-from="0" data-to="3.9" aria-hidden="false"><b>Training the denoiser</b>The denoiser sees a noisy training image and predicts the clean photograph on the right.</p>
      <p class="ct-beat" data-from="3.9" data-to="6.5" aria-hidden="true"><b>Training the corrector</b>The corrector starts from that prediction. Both losses use the same photograph as their target.</p>
      <p class="ct-beat" data-from="6.5" data-to="10" aria-hidden="true"><b>Sampling at step 33</b>The bottom row follows a new sample. At this noise level, the first estimate barely suggests the outline of a dog.</p>
      <p class="ct-beat" data-from="10" data-to="14.7" aria-hidden="true"><b>Eight passes at step 33</b>The counter in blue advances while the noisy input stays fixed. Each correction takes the previous estimate as its input.</p>
      <p class="ct-beat" data-from="14.7" data-to="20.133" aria-hidden="true"><b>Step 40</b>The sampler has moved on to a new noise level. A tongue is beginning to appear in the corrected estimate.</p>
      <p class="ct-beat" data-from="20.133" data-to="25.567" aria-hidden="true"><b>Step 79</b>Compare the muzzle in the middle and on the right. The nostrils come into focus before the sampler takes another step.</p>
      <p class="ct-beat" data-from="25.567" data-to="28.867" aria-hidden="true"><b>The final sample</b>The two photographs at the far right are different dogs. Only the top row has a ground truth target.</p>
    </div>
    <div class="ct-frame">
      <video controls playsinline muted preload="metadata" width="1440" height="810" aria-label="One training update and a sampling run with correction" poster="https://sunovivid.github.io/correction-training/assets/motion/method-steps-poster.jpg" src="https://sunovivid.github.io/correction-training/assets/motion/method-steps.mp4"></video>
      <button class="ct-stage" type="button" aria-label="Play or pause this step"></button>
    </div>
    <div class="ct-rail" role="group" aria-label="Choose a step">
      <button type="button" aria-label="Step 1. Training the denoiser" title="Training the denoiser" aria-current="true"><i></i></button>
      <button type="button" aria-label="Step 2. Training the corrector" title="Training the corrector" aria-current="false"><i></i></button>
      <button type="button" aria-label="Step 3. Sampling at step 33" title="Sampling at step 33" aria-current="false"><i></i></button>
      <button type="button" aria-label="Step 4. Eight passes at step 33" title="Eight passes at step 33" aria-current="false"><i></i></button>
      <button type="button" aria-label="Step 5. Step 40" title="Step 40" aria-current="false"><i></i></button>
      <button type="button" aria-label="Step 6. Step 79" title="Step 79" aria-current="false"><i></i></button>
      <button type="button" aria-label="Step 7. The final sample" title="The final sample" aria-current="false"><i></i></button>
    </div>
    <div class="ct-nav">
      <span class="ct-count">1 / 7</span>
      <button type="button" class="ct-prev" disabled><svg viewBox="0 0 20 20" aria-hidden="true" focusable="false"><path d="M12.5 4 6.5 10 12.5 16"/></svg>Back</button>
      <button type="button" class="ct-repeat" aria-label="Replay this step"><svg viewBox="0 0 20 20" aria-hidden="true" focusable="false"><path d="M3 4v5h5 M3.8 8a6.5 6.5 0 1 1 .6 5"/></svg>Replay</button>
      <button type="button" class="ct-next">Next<svg viewBox="0 0 20 20" aria-hidden="true" focusable="false"><path d="M7.5 4 13.5 10 7.5 16"/></svg></button>
    </div>
    <figcaption class="ct-fallback"><a href="https://sunovivid.github.io/correction-training/#method">One training update and a sampling run with correction</a></figcaption>
  </figure>

  <p>We train the corrector to make a single correction. Its output is another estimate of the clean image, so at sampling time we can feed it back through the same network. We keep the noise level fixed until we’ve finished correcting, then take a denoising step.</p>

  <figure class="ct-pairs">
    <div class="ct-grid" role="img" aria-label="Two runs from the same initial noise. In the top row a malformed mouth persists. With eight corrections per step the dog’s tongue and muzzle are recognizable early on.">
      <span></span><span>Step 40</span><span>Step 79</span><span>Final</span>
      <span><i>K</i> = 0</span><div class="ct-t1"></div><div class="ct-t2"></div><div class="ct-t3"></div>
      <span><i>K</i> = 8</span><div class="ct-b1"></div><div class="ct-b2"></div><div class="ct-b3"></div>
    </div>
    <figcaption>Both runs start from the same noise and follow the same schedule. <i>K</i> is the number of corrections per denoising step. <a href="https://sunovivid.github.io/correction-training/#control-refinement-with-k">Full trajectories</a></figcaption>
  </figure>

  <p>In the middle column, the pink patch that became a row of teeth in the original run has become a tongue in the corrected one. The two faces have already taken quite different shapes.</p>
</section>

<section>
  <h2>The inputs the denoiser sees</h2>

  <p>To see what repeated correction was doing, we went back to the loss we used for training. We added noise to real images and measured how closely each successive prediction matched the original. After a few corrections, <a href="https://sunovivid.github.io/correction-training/paper.pdf#page=11">the average squared error actually rose above the denoiser’s initial error</a>.</p>

  <p>That test leaves out the part of the process where an error can carry over. During sampling, each prediction changes the input to the next step. We wanted to see whether those inputs were becoming more like the noisy real images the denoiser had trained on.</p>

  <p>We collected intermediate inputs from a diffusion Transformer called SiT and trained a classifier to tell them apart from real images with the same amount of noise added.</p>

  <figure class="ct-seq" aria-label="Distinguishing training inputs from sampling inputs" data-step="1">
    <div class="ct-words" aria-live="polite" aria-atomic="true">
      <p class="ct-beat" data-from="0" data-to="5.5" aria-hidden="false"><b>Two sources of noisy inputs</b>At a given noise level, we collect real images with added noise and intermediate states from the sampler.</p>
      <p class="ct-beat" data-from="5.5" data-to="11.5" aria-hidden="true"><b>A classifier for each noise level</b>We train a classifier to tell the two sets apart. An AUROC of 0.5 means chance performance. At 1.0, the two sets separate perfectly.</p>
      <p class="ct-beat" data-from="11.5" data-to="19.5" aria-hidden="true"><b>Without correction</b>The plot runs from noise to data. Late in sampling, the classifier can almost perfectly identify which inputs came from the model.</p>
      <p class="ct-beat" data-from="19.5" data-to="25.5" aria-hidden="true"><b>One correction</b>The gray curve falls below the red one through most of the trajectory. The two sets of inputs have become harder to distinguish.</p>
      <p class="ct-beat" data-from="25.5" data-to="34" aria-hidden="true"><b>Four corrections</b>The blue curve drops further, especially in the middle of the trajectory. Near the end all three curves are still well above chance.</p>
    </div>
    <div class="ct-frame">
      <video controls playsinline muted preload="metadata" width="1440" height="810" aria-label="Distinguishing training inputs from sampling inputs" poster="https://sunovivid.github.io/correction-training/assets/motion/why-gap-poster.jpg" src="https://sunovivid.github.io/correction-training/assets/motion/why-gap.mp4"></video>
      <button class="ct-stage" type="button" aria-label="Play or pause this step"></button>
    </div>
    <div class="ct-rail" role="group" aria-label="Choose a step">
      <button type="button" aria-label="Step 1. Two sources of noisy inputs" title="Two sources of noisy inputs" aria-current="true"><i></i></button>
      <button type="button" aria-label="Step 2. A classifier for each noise level" title="A classifier for each noise level" aria-current="false"><i></i></button>
      <button type="button" aria-label="Step 3. Without correction" title="Without correction" aria-current="false"><i></i></button>
      <button type="button" aria-label="Step 4. One correction" title="One correction" aria-current="false"><i></i></button>
      <button type="button" aria-label="Step 5. Four corrections" title="Four corrections" aria-current="false"><i></i></button>
    </div>
    <div class="ct-nav">
      <span class="ct-count">1 / 5</span>
      <button type="button" class="ct-prev" disabled><svg viewBox="0 0 20 20" aria-hidden="true" focusable="false"><path d="M12.5 4 6.5 10 12.5 16"/></svg>Back</button>
      <button type="button" class="ct-repeat" aria-label="Replay this step"><svg viewBox="0 0 20 20" aria-hidden="true" focusable="false"><path d="M3 4v5h5 M3.8 8a6.5 6.5 0 1 1 .6 5"/></svg>Replay</button>
      <button type="button" class="ct-next">Next<svg viewBox="0 0 20 20" aria-hidden="true" focusable="false"><path d="M7.5 4 13.5 10 7.5 16"/></svg></button>
    </div>
    <figcaption class="ct-fallback"><a href="https://sunovivid.github.io/correction-training/#closing-the-gap">Distinguishing training inputs from sampling inputs</a></figcaption>
  </figure>

  <p>With correction, the classifier had a harder time telling the two sources apart, especially in the middle of sampling. We still saw a gap near the end. The experiment suggests that correction brings the sampler closer to the inputs the denoiser knows how to handle, even when it doesn’t improve reconstruction.</p>

  <h2>When to correct</h2>

  <p>Every pass through the corrector costs time we could spend on another denoising step. The dog’s mouth took shape early, so we tried reserving correction for the noisier part of sampling. We compared that with correcting late or throughout the run, keeping the total number of model calls fixed.</p>

  <p>We measured sample quality with FID, which compares the feature distributions of generated and real images. Lower scores mean the distributions are closer.</p>

  <table>
    <thead><tr><th scope="col">Noise levels with correction</th><th scope="col">FID ↓</th></tr></thead>
    <tbody>
      <tr><th scope="row">Full trajectory, 1.0 to 0.0</th><td>11.85</td></tr>
      <tr><th scope="row">Early, 1.0 to 0.6</th><td>6.79</td></tr>
      <tr><th scope="row">Late, 0.4 to 0.0</th><td>20.05</td></tr>
    </tbody>
  </table>
  <p class="ct-caption">JiT-L/16 on ImageNet. Noise level decreases from 1 to 0. We used five corrections per active step and 8,000 generated images per setting. <a href="https://sunovivid.github.io/correction-training/paper.pdf#page=20">Table 11</a></p>

  <p>On this model, correcting early worked best. Once the overall structure was in place, we got more out of the remaining calls by taking smaller denoising steps.</p>
</section>

<section>
  <h2>Reusing the corrector</h2>

  <p>Could we get the same gain by putting the corrector’s Transformer blocks into a deeper denoiser?</p>

  <p>We trained both designs from scratch using LightningDiT. We matched the total number of blocks each image passed through, counting each reuse of a block.</p>

  <figure class="ct-seq" aria-label="Three ways to allocate 6,720 Transformer block evaluations" data-step="1">
    <div class="ct-words" aria-live="polite" aria-atomic="true">
      <p class="ct-beat" data-from="0" data-to="6" aria-hidden="false"><b>One denoiser</b>A 28-block denoiser runs for 240 steps. That gives us 28 × 240 = 6,720 Transformer block evaluations per image.</p>
      <p class="ct-beat" data-from="6" data-to="12.5" aria-hidden="true"><b>One correction per step</b>We split those 28 blocks evenly between the denoiser and the corrector. We can still take 240 steps.</p>
      <p class="ct-beat" data-from="12.5" data-to="20" aria-hidden="true"><b>Three corrections per step</b>We reuse the same 14 correction blocks three times. Each step now costs 14 + 3 × 14 = 56 block evaluations, so we can afford 120 steps.</p>
      <p class="ct-beat" data-from="20" data-to="26" aria-hidden="true"><b>Comparing all three runs</b>The rightmost column gives FID on 8,000 ImageNet samples. All three runs use the same number of block evaluations.</p>
    </div>
    <div class="ct-frame">
      <video controls playsinline muted preload="metadata" width="1440" height="810" aria-label="Three ways to allocate 6,720 Transformer block evaluations" poster="https://sunovivid.github.io/correction-training/assets/motion/why-matched-poster.jpg" src="https://sunovivid.github.io/correction-training/assets/motion/why-matched.mp4"></video>
      <button class="ct-stage" type="button" aria-label="Play or pause this step"></button>
    </div>
    <div class="ct-rail" role="group" aria-label="Choose a step">
      <button type="button" aria-label="Step 1. One denoiser" title="One denoiser" aria-current="true"><i></i></button>
      <button type="button" aria-label="Step 2. One correction per step" title="One correction per step" aria-current="false"><i></i></button>
      <button type="button" aria-label="Step 3. Three corrections per step" title="Three corrections per step" aria-current="false"><i></i></button>
      <button type="button" aria-label="Step 4. Comparing all three runs" title="Comparing all three runs" aria-current="false"><i></i></button>
    </div>
    <div class="ct-nav">
      <span class="ct-count">1 / 4</span>
      <button type="button" class="ct-prev" disabled><svg viewBox="0 0 20 20" aria-hidden="true" focusable="false"><path d="M12.5 4 6.5 10 12.5 16"/></svg>Back</button>
      <button type="button" class="ct-repeat" aria-label="Replay this step"><svg viewBox="0 0 20 20" aria-hidden="true" focusable="false"><path d="M3 4v5h5 M3.8 8a6.5 6.5 0 1 1 .6 5"/></svg>Replay</button>
      <button type="button" class="ct-next">Next<svg viewBox="0 0 20 20" aria-hidden="true" focusable="false"><path d="M7.5 4 13.5 10 7.5 16"/></svg></button>
    </div>
    <figcaption class="ct-fallback"><a href="https://sunovivid.github.io/correction-training/#not-just-a-bigger-model">Three ways to allocate 6,720 Transformer block evaluations</a></figcaption>
  </figure>

  <p>With one correction per step, the two designs <a href="https://sunovivid.github.io/correction-training/paper.pdf#page=10">scored about the same</a>. Reusing the corrector improved FID even when we halved the number of denoising steps to cover the extra cost.</p>

  <h2>Distilling the correction loop</h2>

  <p>We can share a Transformer backbone between the denoiser and the corrector and give each its own input embedding. That <a href="https://sunovivid.github.io/correction-training/paper.pdf#page=9">saves parameters</a>, but every correction still requires a pass through the backbone.</p>

  <p>For SiT, we used the denoiser and corrector together as a teacher. We trained a student to predict the teacher’s twice-corrected estimate in one pass.</p>

  <p>The student can use the teacher’s schedule at a third of the cost in network calls, or spend the saved calls on a finer schedule.</p>

  <table>
    <thead><tr><th scope="col">SiT-XL/2</th><th scope="col">Steps</th><th scope="col">Calls</th><th scope="col">FID ↓</th></tr></thead>
    <tbody>
      <tr><th scope="row">Base denoiser</th><td>250</td><td>250</td><td>8.62</td></tr>
      <tr><th scope="row">Teacher, <i>K</i> = 2</th><td>83</td><td>249</td><td>1.92</td></tr>
      <tr><th scope="row">Student</th><td>83</td><td>83</td><td>2.26</td></tr>
      <tr><th scope="row">Student</th><td>250</td><td>250</td><td>2.04</td></tr>
    </tbody>
  </table>
  <p class="ct-caption">Class-conditional ImageNet at 256 × 256, without guidance. Each teacher step uses one denoiser call and two corrector calls. <a href="https://sunovivid.github.io/correction-training/paper.pdf#page=9">Distillation experiment, Table 6</a></p>

  <p>The first and last rows use the same architecture and sampling schedule. The student comes close to the teacher’s sample quality. All the work of correcting predictions now happens when we make its training targets.</p>

</section>
</div>

<script>
(() => {
  const reduced = matchMedia('(prefers-reduced-motion: reduce)').matches;
  const figures = document.querySelectorAll('.ct .ct-seq');
  figures.forEach(root => {
    const video = root.querySelector('video');
    const beats = Array.from(root.querySelectorAll('.ct-beat'));
    const bars = Array.from(root.querySelectorAll('.ct-rail button'));
    const counter = root.querySelector('.ct-count');
    const prev = root.querySelector('.ct-prev');
    const next = root.querySelector('.ct-next');
    const replay = root.querySelector('.ct-repeat');
    const start = beats.map(el => Number(el.dataset.from));
    const end = beats.map(el => Number(el.dataset.to));
    let current = 0, frame = 0, shown = false, waiting = false, held = true;
    let auto = !reduced, dwell = 0, inView = false;
    const lastFrame = i => Math.min(video.duration || end[i], end[i]) - 1/30;
    video.muted = true;
    video.controls = false;
    root.classList.add('ct-ready');
    function draw() {
      const progress = held ? 1 : Math.max(0, Math.min(1,
        (video.currentTime - start[current]) / (end[current] - start[current])));
      bars[current].firstElementChild.style.transform = 'scaleX(' + progress + ')';
      root.dataset.playing = String(!video.paused);
    }
    function stop() {
      cancelAnimationFrame(frame);
      video.pause();
      draw();
    }
    function follow() {
      clearTimeout(dwell);
      if (!auto || !inView || current+1 === beats.length) return;
      const seconds = end[current] - start[current];
      const delay = Math.max(1750, 1000 * (8 - seconds));
      dwell = setTimeout(() => {
        if (auto && inView && held) show(current+1, true, true);
      }, delay);
    }
    function hold() {
      held = true;
      stop();
      video.currentTime = lastFrame(current);
      follow();
    }
    function tick() {
      cancelAnimationFrame(frame);
      if (!video.seeking && video.currentTime >= lastFrame(current)) {
        hold();
        return;
      }
      draw();
      if (!video.paused) frame = requestAnimationFrame(tick);
    }
    function play() {
      waiting = false;
      held = false;
      video.play().catch(err => {
        if (err.name !== 'AbortError') draw();
      });
    }
    function show(i, run, advance = false) {
      if (i < 0 || i >= beats.length) return;
      stop();
      clearTimeout(dwell);
      auto = advance;
      current = i;
      held = false;
      waiting = false;
      shown = true;
      root.dataset.step = String(i+1);
      beats.forEach((b,j) => {
        b.setAttribute('aria-hidden', String(i !== j));
        bars[j].setAttribute('aria-current',String(i === j));
        bars[j].firstElementChild.style.transform = 'scaleX(' + (j < i ? 1 : 0) + ')';
      });
      counter.textContent = (i+1) + ' / ' + beats.length;
      prev.disabled = i === 0;
      next.disabled = i === beats.length - 1;
      if (!run) return hold();
      video.currentTime = start[i];
      play();
      draw();
    }
    function select(i) { show(i, !reduced); }
    prev.addEventListener('click', () => select(current-1));
    next.addEventListener('click', () => select(current+1));
    replay.addEventListener('click', () => show(current,true));
    bars.forEach((b,i) => b.addEventListener('click', () => show(i,true)));
    function toggle() {
      auto = false;
      clearTimeout(dwell);
      if (!shown || held) return show(current,true);
      if (video.paused) play();
      else { waiting = false; stop(); }
    }
    const stage = root.querySelector('.ct-stage');
    stage.addEventListener('click',toggle);
    root.addEventListener('keydown',e => {
      if (e.altKey || e.metaKey || e.ctrlKey || e.shiftKey) return;
      if (e.key === 'ArrowLeft') select(current-1);
      else if (e.key === 'ArrowRight') select(current+1);
      else if (e.key === 'Home') select(0);
      else if (e.key === 'End') select(beats.length-1);
      else if (e.key.toLowerCase() === 'r') show(current,true);
      else return;
      e.preventDefault();
    });
    video.addEventListener('playing',tick);
    video.addEventListener('pause',draw);
    video.addEventListener('ended',hold);
    document.addEventListener('visibilitychange', () => {
      if (document.hidden) {
        clearTimeout(dwell);
        if (!video.paused) { waiting = true; stop(); }
      } else if (inView) {
        if (waiting) play();
        else if (held) follow();
      }
    });
    video.addEventListener('seeked',draw);
    video.addEventListener('error',() => {
      auto = false; clearTimeout(dwell);
      root.classList.remove('ct-ready');
      root.classList.add('ct-error');
      beats.forEach(b=>b.removeAttribute('aria-hidden'));
    });
    if ('IntersectionObserver' in window) {
      const observer = new IntersectionObserver(([entry]) => {
        if (root.classList.contains('ct-error')) return;
        inView = entry.intersectionRatio >= .38;
        if (inView) {
          if (!shown) show(0,!reduced,!reduced);
          else if (waiting) play();
          else if (held) follow();
        } else {
          clearTimeout(dwell);
          if (!video.paused) { waiting = true; stop(); }
        }
      },{threshold:[0,.38]});
      observer.observe(root);
    } else select(0);
  });
})();
</script>
