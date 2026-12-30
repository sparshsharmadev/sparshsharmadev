<p align="center">
  <img src="./lunation.svg" width="100%" alt="">
</p>

<h1 align="center">Sparsh Sharma</h1>

<p align="center">
  I build chat apps and tools for local AI.<br>
  <a href="https://sparshsharma.lol/">Portfolio</a> · <a href="https://sparshsharma.lol/reference">Experiments</a> · <a href="https://sparshsharma.lol/resume">Résumé</a> · <a href="mailto:sparshsharmadev@gmail.com">Email</a>
</p>

<br>

### 01　[Syzweft](https://github.com/sparshsharmadev/syzweft)

<sub>MESSAGING　 /　 RUST　 /　 ANDROID + DESKTOP</sub>

I opened a 170.5 MB video I’d sent and watched my own messenger download it again.

Syzweft now keeps an encrypted original on the device. Drag the playhead to the last few seconds and the player reads just that part of the file. You can try it in airplane mode, even after restarting the app.

[Download the preview](https://syzweft.web.app/downloads.html)　·　[How playback works](https://sparshsharma.lol/blog/syzweft)

---

### 02　[Manshverse](https://github.com/sparshsharmadev/manshverse-web)

<sub>MODEL ROUTING　 /　 REACT　 /　 WEB + ANDROID</sub>

Manshverse picks a model for each message. Sometimes the model that gets the question isn’t the one that answers.

If GPT-OSS tries to call a tool that’s switched off, the server can retry with Qwen. The `X-Manshverse-Model` header tells the app whose name to show under the reply.

[Try the router](https://sparshsharma.lol/case-manshverse#router)　·　[Read the walkthrough](https://sparshsharma.lol/blog/building-ai-routing-engine)　·　[Android source](https://github.com/sparshsharmadev/manshverse-app)

---

### 03　[Avacadooh](https://github.com/sparshsharmadev/avacadooh)

<sub>LOCAL AI　 /　 RUST + C++　 /　 WINDOWS + LINUX</sub>

Which model will fit on this laptop? I wanted an answer before downloading several gigabytes.

Avacadooh checks the hardware, estimates which models will fit and runs them locally through Ollama. When you switch, it asks Ollama to unload the previous model to free up memory.

[Desktop downloads](https://avacadooh.web.app/)　·　[Inside the app](https://sparshsharma.lol/case-avacadooh)

---

### 04　[Edge cases](https://sparshsharma.lol/reference)

<sub>INTERACTIVE NOTES　 /　 JAVASCRIPT　 /　 BROWSER + NODE.JS</sub>

I took one 20-byte message and tested all 524,288 ways to split it across network reads. A parser that rewrote line endings on each chunk split it into two messages exactly half the time.

[Move the cut by one byte](https://sparshsharma.lol/reference/sse-line-endings)　·　[Explore all five experiments](https://sparshsharma.lol/reference)

---

I’m a computer science student from Bengaluru and a technical co-lead at [bits&bytes Bengaluru](https://bangalore.gobitsnbytes.org/team). I like spotting planes. A geography question led me to build [a daylight simulator to find the midnight sun](https://sparshsharma.lol/blog/midnight-sun).

Open to remote frontend or full-stack internships and small freelance projects. [Get in touch](mailto:sparshsharmadev@gmail.com).
