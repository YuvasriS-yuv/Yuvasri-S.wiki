<html>
<body>
<!--StartFragment--><html><head></head><body><h1>ComicCraft — AI Comic Story Creator</h1><p><strong>CosmicCraft-AI-Comic-Story-Creator-Using-Gemini-Models</strong></p><p>ComicCraft is a Generative AI-based web application that converts a simple story idea into a <strong>five-panel comic</strong>.</p><p>The application uses <strong>Google Gemini models</strong> to generate the comic story, panel outline, captions, narration, and dialogue. It uses <strong>Stable Diffusion through Hugging Face Diffusers</strong> to generate images for each panel. The completed comic is displayed in the browser and can also be exported as a PDF.</p><hr><h2>1. Project Overview</h2><p>ComicCraft combines Generative AI, image generation, and web technologies to automatically create comic stories.</p><p>The user provides:</p><ul><li><p>Story idea</p></li><li><p>Character name</p></li><li><p>Setting</p></li><li><p>Tone</p></li><li><p>Art style</p></li></ul><p>ComicCraft then:</p><ol><li><p>Generates a five-panel story outline using Gemini.</p></li><li><p>Generates narration, captions, and dialogue.</p></li><li><p>Creates an image prompt for each panel.</p></li><li><p>Generates panel images using Stable Diffusion.</p></li><li><p>Displays all five panels in the web browser.</p></li><li><p>Creates a downloadable PDF comic.</p></li></ol><hr><h2>2. How ComicCraft Works</h2><h3>Step 1 — Story Outline</h3><p>Google Gemini generates a structured five-panel outline based on the user's story idea.</p><p>Each panel contains information such as:</p><ul><li><p>Scene description</p></li><li><p>Characters</p></li><li><p>Action</p></li><li><p>Image prompt</p></li></ul><h3>Step 2 — Story Generation</h3><p>Gemini expands the outline by generating:</p><ul><li><p>Captions</p></li><li><p>Narration</p></li><li><p>Dialogue</p></li><li><p>Panel descriptions</p></li></ul><h3>Step 3 — Image Generation</h3><p>Stable Diffusion generates an image for each comic panel using the image prompt.</p><p>The generated images are stored inside:</p><pre><code class="language-text">static/panels/
</code></pre><p>For testing without downloading the Stable Diffusion model, the application can use placeholder images.</p><h3>Step 4 — Comic Layout</h3><p>The five generated panels are arranged into a comic layout.</p><h3>Step 5 — PDF Export</h3><p>The final comic is converted into a PDF using FPDF2 and stored inside:</p><pre><code class="language-text">static/exports/
</code></pre><p>The user can download the generated comic from the web interface.</p><hr><h2>3. Technology Stack</h2>
Technology | Purpose
-- | --
Python | Main programming language
FastAPI | Backend web framework
Jinja2 | HTML template rendering
Google Gemini | Story and text generation
  |  

</body></html><!--EndFragment-->
</body>
</html>