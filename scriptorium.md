---
layout: post
title: "Scriptorium"
permalink: /scriptorium
project: true   # project pages get the Yinit drop cap, like blog posts
author: William
---

A fancy and sophisticated obsidian configuration for the typographically inclined

<div style="display:flex;align-items:center;gap:0.65rem;margin:1.5rem 0 0.5rem;">
  <label style="display:flex;align-items:center;gap:0.55rem;cursor:pointer;"><input type="checkbox" id="scriptorium-fancy-toggle" class="ink-check"> <strong>Fancy mode</strong></label>
</div>
<figure style="margin:1rem 0 2rem;">
  <a id="scriptorium-preview-link" href="{{ '/assets/images/scriptorium-normal-type.png' | relative_url }}?v={{ site.time | date: '%s' }}"><img id="scriptorium-preview" src="{{ '/assets/images/scriptorium-normal-type.png' | relative_url }}?v={{ site.time | date: '%s' }}" data-fancy="{{ '/assets/images/scriptorium-fancy-type.png' | relative_url }}?v={{ site.time | date: '%s' }}" data-normal="{{ '/assets/images/scriptorium-normal-type.png' | relative_url }}?v={{ site.time | date: '%s' }}" alt="Scriptorium in Obsidian with Fancy mode off: centered small-cap headings, bordered quotations and a Yinit drop cap, in light mode." width="1058" height="1199" style="display:block;width:100%;height:auto;"></a>
  <figcaption id="scriptorium-preview-caption" aria-live="polite" style="font-size:0.85em;text-align:center;margin-top:0.75rem;">Fancy mode off — centered small-cap headings, bordered quotations and a Yinit drop cap. Captured in Obsidian, light mode.</figcaption>
</figure>
<script src="{{ '/assets/scriptorium-preview.js' | relative_url }}?v={{ site.time | date: '%s' }}" defer></script>
<noscript><p><a href="{{ '/assets/images/scriptorium-normal-type.png' | relative_url }}?v={{ site.time | date: '%s' }}">View the compact style</a></p></noscript>

Bookish serif typography, warm paper, centered small-cap headings, italic subtitles, ornamental Yinit drop caps, and floral scene breaks. Includes the Typewriter theme, a custom manuscript stylesheet, and writing plugins.

<a href="{{ '/assets/downloads/Scriptorium.zip' | relative_url }}?v=03456877" download>Download the Obsidian configuration</a>

[Instructions for agents]({{ '/assets/downloads/Scriptorium-Agents.txt' | relative_url }})

### Lagrange

<figure style="margin:1rem 0 1.5rem;">
  <video controls muted loop playsinline preload="none" poster="{{ '/assets/images/lagrange-poster.png' | relative_url }}?v=lg063" width="1180" height="760" style="display:block;width:100%;height:auto;border:1px solid var(--border);" aria-label="Lagrange at work in Obsidian: the editor with the title, the subtitle and its rule and a drop cap; a typed request, the pen striking out and writing in handwriting, an equation drawn where it stands, code typed by a small typewriter, a diagram drawn into the note, and a reply with mathematics, code and a figure">
    <source src="{{ '/assets/images/lagrange.mp4' | relative_url }}?v=lg063" type="video/mp4">
    <a href="{{ '/assets/images/lagrange.gif' | relative_url }}?v=lg063">Watch Lagrange at work (GIF)</a>
  </video>
  <figcaption style="font-size:0.85em;text-align:center;margin-top:0.75rem;">Lagrange editing a note. Recorded in Obsidian with its offline demo, so you can try the same without an account. <a href="{{ '/assets/images/lagrange.gif' | relative_url }}?v=lg063">As a GIF</a>.</figcaption>
</figure>

Lagrange is Scriptorium's writing companion. Click the **pen-nib icon** to open it beside your note and type.

