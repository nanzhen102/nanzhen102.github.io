---
title: "LactobacillaceaeAI, part 1: getting the answers right"
date: 2026-11-29
---
Nanzhen Qiao, November 2026

<video controls autoplay muted playsinline loop preload="metadata" poster="lactobacillaceaeai-demo-poster.jpg" style="display:block;width:100%;max-width:560px;margin:1.2rem auto .4rem;border-radius:12px;border:1px solid var(--lightgray)" aria-label="Video: LactobacillaceaeAI answering two questions in the chat box">
<source src="lactobacillaceaeai-demo.mp4" type="video/mp4">
</video>

**Video.** *Lactobacillaceae*AI answering two questions in its live chat box (Figure 2): a real run, 30 November 2026, with the waits sped up.

## Summary

***Lactobacillaceae*AI** is a chat assistant that answers questions about *Lactobacillaceae* from a curated resource kept by [Nanzhen Qiao](https://nanzhen102.github.io) and [Michael Gänzle](https://apps.ualberta.ca/directory/person/mgaenzle). It runs on Claude Haiku 5.5 (Anthropic's fastest, cheapest model) with 21 tools. On 146 test questions, the same model scored **145 with the tools** and **51 without**; with tools, it rejected all 10 made-up species (4 without) and gave the right type strain 12 of 12 times (1 without).

## Motivation

In April 2020, [Zheng et al.](https://doi.org/10.1099/ijsem.0.004107) split *Lactobacillus* into 25 genera, 23 of them new, and merged *Leuconostocaceae* into *Lactobacillaceae*. The new genera follow whole-genome phylogeny, and each groups species with shared ecology and metabolism, so a name now tells you something about the organism. The change also renamed most of the species behind decades of probiotic, dairy and sourdough research: *L. casei* became *Lacticaseibacillus casei*, and *L. reuteri* became *Limosilactobacillus reuteri*.

A microbiologist's everyday questions cut across sources. What is this species called now? Is it homo- or heterofermentative? Which type strain and genome represent it? Where was it isolated? Each answer sits in a different place:

- [LPSN](https://doi.org/10.1099/ijsem.0.004332) is the authority for names, their status and type strains. Fermentation type, lifestyle and the choice of a type-strain genome lie outside its scope.
- [LactoTax](https://www.lactobacillus.ualberta.ca/), built by Sander Wuyts, translates old lactobacilli names into new ones. Its last update was on 2 April 2025.
- Fermentation type, lifestyle and isolation source are spread across reviews, original species descriptions and genome databases.

General AI offers one fluent answer instead, drawn from training data that may predate 2020 and often without sources. In a July study, 57 language models treated a made-up bacterial name as a real species in 33.6% of answers ([Münch et al. 2026](https://doi.org/10.1186/s13059-026-04207-7)).

**What is missing is one checked source for these facts, and an assistant that answers from it and shows where each fact comes from.** *Lactobacillaceae*AI is built to be that.

To see the difference, I asked three AIs the same question (Figure 1):

<style>
.f1{margin:1.4rem 0 .4rem;font-size:.86rem}
.f1-box{border:1px solid var(--lightgray);border-radius:12px;padding:.7rem .9rem;margin:0 0 .8rem;background:var(--light)}
.f1-box p{margin:0}
.f1-key{display:flex;flex-wrap:wrap;gap:.8rem;margin:0 0 .7rem;font-size:.76rem;color:var(--darkgray)}
.f1-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:.6rem}
.f1-c{border:1px solid var(--lightgray);border-radius:12px;padding:.6rem .75rem;background:var(--light);display:flex;flex-direction:column;gap:.35rem;line-height:1.45}
.f1-c.agent{border:1.5px solid var(--secondary)}
.f1-t{display:flex;justify-content:space-between;align-items:baseline;gap:.4rem}
.f1-t strong{font-size:.9rem}
.f1-sub{font-size:.72rem;color:var(--gray)}
.f1-a{font-size:.8rem;max-height:22rem;overflow:auto;padding-right:.2rem}
.f1-a p{margin:.2rem 0 .45rem}
.f1-a ul{margin:.2rem 0 .45rem;padding-left:1rem}
.f1-a li{margin:.15rem 0}
.f1 mark{border-radius:3px;padding:0 .12rem;color:inherit}
.f1 mark.bad{background:rgba(179,38,30,.16);box-shadow:inset 0 -2px 0 #b3261e}
.f1 mark.meh{background:rgba(154,103,0,.14);box-shadow:inset 0 -2px 0 #c48a00}
.f1-n{margin:auto 0 0;padding:.4rem 0 0;border-top:1px solid var(--lightgray);font-size:.76rem;color:var(--darkgray)}
.f1-n b.bad{color:#b3261e}.f1-n b.meh{color:#9a6700}
@media (max-width:760px){.f1-grid{grid-template-columns:1fr}.f1-a{max-height:none}}
</style>
<div class="f1" role="group" aria-label="Figure 1: the same question to Claude Opus 5.5, Google AI mode and LactobacillaceaeAI">
<div class="f1-box"><p><strong>Same question, three AIs.</strong> “Briefly summarize the genus/species info of <em>Lactobacillaceae</em>, limit within 200 words.”</p></div>
<div class="f1-key"><span><mark class="bad">red</mark> wrong</span><span><mark class="meh">amber</mark> vague, outdated or unsourced</span><span>unmarked: checked, correct</span></div>
<div class="f1-grid">
<div class="f1-c"><div class="f1-t"><strong>Claude Opus 5.5 <span style="font-weight:400">says</span></strong><span>⭐️</span></div><span class="f1-sub">Claude app · medium effort</span>
<div class="f1-a"><p>The family belongs to phylum Bacillota (formerly Firmicutes), class Bacilli, order Lactobacillales. Before 2020, the genus <em>Lactobacillus</em> alone held more than 260 species.</p>
<p>In 2020, Zheng et al. split <em>Lactobacillus</em> into 25 genera: an emended <em>Lactobacillus</em>, <em>Paralactobacillus</em>, and 23 new genera… The same paper merged the former family <em>Leuconostocaceae</em> (<em>Leuconostoc</em>, <em>Weissella</em>, <em>Oenococcus</em>, <em>Fructobacillus</em>) into <em>Lactobacillaceae</em>, <mark class="bad">along with <em>Pediococcus</em></mark>.</p>
<p><mark class="bad">A 2025 preprint puts the family at 36 genera with validly published names.</mark> <mark class="meh">New species are still being described regularly, many of them from plants and from the guts of insects…</mark></p>
<p>The genera fall roughly into homofermentative and heterofermentative groups, and their lifestyles range from free-living to strictly host-adapted…</p></div>
<p class="f1-n"><b class="bad">Wrong:</b> <em>Pediococcus</em> was already in the family; 37 genera are validly published, not 36. <b class="meh">Missing:</b> no species count. Unsure only of the genus count, and points to LPSN.</p></div>
<div class="f1-c"><div class="f1-t"><strong>Google AI mode <span style="font-weight:400">says</span></strong><span>⭐️</span></div><span class="f1-sub">web search</span>
<div class="f1-a"><p>The family <em>Lactobacillaceae</em> (phylum Bacillota) is the largest group of lactic acid bacteria, comprising <mark class="meh">over 35 validly published genera and 350+ species</mark>…</p>
<ul><li>2020 restructuring: split into 25 genera; <em>Leuconostocaceae</em> merged in. Newer genera like <em>Periweissella</em> were added subsequently.</li>
<li><em>Lactiplantibacillus</em> &amp; <em>Lacticaseibacillus</em>: nomadic, <mark class="bad">facultatively heterofermentative</mark> generalists (e.g., <mark class="meh"><em>L. plantarum</em>, <em>L. rhamnosus</em></mark>).</li>
<li><em>Limosilactobacillus</em> &amp; <em>Ligilactobacillus</em>: vertebrate gut-adapted.</li>
<li>Genomes ~1.2 to 4.9 Mb (<mark class="meh">32–63% GC</mark>), reflecting <mark class="bad">three evolutionary strategies: host-adapted, nomadic and free-living</mark>.</li></ul></div>
<p class="f1-n"><b class="bad">Wrong:</b> “facultatively heterofermentative” is the retired label (now homofermentative); there are five lifestyles, not three. <b class="meh">Vague:</b> 38 genera and 442 species; “<em>L.</em>” now means 8+ genera; lowest GC is 30%. No sources.</p></div>
<div class="f1-c agent"><div class="f1-t"><strong><em>Lactobacillaceae</em>AI <span style="font-weight:400">says</span></strong><span>⭐️⭐️⭐️</span></div><span class="f1-sub">Haiku 5.5 + tools</span>
<div class="f1-a"><p>The family <em>Lactobacillaceae</em> has 38 genera, 477 taxa (442 species and 35 subspecies), and 19 homofermentative genera, 18 heterofermentative genera and one genus without an assigned type. The family includes <em>Leuconostoc</em>, <em>Weissella</em> and <em>Fructobacillus</em>, since Zheng et al. 2020 merged <em>Leuconostocaceae</em> into it (<a href="https://doi.org/10.1099/ijsem.0.004107">10.1099/ijsem.0.004107</a>).</p>
<ul><li><mark class="meh">Species</mark> by fermentation type: 247 homofermentative, 229 heterofermentative, and one not yet assessed.</li>
<li>Largest genera: <em>Lactobacillus</em> (47 species, 56 taxa), <em>Limosilactobacillus</em> (37), <em>Companilactobacillus</em> (36), <em>Lacticaseibacillus</em> (36), <em>Levilactobacillus</em> (32).</li>
<li>Genus tree: 36 genera placed, from <em>Lactobacillus</em> to <em>Leuconostoc</em>; <em>Ca.</em> Gallilactobacillus and <em>Daquilactobacillus</em> not yet placed (Qiao 2025, <a href="https://doi.org/10.7939/83003">10.7939/83003</a>).</li>
<li>Fermentation types recorded per genus, following Qiao &amp; Gänzle 2026, Table 1 (<a href="https://doi.org/10.1016/j.fm.2025.104945">10.1016/j.fm.2025.104945</a>).</li></ul></div>
<p class="f1-n"><b class="meh">Minor:</b> 247/229/1 counts species and subspecies together. Every number matches the curated release, each with a source. No lifestyle summary.</p></div>
</div></div>
<p><strong>Figure 1.</strong> The same question, November 2026, one run each; answers shortened (…) where they ran long. Each claim checked against the curated release and LPSN. ⭐️⭐️⭐️ right, with sources · ⭐️ partly right. Google AI mode searches the web, so this is not a no-tools test.</p>

**Only *Lactobacillaceae*AI gave exact counts, each with a source, from data curated by *Lactobacillaceae* researchers and checked against LPSN.**

## The curated resource

The resource on my website covers **38 genera, 477 species and subspecies, and 307 old names**. Each name has its authority, DOI, type strain and type-strain genome; fermentation type, lifestyle and metabolism are recorded too (Figure 3; [nanzhen102.github.io/lactobacillaceae](https://nanzhen102.github.io/lactobacillaceae)). *Lactobacillaceae*AI answers only from it, and every answer comes with sources you can check!

✨✨👇 **Try it.** Click an example below, or ask your own question!

<style>
.lr-inline{display:flex;flex-direction:column;box-sizing:border-box;height:480px;max-width:640px;margin:1.2rem auto .4rem;padding:0 .9rem .6rem;background:var(--light);border:1px solid var(--lightgray);border-radius:14px;box-shadow:0 4px 18px rgba(0,0,0,.08)}
.lr-inline .lr-head{display:flex;align-items:center;gap:.25rem;padding:.8rem 0 .6rem;border-bottom:1px solid var(--lightgray)}
.lr-inline .lr-head strong{flex:1;font-size:.98rem}
.lr-inline .lr-head .lr-live{font-size:.7rem;color:var(--gray);margin-right:.3rem}
.lr-inline .lr-head .lr-live::before{content:"";display:inline-block;width:.45rem;height:.45rem;border-radius:50%;background:#2e7d4f;margin-right:.3rem;vertical-align:middle}
.lr-inline .lr-icon{width:2rem;height:2rem;border:0;border-radius:6px;background:none;color:var(--gray);cursor:pointer;font-size:1rem}
.lr-inline .lr-icon:hover{background:var(--highlight);color:var(--dark)}
.lr-inline .lr-log{flex:1;min-height:0;padding:.6rem 0}
.lr-inline .lr-foot{margin-top:.5rem;font-size:.75rem;color:var(--gray)}
.lr-inline .lr-logo{vertical-align:-3px;margin-right:.35rem;color:var(--secondary)}
@media (max-width:640px){.lr-inline{height:520px}}
</style>
<div class="lr-inline" data-lr-box data-endpoint="https://lactorador-api.onrender.com/api/ask" role="region" aria-label="Figure 2: the live LactobacillaceaeAI chat box">
<div class="lr-head"><strong><svg class="lr-logo" aria-hidden="true" viewBox="0 0 24 24" width="18" height="18"><rect x="0.5" y="9" width="11" height="6" rx="3" fill="currentColor"/><rect x="12.5" y="9" width="11" height="6" rx="3" fill="currentColor" opacity="0.7"/></svg><em>Lactobacillaceae</em>AI</strong><span class="lr-live">live</span><button type="button" class="lr-icon" data-lr-clear title="New chat" aria-label="New chat">↺</button></div>
<div class="lr-log" aria-live="polite"><div class="lr-msg lr-bot"><p><strong>Ask about any <em>Lactobacillaceae</em> species.</strong> Names, type strains, genomes, fermentation, lifestyle. Every answer cites its source.</p><p>Try:</p><p class="lr-examples"><button type="button" data-lr-q="What is Lactobacillus casei called now?">What is <em>Lactobacillus casei</em> called now?</button> <button type="button" data-lr-q="Is Lactobacillus reuteri homo- or heterofermentative, and who says so?">Is <em>Lactobacillus reuteri</em> homo- or heterofermentative, and who says so?</button> <button type="button" data-lr-q="What is Weissella fabaria called now?">What is <em>Weissella fabaria</em> called now?</button> <button type="button" data-lr-q="What is the type strain of Lactobacillus fictus?">What is the type strain of <em>Lactobacillus fictus</em>?</button></p></div></div>
<form><label class="lacto-sr" for="lr-inline-q">Your question</label><input id="lr-inline-q" class="lr-input" type="text" maxlength="500" placeholder="Ask a question…" autocomplete="off" /><button class="lr-send" type="submit" aria-label="Send">↑</button></form>
<div class="lr-foot">The first answer may take up to a minute.</div>
</div>
<script>// Copied from 11_agent/lactorador/web/lactorador_chat.js by copy_to_site.py; edit it there.
/* LactobacillaceaeAI chat for the Lactobacillaceae pages (Quartz site). No libraries.
   The "Ask LactobacillaceaeAI" button (a.lacto-ask-fab[data-endpoint]) on every Lactobacillaceae page
   opens a chat box at the bottom right of the same page; any link with data-lr-open does too.
   Without this script, the button links to the overview with #ask, which opens the box there.
   Listeners sit on the document, so they keep working after Quartz's in-site navigation replaces
   the page body; the box is put back after each navigation and kept in sessionStorage, so the
   conversation survives page changes. Styles: quartz/styles/custom.scss ([data-lr-box], .lr-panel).
   Copied into the site by web/copy_to_site.py. */
(function () {
  if (window.__lactorador) return;
  window.__lactorador = true;
  var KEY = "lactorador-panel";
  var SIZE_KEY = "lactorador-size";
  // One question per kind of thing the database answers, each checked to answer well (2026-11-23):
  // names, original description, metabolism (gene data + the paper), lifestyle, taxonomic history.
  // Example buttons show taxon names in italics ("Lactobacillus casei"); the question sent stays plain text.
  function italicNames(h) {
    return h.replace(/\b([A-Z][a-z]*(?:bacillus|coccus|ella|nostoc))( (?!called|first|used|proposed)[a-z]{3,})?\b/g,
      function (m) { return "<em>" + m + "</em>"; });
  }
  var EXAMPLES = [
    "What is Lactobacillus casei called now?",
    "In which paper was Lactobacillus agrestimuris first described?",
    "Is the Embden–Meyerhof pathway used by homo- or heterofermentative lactobacilli?",
    "Which species are domesticated, and why?",
    "How many genera have been proposed since 2020?",
  ];
  var panel = null; // the slide-in panel element, kept across in-site navigation
  // Simple line icons (Lucide shapes, ISC licence), drawn in the text colour.
  function icon(paths) {
    return '<svg viewBox="0 0 24 24" width="15" height="15" fill="none" stroke="currentColor" stroke-width="2" ' +
      'stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">' + paths + "</svg>";
  }
  var ICON = {
    copy: icon('<rect x="9" y="9" width="13" height="13" rx="2"/><path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"/>'),
    check: icon('<path d="M20 6 9 17l-5-5"/>'),
    up: icon('<path d="M7 10v12"/><path d="M15 5.88 14 10h5.83a2 2 0 0 1 1.92 2.56l-2.33 8A2 2 0 0 1 17.5 22H4a2 2 0 0 1-2-2v-8a2 2 0 0 1 2-2h2.76a2 2 0 0 0 1.79-1.11L12 2a3.13 3.13 0 0 1 3 3.88Z"/>'),
    down: icon('<path d="M17 14V2"/><path d="M9 18.12 10 14H4.17a2 2 0 0 1-1.92-2.56l2.33-8A2 2 0 0 1 6.5 2H20a2 2 0 0 1 2 2v8a2 2 0 0 1-2 2h-2.76a2 2 0 0 0-1.79 1.11L12 22a3.13 3.13 0 0 1-3-3.88Z"/>'),
  };
  function esc(s) {
    return String(s).replace(/[&<>"']/g, function (c) {
      return { "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[c];
    });
  }
  // Small, safe markdown: escape everything first, then allow links, bold, italics, lists, paragraphs.
  function md(text) {
    var h = esc(text);
    h = h.replace(/\[([^\]]+)\]\((https?:\/\/[^\s)]+)\)/g, '<a href="$2" target="_blank" rel="noopener">$1</a>');
    // A bare link: punctuation right after it (". , ; : ! ?" or a closing quote) ends the sentence, not the link.
    h = h.replace(/(^|[\s(])(https?:\/\/[^\s<)]+)/g, function (m, pre, url) {
      var tail = url.match(/[.,;:!?'"]+$/);
      tail = tail ? tail[0] : "";
      url = url.slice(0, url.length - tail.length);
      return pre + '<a href="' + url + '" target="_blank" rel="noopener">' + url + "</a>" + tail;
    });
    h = h.replace(/\*\*((?:[^*]|\*[^*\n]+\*)+?)\*\*/g, "<strong>$1</strong>"); // bold may hold *italics*
    h = h.replace(/\*([^*\n]+)\*/g, "<em>$1</em>");
    // _underscore_ italics too: the model sometimes writes species names this way, and they showed as
    // literal underscores (2026-11-22). Only between non-word characters, so snake_case is untouched.
    h = h.replace(/(^|[\s(>])_([^_\n]+?)_(?=[\s.,;:!?)<]|$)/g, "$1<em>$2</em>");
    h = h.replace(/(^|\n)_\(([^)]*)\)_/g, '$1<span class="lr-small">($2)</span>');
    return h.split(/\n{2,}/).map(function (p) {
      if (/^\s*[-•] /.test(p)) {
        return "<ul>" + p.split(/\n/).map(function (l) { return "<li>" + l.replace(/^\s*[-•] /, "") + "</li>"; }).join("") + "</ul>";
      }
      return "<p>" + p.replace(/\n/g, "<br>") + "</p>";
    }).join("");
  }
  function welcome() {
    return '<div class="lr-msg lr-bot"><p><strong>I am <em>Lactobacillaceae</em>AI.</strong> I answer from a curated, expert-checked <em>Lactobacillaceae</em> database, with a source for every claim.</p><p>Ask me about ' +
      "<em>Lactobacillaceae</em> names, type strains and genomes, metabolism, lifestyles and where species were isolated. Try:</p><p class=\"lr-examples\">" +
      EXAMPLES.map(function (q) { return '<button type="button" data-lr-q="' + esc(q) + '">' + italicNames(esc(q)) + "</button>"; }).join(" ") +
      "</p></div>";
  }
  // ---- one conversation box ----
  function hist(b) { return b.lrHistory || (b.lrHistory = []); }
  function add(b, role, html, extra) {
    var log = b.querySelector(".lr-log");
    var d = document.createElement("div");
    d.className = "lr-msg lr-" + role + (extra ? " " + extra : "");
    d.innerHTML = html;
    log.appendChild(d);
    log.scrollTop = log.scrollHeight;
    return d;
  }
  function save(b) {
    if (b !== panel) return;
    try {
      sessionStorage.setItem(KEY, JSON.stringify({
        open: panel.classList.contains("lr-open"), history: hist(panel),
        log: panel.querySelector(".lr-log").innerHTML,
      }));
    } catch (e) { /* storage blocked: the panel still works, it just forgets on a full reload */ }
  }
  function ask(b, question) {
    if (!b || !question.trim()) return;
    var input = b.querySelector(".lr-input"), button = b.querySelector(".lr-send");
    if (input.disabled) return;
    add(b, "user", esc(question));
    var wait = add(b, "bot", "Looking it up…", "lr-wait");
    input.value = "";
    input.disabled = button.disabled = true;
    fetch(b.getAttribute("data-endpoint"), {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ question: question, history: hist(b).slice(-6) }),
    })
      .then(function (r) {
        if (r.ok) return r.json();
        var e = new Error(r.status === 429 ? "You have reached today's limit of 10 questions; please come back tomorrow."
          // 422: the server's input check (question 2-500 characters; a lone emoji counts as 1)
          : r.status === 422 ? "Please ask a question in words (up to 500 characters), " +
            "e.g. “What is Lactobacillus casei called now?”"
          : "The assistant returned an error (" + r.status + ").");
        e.shown = true;
        throw e;
      })
      .then(function (r) {
        var h = hist(b);
        h.push({ role: "user", content: question }, { role: "assistant", content: r.answer });
        var tools = (r.tool_calls || []).map(function (c) { return c.name; });
        wait.className = "lr-msg lr-bot";
        wait.setAttribute("data-lr-i", String(h.length - 1)); // the answer's place in the history, for the thumbs
        wait.setAttribute("data-lr-mode", r.mode || "");
        wait.setAttribute("data-lr-id", r.id || ""); // the answer's id, sent back with a rating so the two join
        wait.innerHTML = md(r.answer) +
          '<div class="lr-meta">' + (r.mode === "offline" ? "offline mode · " : "") +
          (tools.length ? "looked up: " + esc(tools.join(", ")) : "no lookup") +
          (r.note ? " · " + esc(r.note) : "") + "</div>" +
          '<div class="lr-meta lr-caution">AI-generated; may contain mistakes. Check the linked sources.</div>' +
          '<div class="lr-rate">' +
          '<button type="button" data-lr-copy title="Copy" aria-label="Copy answer">' + ICON.copy + "</button>" +
          '<button type="button" data-lr-rate="up" title="Helpful" aria-label="Helpful">' + ICON.up + "</button>" +
          '<button type="button" data-lr-rate="down" title="Not helpful" aria-label="Not helpful">' + ICON.down + "</button></div>";
      })
      .catch(function (e) {
        wait.className = "lr-msg lr-bot lr-error";
        wait.innerHTML = esc(e.shown ? e.message
          : "The assistant cannot be reached right now. The name search on the Old → new names page still works.");
      })
      .finally(function () {
        input.disabled = button.disabled = false;
        if (b.offsetParent !== null) input.focus();
        b.querySelector(".lr-log").scrollTop = 1e9;
        save(b);
      });
  }
  // Thumbs up/down: sent to /api/feedback next to /api/ask. The chosen one stays highlighted, then a thank-you.
  function rate(b, btn) {
    var msg = btn.closest(".lr-msg"), row = btn.closest(".lr-rate");
    var i = Number(msg && msg.getAttribute("data-lr-i")), h = hist(b);
    if (!h[i] || !h[i - 1] || row.getAttribute("data-done")) return;
    row.setAttribute("data-done", "1");
    btn.classList.add("lr-chosen");
    fetch(b.getAttribute("data-endpoint").replace(/\/api\/ask$/, "/api/feedback"), {
      method: "POST", headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ rating: btn.getAttribute("data-lr-rate"), question: h[i - 1].content,
        answer: h[i].content, mode: msg.getAttribute("data-lr-mode") || "",
        id: msg.getAttribute("data-lr-id") || "" }),
    }).catch(function () {});
    row.querySelectorAll("[data-lr-rate]").forEach(function (x) { x.disabled = true; });
    row.insertAdjacentHTML("beforeend", '<span class="lr-thanks">Thanks for the feedback.</span>');
    save(b);
  }
  // Copy: the answer's text as written (markdown), with its links.
  function copy(b, btn) {
    var msg = btn.closest(".lr-msg"), h = hist(b), i = Number(msg && msg.getAttribute("data-lr-i"));
    var text = h[i] ? h[i].content : msg.innerText;
    var done = function () {
      btn.innerHTML = ICON.check;
      setTimeout(function () { btn.innerHTML = ICON.copy; }, 1500);
    };
    var fallback = function () { // older browsers, or clipboard access refused: copy through a hidden text box
      var ta = document.createElement("textarea");
      ta.value = text;
      ta.setAttribute("readonly", "");
      ta.style.cssText = "position:fixed;opacity:0;top:0;left:0";
      document.body.appendChild(ta);
      ta.select();
      try { if (document.execCommand("copy")) done(); } catch (e) { /* nothing more to try */ }
      ta.remove();
    };
    if (navigator.clipboard && window.isSecureContext) navigator.clipboard.writeText(text).then(done, fallback);
    else fallback();
  }
  // ---- the slide-in panel ----
  function fab() { return document.querySelector(".lacto-ask-fab[data-endpoint]"); }
  function build(endpoint) {
    var p = document.createElement("aside");
    p.className = "lr-panel";
    p.setAttribute("data-lr-box", "");
    p.setAttribute("data-endpoint", endpoint);
    p.setAttribute("aria-label", "Ask LactobacillaceaeAI");
    p.innerHTML =
      '<div class="lr-grip" title="Drag to resize; double-click to reset" aria-hidden="true"></div>' +
      '<div class="lr-head"><strong><svg class="lr-logo" aria-hidden="true" viewBox="0 0 24 24" width="18" height="18"><rect x="0.5" y="9" width="11" height="6" rx="3" fill="currentColor"/><rect x="12.5" y="9" width="11" height="6" rx="3" fill="currentColor" opacity="0.7"/></svg><em>Lactobacillaceae</em>AI</strong>' +
      '<button type="button" class="lr-icon" data-lr-clear title="New chat" aria-label="New chat">↺</button>' +
      '<button type="button" class="lr-icon" data-lr-close title="Close" aria-label="Close">✕</button></div>' +
      '<div class="lr-log" aria-live="polite">' + welcome() + "</div>" +
      '<form><label class="lacto-sr" for="lr-panel-q">Your question</label>' +
      '<input id="lr-panel-q" class="lr-input" type="text" maxlength="500" placeholder="Ask a question…" autocomplete="off" />' +
      '<button class="lr-send" type="submit" aria-label="Send">↑</button></form>' +
      // Update the month when a new release of the lists goes on the site.
      '<div class="lr-foot">Answers come from this site\'s curated lists (updated November 2026) and the papers ' +
      'they cite. Lifestyle is assigned per species (Qiao 2025), with Duar et al. 2017 alongside.</div>';
    try { // the size the visitor last dragged it to, if any
      var z = JSON.parse(localStorage.getItem(SIZE_KEY) || "null");
      if (z && z.w && z.h) { p.style.width = z.w + "px"; p.style.height = z.h + "px"; }
    } catch (e) { /* ignore */ }
    try {
      var s = JSON.parse(sessionStorage.getItem(KEY) || "null");
      if (s && s.history && s.history.length) {
        p.lrHistory = s.history;
        p.querySelector(".lr-log").innerHTML = s.log;
      }
    } catch (e) { /* ignore */ }
    return p;
  }
  function setOpen(open) {
    var f = fab();
    if (!f) return;
    if (!panel) panel = build(f.getAttribute("data-endpoint"));
    if (!panel.isConnected) document.body.appendChild(panel);
    panel.classList.toggle("lr-open", open);
    document.documentElement.classList.toggle("lr-panel-open", open);
    f.setAttribute("aria-expanded", open ? "true" : "false");
    if (open) {
      panel.querySelector(".lr-log").scrollTop = 1e9;
      setTimeout(function () { panel.querySelector(".lr-input").focus(); }, 50);
    }
    save(panel);
  }
  function wasOpen() {
    try { return !!(JSON.parse(sessionStorage.getItem(KEY) || "null") || {}).open; } catch (e) { return false; }
  }
  // After a page load or an in-site navigation: put the panel back if it was open and this page has the button.
  function restore() {
    var open = panel ? panel.classList.contains("lr-open") : wasOpen() || location.hash === "#ask";
    if (fab() && open) setOpen(true);
    else document.documentElement.classList.remove("lr-panel-open");
  }
  // Resize: drag the top-left corner; the bottom-right corner stays put. Double-click resets.
  document.addEventListener("pointerdown", function (ev) {
    var g = ev.target.closest && ev.target.closest(".lr-panel .lr-grip");
    if (!g) return;
    ev.preventDefault();
    var r = panel.getBoundingClientRect(), x0 = ev.clientX, y0 = ev.clientY;
    function move(e) {
      var w = Math.max(300, Math.min(window.innerWidth - 24, r.width + x0 - e.clientX));
      var h = Math.max(300, Math.min(window.innerHeight - 24, r.height + y0 - e.clientY));
      panel.style.width = w + "px";
      panel.style.height = h + "px";
    }
    function up() {
      document.removeEventListener("pointermove", move);
      document.removeEventListener("pointerup", up);
      document.documentElement.classList.remove("lr-resizing");
      try {
        localStorage.setItem(SIZE_KEY, JSON.stringify({ w: parseInt(panel.style.width, 10), h: parseInt(panel.style.height, 10) }));
      } catch (e) { /* ignore */ }
    }
    document.documentElement.classList.add("lr-resizing");
    document.addEventListener("pointermove", move);
    document.addEventListener("pointerup", up);
  });
  document.addEventListener("dblclick", function (ev) {
    if (!(ev.target.closest && ev.target.closest(".lr-panel .lr-grip"))) return;
    panel.style.width = panel.style.height = "";
    try { localStorage.removeItem(SIZE_KEY); } catch (e) { /* ignore */ }
  });
  // ---- events ----
  function boxOf(el) { return el.closest && el.closest("[data-lr-box]"); }
  document.addEventListener("submit", function (ev) {
    var b = boxOf(ev.target);
    if (!b) return;
    ev.preventDefault();
    ask(b, b.querySelector(".lr-input").value);
  });
  document.addEventListener("click", function (ev) {
    var t = ev.target;
    if (!t.closest) return;
    var f = t.closest(".lacto-ask-fab[data-endpoint]");
    if (!f && t.closest("[data-lr-open]") && fab()) {
      ev.preventDefault();
      return setOpen(true);
    }
    if (f) {
      ev.preventDefault();
      setOpen(!(panel && panel.isConnected && panel.classList.contains("lr-open")));
      return;
    }
    var b = boxOf(t);
    if (!b) return;
    var q = t.closest("[data-lr-q]");
    if (q) return ask(b, q.getAttribute("data-lr-q"));
    var r = t.closest("[data-lr-rate]");
    if (r) return rate(b, r);
    var c = t.closest("[data-lr-copy]");
    if (c) return copy(b, c);
    if (t.closest("[data-lr-close]")) return setOpen(false);
    if (t.closest("[data-lr-clear]")) {
      b.lrHistory = [];
      b.querySelector(".lr-log").innerHTML = welcome();
      save(b);
    }
  });
  document.addEventListener("keydown", function (ev) {
    if (ev.key === "Escape" && panel && panel.classList.contains("lr-open")) setOpen(false);
  });
  document.addEventListener("nav", restore);
  if (document.readyState === "loading") document.addEventListener("DOMContentLoaded", restore);
  else restore();
})();</script>

**Figure 2.** The live *Lactobacillaceae*AI chat box. *Each visitor can ask 10 questions a day, and the chat has a shared daily limit. For more information, contact [Nanzhen Qiao](https://www.linkedin.com/in/nanzhen/).*

## How it works

*Lactobacillaceae*AI reads a question, looks the answer up in the curated tables or checks NCBI, LPSN and PubMed live, and writes its answer only from what those lookups return, with their sources. As in [GeneGPT](https://doi.org/10.1093/bioinformatics/btae075), every DOI and link comes from a tool.

Figure 3 shows what it uses today and what comes next:

<style>
.f3{margin:1.4rem 0 .4rem;font-size:.86rem}
.f3-top{border:1px solid var(--lightgray);border-radius:12px;padding:.6rem .9rem;margin:0 0 .8rem;background:var(--light);text-align:center}
.f3-top b{font-size:.92rem}
.f3-top span{display:block;font-size:.76rem;color:var(--gray)}
.f3-h{display:flex;align-items:center;gap:.45rem;margin:.8rem 0 .45rem;font-size:.82rem;font-weight:600}
.f3-dot{width:.7rem;height:.7rem;border-radius:50%;display:inline-block}
.f3-h small{font-weight:400;color:var(--gray)}
.f3-g{display:grid;grid-template-columns:repeat(auto-fill,minmax(10.5rem,1fr));gap:.5rem}
.f3-t{border-radius:10px;padding:.5rem .6rem;line-height:1.35;background:var(--light)}
.f3-t b{display:block;font-size:.84rem}
.f3-t span{display:block;font-size:.74rem;color:var(--darkgray)}
.f3 .on{border:1.5px solid #2e7d4f}.f3 .on.f3-dot{background:#2e7d4f}
.f3 .part{border:1.5px solid #c48a00}.f3 .part.f3-dot{background:#c48a00}
.f3 .next{border:1.5px dashed var(--gray)}.f3 .next.f3-dot{background:transparent;border:1.5px dashed var(--gray)}
</style>
<div class="f3" role="group" aria-label="Figure 3: what LactobacillaceaeAI uses today and what comes next">
<div class="f3-top"><b><em>Lactobacillaceae</em>AI</b><span>Claude Haiku 5.5 · 21 tools · up to 8 steps · every DOI comes from a tool</span></div>
<div class="f3-h"><span class="f3-dot on"></span>In use</div>
<div class="f3-g">
<div class="f3-t on"><b>Names</b><span>38 genera, 477 species and subspecies, 307 old names; checked against LPSN</span></div>
<div class="f3-t on"><b>Type strains and genomes</b><span>a type-strain genome for each of the 477</span></div>
<div class="f3-t on"><b>Fermentation type</b><span>per genus, Qiao &amp; Gänzle 2026</span></div>
<div class="f3-t on"><b>Live checks</b><span>NCBI Taxonomy, NCBI Datasets, LPSN, PubMed</span></div>
<div class="f3-t on"><b>Literature</b><span>381 LPSN-linked papers; 8 core papers in full</span></div>
</div>
<div class="f3-h"><span class="f3-dot part"></span>Curated, answered when asked, not yet in overview answers</div>
<div class="f3-g">
<div class="f3-t part"><b>Lifestyle</b><span>337 species and subspecies, Qiao 2025</span></div>
<div class="f3-t part"><b>Isolation source</b><span>all 477</span></div>
<div class="f3-t part"><b>Pathways and enzymes</b><span>13 pathways; 98 enzyme entries in 36 genera and 99 species</span></div>
</div>
<div class="f3-h"><span class="f3-dot next"></span>Next</div>
<div class="f3-g">
<div class="f3-t next"><b>Richer answers</b><span>updated lifestyles, isolation source and metabolism in overview answers</span></div><div class="f3-t next"><b>Taxonomy for new genomes</b><span>place an uploaded genome in its current genus and species automatically</span></div>
<div class="f3-t next"><b>Expert grading</b><span>of the 146-question benchmark</span></div>
<div class="f3-t next"><b>More enzymes</b><span>e.g. maltose phosphorylase</span></div>
<div class="f3-t next"><b>Your feedback</b><span>tell me where an answer is wrong</span></div>
</div>
</div>
<p><strong>Figure 3.</strong> What <em>Lactobacillaceae</em>AI uses today (green), what is curated but not yet used in overview answers (amber), and what comes next (dashed).</p>



## Results

To test it, I wrote 146 questions in 19 categories, from name changes to made-up species, and asked each one to the same model with and without the tools (Figure 4).

![[lactobacillaceaeai-benchmark.png]]

**Figure 4.** 146 questions in 19 categories, run 22 November 2026 (20 tools at the time). Same model and settings, with and without tools. Graded by script against the curated release.

**With the curated resource and its tools, the same small model went from 51 to 145 correct answers out of 146.**

Caveats: the questions come from the same curated release, so the test measures how well the agent reads the resource; the resource itself is checked against LPSN. I loosened the grader after seeing answers (each change is recorded). Expert grading is next.

## Try *Lactobacillaceae*AI

Try it in Figure 2 above, or on the [*Lactobacillaceae* page](https://nanzhen102.github.io/lactobacillaceae#ask). Ask something you already know, and tell me where it is wrong.

**Coming next:** Part 2 of this post, on how the agent answers a question step by step, and how to make its answers more informative. Stay tuned 🤗

---

## Citation

If this resource helps your work, please cite this post:

[Nanzhen Qiao](https://scholar.google.com/citations?user=tfBrfk0AAAAJ&hl=en), [Noah Legall](https://microbialist.github.io/), [Michael Gänzle](https://scholar.google.com/citations?user=Zc29kvEAAAAJ&hl=en), "*Lactobacillaceae*AI, part 1: getting the answers right", November 2026. https://nanzhen102.github.io/posts/lactobacillaceaeai

The curated data behind it come from Qiao & Gänzle 2026 and Qiao 2025 (references 2 and 3); please cite those too.

## References

1. Zheng J, Wittouck S, Salvetti E, et al. 2020. A taxonomic note on the genus *Lactobacillus*: description of 23 novel genera… *Int J Syst Evol Microbiol* 70:2782–2858. [10.1099/ijsem.0.004107](https://doi.org/10.1099/ijsem.0.004107)
2. Qiao N, Gänzle MG. 2026. A genomic view on lactic metabolism. *Food Microbiol* 134:104945. [10.1016/j.fm.2025.104945](https://doi.org/10.1016/j.fm.2025.104945)
3. Qiao N. 2025. PhD thesis, University of Alberta. [10.7939/83003](https://doi.org/10.7939/83003)
4. Münch PC, Safaei N, Mreches R, et al. 2026. Comparative assessment of large language models for microbial phenotype assignment. *Genome Biol* 27:235. [10.1186/s13059-026-04207-7](https://doi.org/10.1186/s13059-026-04207-7)
5. Parte AC, Sardà Carbasse J, Meier-Kolthoff JP, et al. 2020. List of Prokaryotic names with Standing in Nomenclature (LPSN) moves to the DSMZ. *Int J Syst Evol Microbiol* 70:5607–5612. [10.1099/ijsem.0.004332](https://doi.org/10.1099/ijsem.0.004332)
6. Jin Q, Yang Y, Chen Q, Lu Z. 2024. GeneGPT: augmenting large language models with domain tools for improved access to biomedical information. *Bioinformatics* 40:btae075. [10.1093/bioinformatics/btae075](https://doi.org/10.1093/bioinformatics/btae075)
7. [LactoTax](https://www.lactobacillus.ualberta.ca/), Wuyts S. et al., last updated 2 April 2025


