# Lumina · Windows Résumé Builder

Turn career notes or an existing CV into a résumé you can save as an A4 PDF. Pick from 16 templates, preview your pages side by side, and use optional on-device AI to organize or refine your draft. You can start without an account or an API key.

**[Download Lumina for Windows (x64)](https://github.com/JPEG111/Lumina-Releases/releases/latest)** · [Minimum requirements](#minimum-requirements)

![Lumina on Windows with the template sidebar, a two-page résumé preview, and PDF export controls](docs/images/editor-preview.png)

*The Modern Professional template with Lumina’s sample résumé.*

## Make your first résumé

1. Download and run the Windows installer, then open **Lumina** from the Start menu. The installer is unsigned.
2. Select **Paste Text** and add your CV or career notes. Choose **Keep text as pasted** to preserve your wording and line breaks, or **Structure with AI** to create a draft with sections for work experience, education, and skills.
3. Pick a template and review each page. Use **Save** to keep an editable draft or **Export PDF** to create an A4 PDF with clickable links.

<p align="center">
  <img src="docs/images/paste-options.png" alt="Lumina’s Paste Text dialog showing Structure with AI and Keep text as pasted" width="650">
</p>

To try the editor first, select **Open sample**. You can switch templates, zoom in, or open the preview full screen.

## Minimum requirements

The installer is for Windows 10 22H2 or Windows 11 on an x64 PC. Lumina 1.1.0 was tested on Windows 11 x64. [Electron compatibility](https://www.electronjs.org/blog/windows-7-to-8-1-deprecation-notice) · [Ollama for Windows](https://docs.ollama.com/windows#system-requirements)

| | Editor and PDF export | Optional local AI |
| --- | --- | --- |
| Memory | 4 GB RAM estimated minimum. 8 GB recommended. | Start with 16 GB RAM. Larger models and longer inputs can need more. |
| Free storage | Allow 1 GB for Lumina and its installer. | Allow about 15 GB for Lumina, Ollama, and one recommended model. |
| Graphics | Integrated graphics are sufficient. | A compatible GPU can speed up generation. CPU-only generation may take longer. |

These are planning figures. Actual AI performance depends on your hardware, the Gemma model, and the length of the résumé. An internet connection is needed to download the installer, set up a model, and receive updates. [Gemma model sizes](https://ollama.com/library/gemma4/tags)

## Set up local AI

Open **Local AI** in the sidebar. Lumina checks your PC, lists compatible installed models, and recommends a Gemma model. To choose a model you already have, use **Model to use**. If needed, choose **Get Ollama**, install it, then return to Lumina and select **Run diagnostics**. Select **Set Up Recommended Model** to download the model. Once it’s ready, use **Structure with AI** or **Edit with AI**. Your résumé text is processed on your PC.

Lumina shows the update check and live download progress in the editor. Open **Updates** in the sidebar to see the installed version, check manually, or choose **Restart to update** after a download. In version 1.1.0, the update controls are in **Local AI**.