- **It answers and it edits.** A question gets an answer. A request for a change ("fix the grammar", "tighten the second paragraph", "add the equation for kinetic energy") is carried out in the note.
- **Edits are made by pen.** The old words are struck through and the new ones written in by hand where they will stand in the note, with a thin trail of ink behind the nib; a long edit is written for three lines and the rest set down at once. An equation is drawn symbol by symbol in its place. Code is typed on a small typewriter.
- **It keeps out of your way.** The handwriting is on the page itself, so it scrolls with the note, and the note stays where you were looking when the pen has finished. Click in the note or start typing and the pen stops at once, with the rest of its edits set down (or turn on **Let me edit while the pen writes** to write alongside it).
- **It draws diagrams.** Ask for a figure and Lagrange writes it into the note and the pen draws it line by line, its labels last: technical figures in TikZ (the TikZJax plugin), free-form sketches as Excalidraw drawings. The installers add both plugins, each from its own release. *New in 1.4.0.* Flowcharts, sequences, states, timelines and the like come as Mermaid diagrams, which Obsidian draws itself, and the pen draws them as one would by hand: a flowchart grows from its first box, each arrow and its label before the box it reaches. A Mermaid diagram can become a hand-drawn Excalidraw drawing that you then move about, and **Lagrange: Draw the diagram again** has the pen draw any diagram once more. *New in 1.5.0.* Scriptorium also repairs three faults of TikZJax while it runs, in the whole vault (a figure in a panel that stayed on its spinner, figures no longer drawn after one went wrong, an error shown only as a broken picture, now with what TeX said), without changing TikZJax's files; **Settings → Scriptorium → Repair TikZJax rendering** turns it off. *New in 1.4.1.*
- **The chat is typeset too.** Replies, and your own messages, show code with its colours and a copy button, mathematics, Mermaid and TikZ figures, as a note would; a figure that cannot be drawn shows its source and says why. *New in 1.4.0.* The list of edits under a reply now shows code, equations and diagrams the same way, where it used to show their source. *New in 1.4.3.* While a reply is still coming, inline mathematics is typeset as soon as each formula closes; and in the recording the thinking animations change with each request, as they do in the plugin. *New in 1.4.4.* A diagram a reply brings draws itself in ink. *New in 1.5.0.*
- **It listens.** Turn on **Settings → Lagrange → Voice** and you can dictate into the note (each phrase written in at the cursor when you pause; "new paragraph", "scratch that" and "stop listening" said aloud) or speak a message to Lagrange. What you say goes only to the transcription service you choose: OpenAI, or a Whisper of your own on your computer. *New in 1.5.0.*
- **Autocorrect, if you want it.** Turn on **Autocorrect as I write** and the pen corrects your slips of typing a moment after you make them, while you go on writing; never in code, mathematics or links, never the word you are typing, and one Undo takes a correction back. It asks your computer's spelling dictionary, or your model. Off unless you turn it on. *New in 1.5.0.*
- **Attach things.** Paste or drop a picture, a video or a file onto the panel and it goes with your message, in the form your provider takes. *New in 1.4.0.*
- **It writes what the page shows.** The handwriting has the words, not their Markdown marks, and a reply's edits may build on one another. *New in 1.3.1.*
- **Several pens at once.** When the edits of a request stand far enough apart on the page, up to three pens write them together; edits close together still take turns, and it is still one undo. *New in 1.3.0.*
- **It can look at the page.** Lagrange can ask to see the note as it is set (drop caps, alignment, margins, mathematics): a picture where your provider takes pictures, measurements in words everywhere. Only the part it asks for is sent, only to the provider you chose, and you can turn it off. *New in 1.3.0.*
- **Nothing is lost.** One Undo takes back all the edits of a request, and the arrows at the head of the panel undo and redo Lagrange's edits run by run, keeping anything you typed since. The small clock beside each of your messages rewinds the conversation, and the note, to that point.
- **Your model.** It uses your Claude subscription by default (through Claude Code), or a ChatGPT subscription (through Codex), an Anthropic or OpenAI API key, or a local model. Choose the model and how hard it thinks at the foot of the panel. **Demo (offline)** needs no account.

Lagrange sends the open note and your message to the provider you chose, only when you ask it something.

### Centred and right-aligned text

Centre a poem or set a signature to the right by putting it between two plain marker lines, `::: center` … `:::` (there are commands for it): every line stays a line, in Reading view, Live Preview and PDF. Aligned text takes no drop cap unless you ask for one, so a chapter can open with an epigraph in verse and still begin with its initial; and Lagrange centres verse by itself, its pen writing each line where it will stand. *New in 1.3.0.* A Mermaid diagram between the markers is centred too, in the editor as on the page. *Fixed in 1.7.1.*

### Drop caps

