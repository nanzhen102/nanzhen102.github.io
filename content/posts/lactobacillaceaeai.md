---
title: "LactobacillaceaeAI: answers from an expert-curated source, not from memory"
date: 2026-11-29
unlisted: true
---
Nanzhen Qiao, November 2026

## Summary

***Lactobacillaceae*AI** answers questions about *Lactobacillaceae* from a curated resource kept by [Nanzhen Qiao](https://nanzhen102.github.io) and [Michael Gänzle](https://apps.ualberta.ca/directory/person/mgaenzle), not from memory. It runs on Claude Haiku 5.5 (Anthropic's fastest, cheapest model) with 21 tools. On 146 test questions, the same model scored **145 with the tools** and **51 without**. With tools, it refused 10 of 10 fake species (4 without) and gave the right type strain 12 of 12 times (1 without). Every answer cites its source.

## Motivation

In April 2020, [Zheng et al.](https://doi.org/10.1099/ijsem.0.004107) split *Lactobacillus* into 25 genera, 23 of them new, and merged *Leuconostocaceae* into *Lactobacillaceae*. Each new genus groups species with shared ecology and metabolism. *L. casei* is now *Lacticaseibacillus casei*; *L. reuteri* is *Limosilactobacillus reuteri*. Decades of probiotic, dairy and sourdough papers now use old names.

[LPSN](https://doi.org/10.1099/ijsem.0.004332) lists names and their status, but not fermentation type, lifestyle or genomes. [LactoTax](https://www.lactobacillus.ualberta.ca/), built by Sander Wuyts with the 2020 authors, maps old names to new ones, but only for former *Lactobacillus* species, and was last updated on 2 April 2025.

Ask a general AI "Is *L. reuteri* homo- or heterofermentative, and who says so?" and it answers from training data that may predate 2020, without saying what it made up. In a July study, 57 language models were given 200 made-up bacterial names; in 33.6% of answers, a model described a species that does not exist ([Münch et al. 2026](https://doi.org/10.1186/s13059-026-04207-7)). In my benchmark, Claude Haiku 5.5 without tools:

- gave the wrong current name for 6 of 12 renamed species, and kept the old name for one more;
- got the fermentation type wrong for 4 of 12 species, two with the retired pre-2020 label;
- gave the type strain for 1 of 12 species and the type-strain genome for none (mostly by saying it could not).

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
<div class="f1-c"><div class="f1-t"><strong>Claude Opus 5.5</strong><span>⭐️</span></div><span class="f1-sub">Claude app · medium effort</span>
<div class="f1-a"><p>The family belongs to phylum Bacillota (formerly Firmicutes), class Bacilli, order Lactobacillales. Before 2020, the genus <em>Lactobacillus</em> alone held more than 260 species.</p>
<p>In 2020, Zheng et al. split <em>Lactobacillus</em> into 25 genera: an emended <em>Lactobacillus</em>, <em>Paralactobacillus</em>, and 23 new genera… The same paper merged the former family <em>Leuconostocaceae</em> (<em>Leuconostoc</em>, <em>Weissella</em>, <em>Oenococcus</em>, <em>Fructobacillus</em>) into <em>Lactobacillaceae</em>, <mark class="bad">along with <em>Pediococcus</em></mark>.</p>
<p><mark class="bad">A 2025 preprint puts the family at 36 genera with validly published names.</mark> <mark class="meh">New species are still being described regularly, many of them from plants and from the guts of insects…</mark></p>
<p>The genera fall roughly into homofermentative and heterofermentative groups, and their lifestyles range from free-living to strictly host-adapted…</p></div>
<p class="f1-n"><b class="bad">Wrong:</b> <em>Pediococcus</em> was already in the family; 37 genera are validly published, not 36. <b class="meh">Missing:</b> no species count. Flags its own uncertainty and points to LPSN.</p></div>
<div class="f1-c"><div class="f1-t"><strong>Google AI mode</strong><span>⭐️</span></div><span class="f1-sub">web search</span>
<div class="f1-a"><p>The family <em>Lactobacillaceae</em> (phylum Bacillota) is the largest group of lactic acid bacteria, comprising <mark class="meh">over 35 validly published genera and 350+ species</mark>…</p>
<ul><li>2020 restructuring: split into 25 genera; <em>Leuconostocaceae</em> merged in. Newer genera like <em>Periweissella</em> were added subsequently.</li>
<li><em>Lactiplantibacillus</em> &amp; <em>Lacticaseibacillus</em>: nomadic, <mark class="bad">facultatively heterofermentative</mark> generalists (e.g., <mark class="meh"><em>L. plantarum</em>, <em>L. rhamnosus</em></mark>).</li>
<li><em>Limosilactobacillus</em> &amp; <em>Ligilactobacillus</em>: vertebrate gut-adapted.</li>
<li>Genomes ~1.2 to 4.9 Mb (<mark class="meh">32–63% GC</mark>), reflecting <mark class="bad">three evolutionary strategies: host-adapted, nomadic and free-living</mark>.</li></ul></div>
<p class="f1-n"><b class="bad">Wrong:</b> “facultatively heterofermentative” is the retired label (now homofermentative); there are five lifestyles, not three. <b class="meh">Vague:</b> 38 genera and 442 species; “<em>L.</em>” now means 8+ genera; lowest GC is 30%. No sources.</p></div>
<div class="f1-c agent"><div class="f1-t"><strong><em>Lactobacillaceae</em>AI</strong><span>⭐️⭐️⭐️</span></div><span class="f1-sub">Haiku 5.5 + tools</span>
<div class="f1-a"><p>The family <em>Lactobacillaceae</em> has 38 genera, 477 taxa (442 species and 35 subspecies), and 19 homofermentative genera, 18 heterofermentative genera and one genus without an assigned type. The family includes <em>Leuconostoc</em>, <em>Weissella</em> and <em>Fructobacillus</em>, since Zheng et al. 2020 merged <em>Leuconostocaceae</em> into it (<a href="https://doi.org/10.1099/ijsem.0.004107">10.1099/ijsem.0.004107</a>).</p>
<ul><li><mark class="meh">Species</mark> by fermentation type: 247 homofermentative, 229 heterofermentative, and one not yet assessed.</li>
<li>Largest genera: <em>Lactobacillus</em> (47 species, 56 taxa), <em>Limosilactobacillus</em> (37), <em>Companilactobacillus</em> (36), <em>Lacticaseibacillus</em> (36), <em>Levilactobacillus</em> (32).</li>
<li>Genus tree: 36 genera placed, from <em>Lactobacillus</em> to <em>Leuconostoc</em>; <em>Ca.</em> Gallilactobacillus and <em>Daquilactobacillus</em> not yet placed (Qiao 2025, <a href="https://doi.org/10.7939/83003">10.7939/83003</a>).</li>
<li>Fermentation types recorded per genus, following Qiao &amp; Gänzle 2026, Table 1 (<a href="https://doi.org/10.1016/j.fm.2025.104945">10.1016/j.fm.2025.104945</a>).</li></ul></div>
<p class="f1-n"><b class="meh">Minor:</b> 247/229/1 counts species and subspecies together. Every number matches the curated release, each with a source. No lifestyle summary.</p></div>
</div></div>
<p><strong>Figure 1.</strong> The same question, November 2026, one run each; answers shortened (…) where they ran long. Each claim checked against the curated release and LPSN. ⭐️⭐️⭐️ right, with sources · ⭐️ partly right. Google AI mode searches the web, so this is not a no-tools test.</p>

## The curated resource

The resource on my website covers **38 genera, 477 species and subspecies, and 307 old names**. Each name has its authority, DOI, type strain and type-strain genome, plus fermentation type, metabolism and lifestyle ([nanzhen102.github.io/lactobacillaceae](https://nanzhen102.github.io/lactobacillaceae)). *Lactobacillaceae*AI answers only from it.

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
        var e = new Error(r.status === 429 ? "Too many questions in the last hour; please try again later."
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

**Figure 2.** The live agent. Click an example or ask your own question.

Two recorded answers (29 November 2026):

> **Q:** What is *Lactobacillus casei* called now?
>
> **A:** ***Lactobacillus casei*** **is now *Lacticaseibacillus casei*** (authority: (Orla-Jensen 1916) Zheng et al. 2020). The name is validly published under the ICNP, per LPSN (10.83108/rn.10711). This site's name map records the change, taken from LactoTax (LactoTax 2025-04-02).
>
> *looked up: map_old_name*

> **Q:** What is the type strain of *Lactobacillus fictus*?
>
> **A:** **The database has no record of *Lactobacillus fictus*, so I cannot give its type strain.** Did you mean one of these? …
>
> *looked up: lookup_species*

The second answer matters more.

## Designing the Agent framework

An agent is a model, tools and a loop: the model picks a tool, reads the result, then calls another tool or answers. The Hugging Face course calls this the [Thought → Action → Observation cycle](https://huggingface.co/learn/agents-course/unit1/agent-steps-and-structure), from [ReAct](https://arxiv.org/abs/2210.03629); Anthropic calls it an [augmented LLM](https://www.anthropic.com/engineering/building-effective-agents).

<style>
.lf{margin:1.6rem 0 .4rem;font-size:.9rem}
.lf input{position:absolute;opacity:0;pointer-events:none}
.lf-tabs{display:flex;flex-wrap:wrap;gap:.35rem;margin:0 0 .9rem}
.lf-tabs label{cursor:pointer;border:1px solid var(--lightgray);border-radius:999px;padding:.22rem .8rem;font-size:.82rem;color:var(--darkgray);user-select:none}
.lf-tabs label:hover{border-color:var(--secondary)}
.lf-tabs label b{color:var(--secondary);margin-right:.3rem}
.lf-d{display:grid;grid-template-columns:minmax(0,1fr) 2rem minmax(0,1fr) 3.6rem minmax(0,1.2fr) 2rem minmax(0,1fr);align-items:center;border:1px solid var(--lightgray);border-radius:12px;padding:1rem;background:var(--light)}
.lf-n{border:1.5px solid var(--lightgray);border-radius:10px;padding:.5rem .6rem;text-align:center;line-height:1.35;transition:border-color .2s,box-shadow .2s,opacity .2s}
.lf-n b{display:block;font-size:.86rem}
.lf-n span{display:block;font-size:.74rem;color:var(--gray)}
.lf-t{display:flex;flex-direction:column;gap:.35rem}
.lf-g{border:1px solid var(--lightgray);border-radius:8px;padding:.3rem .5rem;font-size:.78rem;text-align:center;transition:all .2s}
.lf-ar{text-align:center;color:var(--gray);font-size:1.05rem}
.lf-ar2{font-size:.68rem;line-height:1.25;color:var(--gray);text-align:center}
.lf-ar2 i{font-style:normal;display:block;font-size:1rem}
.lf-loop{grid-column:1/-1;margin-top:.6rem;font-size:.74rem;color:var(--gray);text-align:center}
.lf-p{display:none;margin-top:.9rem;border:1px solid var(--lightgray);border-radius:12px;padding:.7rem .9rem;line-height:1.5;background:var(--light)}
.lf-p p{margin:.15rem 0 .5rem}
.lf-p pre{white-space:pre-wrap;word-break:break-word;font-size:.76rem;background:var(--highlight);border-radius:6px;padding:.5rem .65rem;margin:.3rem 0 .5rem}
.lf-k{display:block;font-size:.72rem;letter-spacing:.04em;text-transform:uppercase;color:var(--gray);margin-bottom:.2rem}
#lf1:checked~.lf-tabs label[for=lf1],#lf2:checked~.lf-tabs label[for=lf2],#lf3:checked~.lf-tabs label[for=lf3],#lf4:checked~.lf-tabs label[for=lf4],#lf5:checked~.lf-tabs label[for=lf5],#lf6:checked~.lf-tabs label[for=lf6]{border-color:var(--secondary);background:var(--highlight);color:var(--dark)}
#lf1:focus-visible~.lf-tabs label[for=lf1],#lf2:focus-visible~.lf-tabs label[for=lf2],#lf3:focus-visible~.lf-tabs label[for=lf3],#lf4:focus-visible~.lf-tabs label[for=lf4],#lf5:focus-visible~.lf-tabs label[for=lf5],#lf6:focus-visible~.lf-tabs label[for=lf6]{outline:2px solid var(--secondary)}
#lf1:checked~.lf-p1,#lf2:checked~.lf-p2,#lf3:checked~.lf-p3,#lf4:checked~.lf-p4,#lf5:checked~.lf-p5,#lf6:checked~.lf-p6{display:block}
#lf1:checked~.lf-d .lf-q,#lf2:checked~.lf-d .lf-m,#lf4:checked~.lf-d .lf-m,#lf5:checked~.lf-d .lf-a,#lf6:checked~.lf-d .lf-m,#lf6:checked~.lf-d .lf-a{border-color:var(--secondary);box-shadow:0 0 0 3px var(--highlight)}
#lf3:checked~.lf-d .lf-g.u,#lf4:checked~.lf-d .lf-g.u{border-color:#AD3B6E;background:#AD3B6E;color:#fff}
#lf3:checked~.lf-d .lf-ar2 .go,#lf4:checked~.lf-d .lf-ar2 .back{color:var(--secondary)}
#lf6:checked~.lf-d .lf-t,#lf6:checked~.lf-d .lf-ar2,#lf6:checked~.lf-d .lf-loop{opacity:.2}
@media (max-width:640px){
.lf-d{grid-template-columns:1fr;gap:.2rem}
.lf-ar{transform:rotate(90deg)}
.lf-ar2{display:flex;justify-content:center;gap:1rem}
}
</style>
<div class="lf" role="group" aria-label="Figure 3: how LactobacillaceaeAI answers one real question">
<input type="radio" name="lf" id="lf1" checked><input type="radio" name="lf" id="lf2"><input type="radio" name="lf" id="lf3"><input type="radio" name="lf" id="lf4"><input type="radio" name="lf" id="lf5"><input type="radio" name="lf" id="lf6">
<div class="lf-tabs"><label for="lf1"><b>1</b>Question</label><label for="lf2"><b>2</b>Think</label><label for="lf3"><b>3</b>Act</label><label for="lf4"><b>4</b>Observe</label><label for="lf5"><b>5</b>Answer</label><label for="lf6"><b>vs</b>No tools</label></div>
<div class="lf-d">
<div class="lf-n lf-q"><b>Question</b><span>“Is <em>L. reuteri</em> homo- or heterofermentative, and who says so?”</span></div>
<div class="lf-ar">→</div>
<div class="lf-n lf-m"><b>Model</b><span>Claude Haiku 5.5</span></div>
<div class="lf-ar2"><span class="go"><i>→</i>act</span><span class="back"><i>←</i>observe</span></div>
<div class="lf-t"><div class="lf-g u">15 lookups<br><span style="opacity:.8">curated tables</span></div><div class="lf-g">4 live checks<br><span style="opacity:.8">NCBI · LPSN · PubMed</span></div><div class="lf-g">2 literature searches</div></div>
<div class="lf-ar">→</div>
<div class="lf-n lf-a"><b>Answer</b><span>with a DOI, or “not in the database”</span></div>
<div class="lf-loop">↻ act and observe repeat, up to 8 steps</div>
</div>
<div class="lf-p lf-p1"><span class="lf-k">1 · Question</span><p>An old name, and a request for the source.</p></div>
<div class="lf-p lf-p2"><span class="lf-k">2 · Think</span><p>It needs two records: the fermentation type, and the current name.</p><p style="color:var(--gray);font-size:.78rem">My summary; the model's reasoning is not logged.</p></div>
<div class="lf-p lf-p3"><span class="lf-k">3 · Act: two lookups</span>
<pre>lookup_fermentation("Lactobacillus reuteri")
map_old_name("Lactobacillus reuteri")</pre></div>
<div class="lf-p lf-p4"><span class="lf-k">4 · Observe: the records (excerpt)</span>
<pre>fermentation_type: heterofermentative (recorded for its genus)
source: Qiao &amp; Gänzle 2026, Table 1  doi.org/10.1016/j.fm.2025.104945
current_name: Limosilactobacillus reuteri
authority: (Kandler et al. 1982) Zheng et al. 2020
LPSN: correct name  doi.org/10.83108/rn.10805</pre></div>
<div class="lf-p lf-p5"><span class="lf-k">5 · Answer</span>
<p><strong>Heterofermentative, as recorded for its genus <em>Limosilactobacillus</em>.</strong> The current name is <em>Limosilactobacillus reuteri</em>. Source: Qiao &amp; Gänzle 2026, Table 1 (<a href="https://doi.org/10.1016/j.fm.2025.104945">10.1016/j.fm.2025.104945</a>), modified from Gänzle 2015 (<a href="https://doi.org/10.1016/j.cofs.2015.03.001">10.1016/j.cofs.2015.03.001</a>).</p></div>
<div class="lf-p lf-p6"><span class="lf-k">Same model, no tools</span>
<p>“<em>Lactobacillus reuteri</em> is <strong>heterofermentative</strong>… I'm less certain of the exact author list and journal for the 1980 paper, so please check it before citing.”</p>
<p>Right fact, no source, and a type strain nobody asked for.</p></div>
</div>
<p><strong>Figure 3.</strong> How <em>Lactobacillaceae</em>AI answers. Click the steps. A real trace, 29 November 2026; tool output shortened.</p>

*Lactobacillaceae*AI has **21 tools** and stops after 8 steps:

- **15 lookups** in the curated tables: names, species, genera, genomes, fermentation, 13 pathways, enzymes, lifestyle, isolation source.
- **4 live checks**: NCBI Taxonomy, NCBI Datasets, LPSN, PubMed.
- **2 literature searches**: 381 LPSN-linked papers and the full text of 8 core papers.

The model never writes a DOI or link itself; tools return them, as in [GeneGPT](https://doi.org/10.1093/bioinformatics/btae075).


## Results

I wrote 146 questions in 19 categories, from name changes to made-up species. Same model and settings, with and without tools:

| | with the resource | same model, no tools |
|---|---|---|
| correct | **145/146** | 51/146 |
| made-up names refused | **10/10** | 4/10 |
| type strain correct | **12/12** | 1/12 |
| invented DOIs or links | **0** | 0 |
| a strain, accession or DOI given where it should have declined or not been asked | **1** | 5 |

![[lactobacillaceaeai-benchmark.png]]

**Figure 4.** 146 questions in 19 categories, run 22 November 2026. Same model and settings, with and without tools. Graded by script against the curated release.

Caveats: the questions come from the same curated release, so the test checks that the agent reads the resource correctly, not that the resource is complete. I loosened the grader after seeing answers (each change is recorded). Expert grading is next.

> [!note] Where the agent needed help
> - **An unasked record.** It once gave a real species' record nobody asked for (last row of the table). A style rule now prevents this.
> - **A slip only a person caught.** It refused a fake *Weissella* name correctly, then called *Weissella* "outside the *Lactobacillaceae*", true only before 2020. The model's memory was out of date; the resource was not.

## Conclusion and three lessons

The answers are right because the resource is right, not because of the model.

**1. Curation is the work.**
Most of this data cannot be scraped. The metabolism data (98 enzyme entries, 36 genera, 99 species) come from our review ([Qiao & Gänzle 2026](https://doi.org/10.1016/j.fm.2025.104945)), rebuilt from the analysis because the paper shows them only as heatmap colours. Lifestyles come from my thesis ([Qiao 2025](https://doi.org/10.7939/83003)), with [Duar et al. 2017](https://doi.org/10.1093/femsre/fux030) alongside. When sources disagree, LPSN and NCBI win; 13 LactoTax-only names stay searchable but are not counted.

**2. "Not in the database" must be real.**
Telling a model to be careful does not work. Here it can only report what a tool returned. Asked which species encode maltose phosphorylase, it said there is no per-species list, which is true: our 2026 review did not map that enzyme. A general AI gave a confident table.

**3. Show the model what to do.**
A list of don'ts failed; positive rules with example answers worked, as [Anthropic advises](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices). I now change how answers read by editing an example, not the code.


## Try *Lactobacillaceae*AI

Try it in Figure 2 above, or on the [*Lactobacillaceae* page](https://nanzhen102.github.io/lactobacillaceae#ask). Ask something you already know, and tell me where it is wrong.

---

## Citation

Please cite this post as:

Nanzhen Qiao, "LactobacillaceaeAI: answers from an expert-curated source, not from memory", November 2026. https://nanzhen102.github.io/posts/lactobacillaceaeai

## References

1. Zheng J, Wittouck S, Salvetti E, et al. 2020. A taxonomic note on the genus *Lactobacillus*: description of 23 novel genera… *Int J Syst Evol Microbiol* 70:2782–2858. [10.1099/ijsem.0.004107](https://doi.org/10.1099/ijsem.0.004107)
2. Qiao N, Gänzle MG. 2026. A genomic view on lactic metabolism. *Food Microbiol* 134:104945. [10.1016/j.fm.2025.104945](https://doi.org/10.1016/j.fm.2025.104945)
3. Qiao N. 2025. PhD thesis, University of Alberta. [10.7939/83003](https://doi.org/10.7939/83003)
4. Münch PC, Safaei N, Mreches R, et al. 2026. Comparative assessment of large language models for microbial phenotype assignment. *Genome Biol* 27:235. [10.1186/s13059-026-04207-7](https://doi.org/10.1186/s13059-026-04207-7)
5. Parte AC, Sardà Carbasse J, Meier-Kolthoff JP, et al. 2020. List of Prokaryotic names with Standing in Nomenclature (LPSN) moves to the DSMZ. *Int J Syst Evol Microbiol* 70:5607–5612. [10.1099/ijsem.0.004332](https://doi.org/10.1099/ijsem.0.004332)
6. Jin Q, Yang Y, Chen Q, Lu Z. 2024. GeneGPT: augmenting large language models with domain tools for improved access to biomedical information. *Bioinformatics* 40:btae075. [10.1093/bioinformatics/btae075](https://doi.org/10.1093/bioinformatics/btae075)
7. Yao S, et al. 2023. ReAct: synergizing reasoning and acting in language models. *ICLR 2023*. [arXiv:2210.03629](https://arxiv.org/abs/2210.03629)
8. Anthropic. 2024. [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
9. Anthropic. [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
10. Hugging Face. [Agents Course, Unit 1: the Thought–Action–Observation cycle](https://huggingface.co/learn/agents-course/unit1/agent-steps-and-structure)
11. [LactoTax](https://www.lactobacillus.ualberta.ca/), Wuyts S. et al., last updated 2 April 2025
12. Duar RM, Lin XB, Zheng J, et al. 2017. Lifestyles in transition: evolution and natural history of the genus *Lactobacillus*. *FEMS Microbiol Rev* 41:S27–S48. [10.1093/femsre/fux030](https://doi.org/10.1093/femsre/fux030)


