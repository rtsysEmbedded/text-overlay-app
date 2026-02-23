<script>
  import { onMount } from 'svelte';

  let deferredPrompt = null;
  let showInstallBanner = false;

  onMount(() => {
    window.addEventListener("beforeinstallprompt", (e) => {
      e.preventDefault();
      deferredPrompt = e;
      showInstallBanner = true;
    });
    window.addEventListener("appinstalled", () => {
      showInstallBanner = false;
    });
  });

  async function installApp() {
    if (!deferredPrompt) return;
    deferredPrompt.prompt();
    const { outcome } = await deferredPrompt.userChoice;
    deferredPrompt = null;
    if (outcome === "accepted") showInstallBanner = false;
  }

  let imageFile = null;
  let imagePreview = null;
  let text = '';
  let resultDataUrl = null;
  let canvas;
  let isDragging = false;

  // Text style options
  let fontSize = 48;
  let fontFamily = 'Impact';
  let textColor = '#ffffff';
  let strokeColor = '#000000';
  let strokeWidth = 3;
  let textPosition = 'bottom';
  let textAlign = 'center';
  let opacity = 1;
  let bgColor = 'transparent';
  let bgOpacity = 0.5;
  let bold = false;
  let italic = false;

  function handleFileInput(e) {
    const file = e.target.files[0];
    loadImage(file);
  }

  function handleDrop(e) {
    e.preventDefault();
    isDragging = false;
    const file = e.dataTransfer.files[0];
    if (file && file.type.startsWith('image/')) {
      loadImage(file);
    }
  }

  function loadImage(file) {
    if (!file) return;
    imageFile = file;
    const reader = new FileReader();
    reader.onload = (e) => {
      imagePreview = e.target.result;
      resultDataUrl = null;
    };
    reader.readAsDataURL(file);
  }

  function generateImage() {
    if (!imagePreview || !text.trim()) return;

    const img = new Image();
    img.onload = () => {
      const c = canvas;
      c.width = img.width;
      c.height = img.height;
      const ctx = c.getContext('2d');

      ctx.drawImage(img, 0, 0);

      const scaledFontSize = Math.max(img.width, img.height) * (fontSize / 1000);

      let fontStr = '';
      if (italic) fontStr += 'italic ';
      if (bold) fontStr += 'bold ';
      fontStr += `${scaledFontSize}px "${fontFamily}"`;
      ctx.font = fontStr;
      ctx.globalAlpha = opacity;

      let x;
      if (textAlign === 'center') x = img.width / 2;
      else if (textAlign === 'left') x = img.width * 0.05;
      else x = img.width * 0.95;

      const lines = text.split('\n');
      const lineHeight = scaledFontSize * 1.2;
      const totalHeight = lines.length * lineHeight;

      let y;
      if (textPosition === 'top') y = scaledFontSize + img.height * 0.05;
      else if (textPosition === 'middle') y = (img.height - totalHeight) / 2 + scaledFontSize;
      else y = img.height - totalHeight - img.height * 0.05 + scaledFontSize;

      ctx.textAlign = textAlign;
      ctx.textBaseline = 'alphabetic';

      // Background
      if (bgColor !== 'transparent') {
        ctx.globalAlpha = bgOpacity;
        ctx.fillStyle = bgColor;
        const maxWidth = lines.reduce((acc, line) => Math.max(acc, ctx.measureText(line).width), 0);
        const padX = scaledFontSize * 0.4;
        const padY = scaledFontSize * 0.2;
        let bx = textAlign === 'center' ? x - maxWidth / 2 - padX
                 : textAlign === 'left' ? x - padX
                 : x - maxWidth - padX;
        ctx.fillRect(bx, y - scaledFontSize - padY, maxWidth + padX * 2, totalHeight + padY * 2);
        ctx.globalAlpha = opacity;
      }

      lines.forEach((line, i) => {
        const ly = y + i * lineHeight;
        if (strokeWidth > 0) {
          ctx.strokeStyle = strokeColor;
          ctx.lineWidth = strokeWidth * (scaledFontSize / 48);
          ctx.lineJoin = 'round';
          ctx.strokeText(line, x, ly);
        }
        ctx.fillStyle = textColor;
        ctx.fillText(line, x, ly);
      });

      resultDataUrl = c.toDataURL('image/png');
    };
    img.src = imagePreview;
  }

  function downloadImage() {
    if (!resultDataUrl) return;
    const a = document.createElement('a');
    a.href = resultDataUrl;
    a.download = 'text-overlay.png';
    a.click();
  }

  $: if (imagePreview && text) {
    // Auto-preview on change
  }