Chapters open with an ornamental Yinit initial. **Settings → Scriptorium → Drop cap** offers other sets (Goudy Initialen, Kanzlei, Deutsche Zierschrift, and the picture initials gwern.net made), a plain capital, or none, and one note can have its own: run **Scriptorium: Choose the drop cap for this note**. You can add your own set, images or a font of initials, with **Scriptorium: Add a set of drop caps**; one-colour images take the page's accent colour in the light and the dark theme. Lagrange can draw an initial for you (**Lagrange: Draw a drop cap**) through your Claude or ChatGPT subscription; drawing with OpenAI's image model is experimental. **Export to PDF** keeps the title and the drop caps. Drop caps, with the first line in small capitals, also show while you write, exactly where the page has them (*the default since 1.4.1*), and the initial is still the letter you typed; to have the editor plain, turn off **Settings → Scriptorium → Show drop caps while editing (Live Preview)**. A subtitle (`###### ` under the title) has its short rule in the editor too. *New in 1.4.1.* When the opening paragraph is shorter than its initial, a list after it now goes round the initial with its bullets clear of it, and anything else begins below it, in the editor, in Reading view and in PDF alike. *New in 1.4.5.* A list or a quotation after a short opening line stays clear of the initial in the editor and in Reading view, now also in a vault set up with an older Scriptorium and in Obsidian running in an older installer. *Fixed in 1.6.1.* A note now has one drop cap, on its first chapter opening; for one under every heading, turn on **Settings → Scriptorium → A drop cap under every heading**, or give the note the property `dropcap-every: true`. To keep the initial off one paragraph, put it between `::: nodropcap` and `:::`, or run **Scriptorium: No drop cap on this paragraph**. *New in 1.7.0.*

### A vault you already have

Scriptorium can be added to any vault, or to a folder of notes, in one step. In a Scriptorium vault run **Scriptorium: Set up another vault**; on Windows open the installer, choose the vault's folder and click **Set up**; on any system run <a href="{{ '/assets/downloads/Setup-Scriptorium-Vault.py' | relative_url }}?v=03456877-dp" download>Setup-Scriptorium-Vault.py</a> with Python (`python3 Setup-Scriptorium-Vault.py /path/to/vault`). Each shows what it will change before it changes anything. Your notes are not touched, your own plugins and settings are kept, and the vault's `.obsidian` folder is copied to a backup first.

### Syncing with Google Drive