</script>

<svelte:head>
  <title>TextStamp — Text Over Image</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Crimson+Pro:ital,wght@0,400;0,600;1,400&display=swap" rel="stylesheet" />
</svelte:head>

<canvas bind:this={canvas} style="display:none"></canvas>

{#if showInstallBanner}
<div class="install-banner">
  <span>📲 Install TextStamp on your device!</span>
  <button on:click={installApp}>Install</button>
  <button class="dismiss" on:click={() => showInstallBanner = false}>✕</button>
</div>
{/if}

<main>
  <header>
    <h1>TEXT<span class="accent">STAMP</span></h1>
    <p class="subtitle">Drop your image. Add your words. Download instantly.</p>
  </header>

  <div class="workspace">
    <!-- Left panel: controls -->
    <aside class="controls">
      <section class="upload-zone"
        class:dragging={isDragging}
        on:dragover|preventDefault={() => isDragging = true}
        on:dragleave={() => isDragging = false}
        on:drop={handleDrop}
        role="region"
        aria-label="Image upload area"
      >
        {#if imagePreview}
          <div class="thumb-wrap">
            <img src={imagePreview} alt="Uploaded" class="thumb" />
            <label class="change-btn">
              Change Photo
              <input type="file" accept="image/*" on:change={handleFileInput} style="display:none" />
            </label>
          </div>
        {:else}
          <label class="drop-label">
            <div class="drop-icon">⬆</div>
            <span>Drop image here or click to browse</span>
            <input type="file" accept="image/*" on:change={handleFileInput} style="display:none" />
          </label>
        {/if}
      </section>

      <section class="text-input-section">
        <label>Your Text
          <textarea bind:value={text} placeholder="Enter text here…&#10;Multiline supported!" rows="3"></textarea>
        </label>
      </section>

      <section class="style-grid">
        <div class="style-row">
          <label>Font
            <select bind:value={fontFamily}>
              <option>Impact</option>
              <option>Arial Black</option>
              <option>Georgia</option>
              <option>Courier New</option>
              <option>Bebas Neue</option>
              <option>Comic Sans MS</option>
              <option>Verdana</option>
              <option>Times New Roman</option>
            </select>
          </label>
          <label>Size
            <input type="range" min="20" max="150" bind:value={fontSize} />
            <span class="val">{fontSize}</span>
          </label>
        </div>

        <div class="style-row">
          <label>Text Color
            <input type="color" bind:value={textColor} />
          </label>
          <label>Stroke Color
            <input type="color" bind:value={strokeColor} />
          </label>
          <label>Stroke Width
            <input type="range" min="0" max="15" bind:value={strokeWidth} />
            <span class="val">{strokeWidth}</span>
          </label>
        </div>

        <div class="style-row">
          <label>Position
            <select bind:value={textPosition}>
              <option value="top">Top</option>
              <option value="middle">Middle</option>
              <option value="bottom">Bottom</option>
            </select>
          </label>
          <label>Align
            <select bind:value={textAlign}>
              <option value="left">Left</option>
              <option value="center">Center</option>
              <option value="right">Right</option>
            </select>
          </label>
        </div>

        <div class="style-row">
          <label>Opacity
            <input type="range" min="0.1" max="1" step="0.05" bind:value={opacity} />
            <span class="val">{Math.round(opacity * 100)}%</span>
          </label>
          <label class="checkbox-label">
            <input type="checkbox" bind:checked={bold} /> Bold
          </label>
          <label class="checkbox-label">
            <input type="checkbox" bind:checked={italic} /> Italic
          </label>
        </div>

        <div class="style-row">
          <label>BG Color
            <select bind:value={bgColor}>
              <option value="transparent">None</option>
              <option value="#000000">Black</option>
              <option value="#ffffff">White</option>
              <option value="#ff0000">Red</option>
              <option value="#0000ff">Blue</option>
            </select>
          </label>
          {#if bgColor !== 'transparent'}
          <label>BG Opacity
            <input type="range" min="0.1" max="1" step="0.05" bind:value={bgOpacity} />
            <span class="val">{Math.round(bgOpacity * 100)}%</span>
          </label>
          {/if}
        </div>
      </section>

      <button class="generate-btn" on:click={generateImage} disabled={!imagePreview || !text.trim()}>
        Generate Image
      </button>
    </aside>

    <!-- Right panel: result -->
    <div class="result-panel">
      {#if resultDataUrl}
        <div class="result-wrap">
          <img src={resultDataUrl} alt="Result" class="result-img" />
          <button class="download-btn" on:click={downloadImage}>
            ⬇ Download PNG
          </button>
        </div>
      {:else}
        <div class="empty-result">
          {#if !imagePreview}
            <p>Upload an image to get started</p>
          {:else if !text.trim()}
            <p>Enter some text and hit Generate</p>
          {:else}
            <p>Hit <strong>Generate Image</strong> to preview</p>
          {/if}
        </div>
      {/if}
    </div>
  </div>
</main>

<style>
  :global(*, *::before, *::after) { box-sizing: border-box; margin: 0; padding: 0; }
  :global(body) {
    background: #0f0f0f;
    color: #e8e4dc;
    font-family: 'Crimson Pro', Georgia, serif;
    min-height: 100vh;
  }

  main {
    max-width: 1200px;
    margin: 0 auto;
    padding: 2rem 1.5rem 4rem;
  }

  header {
    text-align: center;
    margin-bottom: 3rem;
  }

  h1 {
    font-family: 'Bebas Neue', 'Impact', sans-serif;
    font-size: clamp(3rem, 8vw, 6rem);
    letter-spacing: 0.08em;
    line-height: 1;
    color: #e8e4dc;
  }

  .accent {
    color: #e8403a;
  }

  .subtitle {
    margin-top: 0.5rem;
    font-size: 1.1rem;
    color: #888;
    font-style: italic;
  }

  .workspace {
    display: grid;
    grid-template-columns: 380px 1fr;
    gap: 2rem;
    align-items: start;
  }

  @media (max-width: 768px) {
    .workspace { grid-template-columns: 1fr; }
  }

  /* Controls */
  .controls {
    display: flex;
    flex-direction: column;
    gap: 1.2rem;
  }

  section {
    background: #1a1a1a;
    border: 1px solid #2a2a2a;
    border-radius: 4px;
    padding: 1.2rem;
  }

  /* Upload */
  .upload-zone {
    border: 2px dashed #333;
    transition: border-color 0.2s;
    cursor: pointer;
    text-align: center;
  }

  .upload-zone.dragging {
    border-color: #e8403a;
    background: #1f1010;
  }

  .drop-label {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.7rem;
    cursor: pointer;
    padding: 1.5rem 1rem;
    color: #666;
    font-size: 0.95rem;
  }

  .drop-icon {
    font-size: 2rem;
    color: #e8403a;
  }

  .thumb-wrap {
    position: relative;
  }

  .thumb {
    width: 100%;
    max-height: 200px;
    object-fit: contain;
    border-radius: 2px;
    display: block;
  }

  .change-btn {
    display: block;
    margin-top: 0.7rem;
    text-align: center;
    cursor: pointer;
    font-size: 0.85rem;
    color: #888;
    text-decoration: underline;
  }

  /* Text input */
  .text-input-section label {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
    font-size: 0.85rem;
    color: #888;
    text-transform: uppercase;
    letter-spacing: 0.08em;
  }

  textarea {
    background: #0f0f0f;
    border: 1px solid #333;
    border-radius: 3px;
    color: #e8e4dc;
    font-family: inherit;
    font-size: 1rem;
    padding: 0.7rem;
    resize: vertical;
    transition: border-color 0.2s;
  }

  textarea:focus {
    outline: none;
    border-color: #e8403a;
  }

  /* Style grid */
  .style-grid {
    display: flex;
    flex-direction: column;
    gap: 1rem;
  }

  .style-row {
    display: flex;
    gap: 1rem;
    align-items: flex-end;
    flex-wrap: wrap;
  }

  .style-row label {
    display: flex;
    flex-direction: column;
    gap: 0.3rem;
    font-size: 0.78rem;
    color: #888;
    text-transform: uppercase;
    letter-spacing: 0.07em;
    flex: 1;
    min-width: 80px;
  }

  select, input[type="range"] {
    background: #0f0f0f;
    border: 1px solid #333;
    color: #e8e4dc;
    padding: 0.3rem 0.5rem;
    border-radius: 3px;
    font-family: inherit;
    font-size: 0.9rem;
    width: 100%;
  }

  input[type="color"] {
    width: 100%;
    height: 34px;
    border: 1px solid #333;
    border-radius: 3px;
    padding: 2px;
    background: #0f0f0f;
    cursor: pointer;
  }

  .val {
    font-size: 0.75rem;
    color: #666;
  }

  .checkbox-label {
    flex-direction: row !important;
    align-items: center !important;
    gap: 0.4rem !important;
    font-size: 0.85rem !important;
    color: #aaa !important;
  }

  .checkbox-label input { width: auto; }

  /* Buttons */
  .generate-btn {
    font-family: 'Bebas Neue', Impact, sans-serif;
    font-size: 1.4rem;
    letter-spacing: 0.1em;
    background: #e8403a;
    color: #fff;
    border: none;
    border-radius: 3px;
    padding: 0.8rem 1.5rem;
    cursor: pointer;
    width: 100%;
    transition: background 0.2s, transform 0.1s;
  }

  .generate-btn:hover:not(:disabled) { background: #c42e28; transform: translateY(-1px); }
  .generate-btn:active:not(:disabled) { transform: translateY(0); }
  .generate-btn:disabled { opacity: 0.4; cursor: not-allowed; }

  /* Result panel */
  .result-panel {
    position: sticky;
    top: 1.5rem;
  }

  .empty-result {
    background: #1a1a1a;
    border: 1px dashed #2a2a2a;
    border-radius: 4px;
    display: flex;
    align-items: center;
    justify-content: center;
    min-height: 400px;
    color: #444;
    font-style: italic;
    font-size: 1.1rem;
    text-align: center;
    padding: 2rem;
  }

  .result-wrap {
    display: flex;
    flex-direction: column;
    gap: 1rem;
  }

  .result-img {
    width: 100%;
    border-radius: 4px;
    display: block;
    box-shadow: 0 8px 40px rgba(0,0,0,0.6);
  }

  .download-btn {
    font-family: 'Bebas Neue', Impact, sans-serif;
    font-size: 1.4rem;
    letter-spacing: 0.1em;
    background: transparent;
    color: #e8e4dc;
    border: 2px solid #e8e4dc;
    border-radius: 3px;
    padding: 0.7rem 1.5rem;
    cursor: pointer;
    width: 100%;
    transition: background 0.2s, color 0.2s;
  }

  .download-btn:hover { background: #e8e4dc; color: #0f0f0f; }

  /* Install banner */
  :global(.install-banner) {
    position: fixed;
    bottom: 0;
    left: 0;
    right: 0;
    background: #e8403a;
    color: white;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 1rem;
    padding: 0.9rem 1.5rem;
    z-index: 999;
    font-family: 'Crimson Pro', Georgia, serif;
    font-size: 1rem;
  }
  :global(.install-banner button) {
    background: white;
    color: #e8403a;
    border: none;
    border-radius: 3px;
    padding: 0.4rem 1rem;
    font-weight: bold;
    cursor: pointer;
    font-size: 0.9rem;
  }
  :global(.install-banner button.dismiss) {
    background: transparent;
    color: white;
    font-size: 1.1rem;
    padding: 0.2rem 0.5rem;
  }
</style>