**Scriptorium: Sync this vault with Google Drive** keeps a vault and a folder of your own Google Drive the same, in both directions and by itself: you sign in to Google in your browser, pick the folder in your Drive, look at what the first sync will do, and from then on the status bar says **Drive: synced** and the time. A change is synced about fifteen seconds after you stop writing, and Drive is checked once a minute, so work done on another computer comes down within a minute or so. *Quicker in 1.5.0.* **Retrieve a vault from Google Drive** brings a vault down to another computer, sets it up and keeps it in step from there. The work is done by [rclone](https://rclone.org), a free program made for this; if it is not on your computer, Scriptorium offers to download the official build and checks it against rclone's published SHA-256 before running it.

It is built not to lose anything: the first sync deletes nothing, a file changed on both sides keeps both versions, a Drive folder that has gone missing or a sudden mass deletion stops the sync and asks, and what a sync replaces on your computer is kept for thirty days. The sign-in is stored on your computer, outside every vault.

**Merging both sides.** When the two sides have drifted apart, **Scriptorium: Merge with Google Drive (keep everything from both sides)** brings them together without deleting anything: a file on one side only is copied to the other, a note that differs is merged line by line into one (the lines both versions share once, then this computer's lines and Drive's where they differ), and any other file that differs is kept twice. It shows what it will do before it starts, and keeps your computer's version of every merged note for thirty days. The first sync offers the same merge, and a setting can merge a note changed on two computers between syncs instead of keeping two copies. *New in 1.6.0.*

You sign in to Google in your browser, pick a folder of your Drive, and rclone keeps the vault and that folder in sync; the sign-in has been tested with Google and works. If something goes wrong, the window says what happened, the likely cause and what to do, and **Copy diagnostic report** gives a summary to paste with no password or token in it. It works in Obsidian on a computer (Windows, macOS, Linux). rclone is retiring the Google sign-in it shares among all its users during 2026, so the window also offers a client ID of your own and walks you through it ([README](https://github.com/william590y/scriptorium#the-sign-in-and-a-client-id-of-your-own)). Updating or setting up a vault again, by any of the installers, keeps its sync as it is: the sign-in, the Drive folder and its settings. If you used the Drive backup of 1.2.0 to 1.2.2, the README says [how to carry on from it](https://github.com/william590y/scriptorium#coming-from-the-older-google-drive-backup).

### Fancy mode

Fancy mode starts **off**, with centered small-cap section headings and bordered quotations. Turn it on for quiet italic quotations and justified openings. Both modes open chapters with an ornamental Yinit initial. Images are centred; to place one, add `left`, `right` or `center` before the size, as in `![[image.png|left|300]]`. Links are inked like the ones on this site. **Both modes use the same 1.45 line spacing.**

In Obsidian, go to **Settings → Scriptorium → Fancy mode**. You can also click the **feather icon**, click **Fancy mode: on/off** in the status bar, or use **Scriptorium: Toggle fancy mode** in the command palette. Your choice is remembered for that vault.

The preview switch above compares real screenshots of the two modes.

### Easy setup

Download the installer for your operating system. It checks for Obsidian and installs it if needed (also when an Obsidian you removed has left traces behind), installs or repairs the EB Garamond and Cormorant Garamond fonts (it checks each of the four faces, upright and italic, by itself), then creates a new Scriptorium vault with the Lorem Ipsum sample and opens it in Obsidian with its plugins turned on. The script installers also add the two community plugins that Lagrange draws diagrams with, TikZJax and Excalidraw: each is downloaded from its own GitHub release, pinned by SHA-256, and is not part of Scriptorium; if one cannot be downloaded the installer says which, and you can add it from **Settings → Community plugins → Browse**. Close Obsidian before you run it. If Obsidian was open, or is older than version 1.12, choose **Open folder as vault**, select the folder printed by the installer, and click **Trust author and enable plugins**. The notice "Excalidraw data.json was empty or unreadable", which a new vault sometimes showed on its first start with 1.4.0 and 1.4.1, is fixed; a vault that showed it needs no repair. *New in 1.4.2.*

- <a href="{{ '/assets/downloads/Scriptorium-Setup.exe' | relative_url }}?v=bc15e681" download>Windows installer</a> — open `Scriptorium-Setup.exe`, choose the vault folder and click **Install**. To update, choose your existing Scriptorium vault instead: the installer backs up its settings and updates it in place. To add Scriptorium to a vault of your own, choose that vault's folder and click **Set up**. If Windows says it protected your PC, choose **More info**, then **Run anyway**. Prefer a script? Use the <a href="{{ '/assets/downloads/Install-Scriptorium-Windows.cmd' | relative_url }}?v=03456877-dp" download>command-line installer</a>. The installer is built from its [source on GitHub](https://github.com/william590y/scriptorium) (GPL-3.0); see the [releases](https://github.com/william590y/scriptorium/releases) for checksums.
- <a href="{{ '/assets/downloads/Install-Scriptorium-macOS.command' | relative_url }}?v=03456877-dp" download>macOS installer</a> — run `bash ~/Downloads/Install-Scriptorium-macOS.command` in Terminal.
- <a href="{{ '/assets/downloads/Install-Scriptorium-Linux.sh' | relative_url }}?v=03456877-dp" download>Linux installer</a> — run `bash ~/Downloads/Install-Scriptorium-Linux.sh` in Terminal. Requires `curl` and `unzip`. New Linux installs use the official x86-64 or ARM64 AppImage and require AppImage support.

Restart any running Obsidian windows after installation so newly installed fonts are loaded. If headings ever stand in italics, a font is half installed (only the italic face of Cormorant Garamond is registered): run the installer again and it puts the missing face back; on Windows, `Scriptorium-Setup.exe --check-fonts` shows the state of each face.

### Manual setup

The download includes a Lorem Ipsum sample with a title, subtitle, quotation, and headers. Extract the ZIP and open its folder as a vault in Obsidian. Install **EB Garamond** and **Cormorant Garamond** for the intended typography, then open **Lorem Ipsum** in Reading view. Setup instructions are included. Enable the bundled community plugins to use the Fancy mode switch.
