---
title: "LactobacillaceaeAI: an AI that answers from a source, not from memory"
date: 2026-11-27
unlisted: true
---
*In 2020 most lactobacilli got new names ([Zheng et al. 2020](https://doi.org/10.1099/ijsem.0.004107)). Asked without a source, a general AI model gave the wrong current name for 6 of 12 renamed species, kept the old name for one more, and often sounded sure. So I built a small agent that answers only from a curated list, cites a DOI for every claim, and says "not in the database" when that is the truth.*

## Summary

***Lactobacillaceae*AI** is a chat agent on top of a curated *Lactobacillaceae* resource: 38 genera, 477 species and subspecies, and 289 old names mapped to current names. It runs on Claude Haiku 5.5 with 21 tools and answers only from what the tools return. On a 146-question benchmark, the same model answered 145 correctly with the tools and 51 without them. With the tools it refused 10 of 10 made-up species names (4 of 10 without) and gave the correct type strain 12 of 12 times (1 of 12 without). So far the chat box has cost about 2 CAD in total.

## One paper, 23 new genera

In April 2020, one paper split *Lactobacillus* into 25 genera, 23 of them new, and folded *Leuconostocaceae* into *Lactobacillaceae* ([Zheng et al. 2020](https://doi.org/10.1099/ijsem.0.004107)). *Lactobacillus casei* became *Lacticaseibacillus casei*. *L. reuteri* became *Limosilactobacillus reuteri*. *L. plantarum* became *Lactiplantibacillus plantarum*.

The split was right for the science: each new genus groups species that share ecology and metabolism. It also turned decades of probiotic, dairy and sourdough literature into old names overnight.

There are good places to look a name up. [LPSN](https://doi.org/10.1099/ijsem.0.004332) is the reference for names with standing in nomenclature. [LactoTax](https://www.lactobacillus.ualberta.ca/), built by Sander Wuyts with the 2020 authors, translates old names to new ones; it was last updated on 2 April 2025. What none of them does is answer the question people actually type: *is* L. reuteri *homo- or heterofermentative, and says who?*

General AI will answer that. It answers from what it absorbed in training, which may be pre-2020 taxonomy, and it does not mark which part it looked up and which part it made up. In my benchmark (below), Claude Haiku 5.5 without tools:

- gave the wrong current name for 6 of 12 renamed species and kept the old name for a seventh. *Lactobacillus daowaiensis* became "*Lacticaseibacillus*", not *Lactiplantibacillus*; *L. algidus* stayed "*Lactobacillus*", not *Dellaglioa algida*;
- missed the fermentation type for 4 of 12 species. Two got the pre-2020 label "facultatively heterofermentative", and two were called heterofermentative where the record says homofermentative;
- gave the type-strain genome accession for none of 12 species and the type strain for 1 of 12. Here it mostly said it could not answer, which is the right failure.

## How often does "from memory" go wrong?

This July, a study gave 57 language models 200 made-up bacterial names, with a prompt that explicitly allowed "N/A". **In 33.6% of the answers, a model described a species that does not exist.** The rate ran from 0.5% to 92% depending on the model ([Münch et al. 2026](https://doi.org/10.1186/s13059-026-04207-7)).

A bigger model helps. Giving the model something to look at helps more.

## What I built

A curated *Lactobacillaceae* resource on my website: **38 genera, 477 species and subspecies, and 289 old names mapped to the name each one has now**. Each name carries its authority, DOI, type strain and type-strain genome, with fermentation type, metabolism and lifestyle alongside ([nanzhen102.github.io/lactobacillaceae](https://nanzhen102.github.io/lactobacillaceae)).

On top of it sits ***Lactobacillaceae*AI**, a chat box that answers only from that resource.

![[lactobacillaceaeai-demo.gif|380]]

**Figure 1.** The live chat box on the website, recorded 29 November 2026. Two questions: an old name (*Lactobacillus casei*), answered with its current name, and a made-up name (*Lactobacillus fictus*), answered with "not in the database". The answers are shown as text below.

The two answers, as text:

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

The second answer matters more than the first.

## How it works

An agent is a model, a set of tools, and a loop. The model reads the question and picks a tool. The tool runs, and its result goes back to the model, which either calls another tool or writes the answer. The Hugging Face agents course calls this the [Thought → Action → Observation cycle](https://huggingface.co/learn/agents-course/unit1/agent-steps-and-structure); the pattern comes from [ReAct](https://arxiv.org/abs/2210.03629). Anthropic calls the building block an [augmented LLM](https://www.anthropic.com/engineering/building-effective-agents): a model with retrieval, tools and memory.

<style>
.lf{--off:#AD3B6E;--live:#3B6EAD;--lit:#7A7A7A;margin:1.6rem 0 .4rem;border:1px solid var(--lightgray);border-radius:12px;padding:1rem;background:var(--light);font-size:.9rem}
.lf input{position:absolute;opacity:0;pointer-events:none}
.lf-tabs{display:flex;flex-wrap:wrap;gap:.35rem;margin:0 0 1rem}
.lf-tabs label{cursor:pointer;border:1px solid var(--lightgray);border-radius:999px;padding:.22rem .7rem;font-size:.82rem;color:var(--darkgray);user-select:none;background:var(--light)}
.lf-tabs label:hover{border-color:var(--secondary)}
.lf-tabs label b{color:var(--secondary);margin-right:.25rem}
.lf-d{display:grid;grid-template-columns:minmax(0,1fr) 2.2rem minmax(0,1fr) 4.6rem minmax(0,1.5fr);grid-template-rows:auto 2rem auto;align-items:stretch}
.lf-n{border:1.5px solid var(--lightgray);border-radius:10px;padding:.55rem .65rem;background:var(--light);transition:border-color .2s,box-shadow .2s,opacity .2s;line-height:1.35}
.lf-n h4{margin:0 0 .25rem;font-size:.72rem;letter-spacing:.05em;text-transform:uppercase;color:var(--gray);font-weight:600}
.lf-n p{margin:0;font-size:.84rem}
.lf-q{grid-column:1;grid-row:1}
.lf-m{grid-column:3;grid-row:1;display:flex;flex-direction:column;justify-content:center}
.lf-t{grid-column:5;grid-row:1/4}
.lf-a{grid-column:3;grid-row:3}
.lf-ar{display:flex;align-items:center;justify-content:center;color:var(--gray);font-size:1.1rem}
.lf-a1{grid-column:2;grid-row:1}
.lf-a2{grid-column:4;grid-row:1;flex-direction:column;font-size:.68rem;line-height:1.2;text-align:center}
.lf-a2 span{display:block;padding:.15rem 0;border-radius:4px;transition:color .2s,background .2s}
.lf-a2 i{font-style:normal;font-size:1.05rem}
.lf-a3{grid-column:3;grid-row:2}
.lf-loop{grid-column:1;grid-row:3;align-self:center;font-size:.74rem;color:var(--gray);padding-right:.6rem}
.lf-g{margin:.35rem 0 .1rem;font-size:.7rem;font-weight:600;letter-spacing:.03em}
.lf-g.off{color:var(--off)}.lf-g.live{color:var(--live)}.lf-g.lit{color:var(--lit)}
.lf-c{display:flex;flex-wrap:wrap;gap:.2rem}
.lf-c code{font-size:.64rem;padding:.05rem .3rem;border-radius:4px;border:1px solid var(--lightgray);background:transparent;color:var(--gray);transition:all .2s}
.lf-c.off code{border-color:color-mix(in srgb,var(--off) 35%,transparent)}
.lf-c.live code{border-color:color-mix(in srgb,var(--live) 35%,transparent)}
.lf-p{display:none;margin-top:1rem;border-top:1px solid var(--lightgray);padding-top:.8rem;line-height:1.5}
.lf-p p{margin:.2rem 0 .6rem}
.lf-p pre{white-space:pre-wrap;word-break:break-word;font-size:.76rem;background:var(--highlight);border-radius:6px;padding:.55rem .7rem;margin:.35rem 0 .6rem}
.lf-k{display:block;font-size:.72rem;letter-spacing:.05em;text-transform:uppercase;color:var(--gray);margin-bottom:.15rem}
.lf-quote{border-left:3px solid var(--secondary);padding:.15rem .75rem;margin:.5rem 0}
.lf-quote.base{border-left-color:var(--gray)}
.lf-fine{color:var(--gray);font-size:.78rem}
/* active states */
#lf1:checked~.lf-tabs label[for=lf1],#lf2:checked~.lf-tabs label[for=lf2],#lf3:checked~.lf-tabs label[for=lf3],#lf4:checked~.lf-tabs label[for=lf4],#lf5:checked~.lf-tabs label[for=lf5],#lf6:checked~.lf-tabs label[for=lf6]{border-color:var(--secondary);background:var(--highlight);color:var(--dark)}
#lf1:focus-visible~.lf-tabs label[for=lf1],#lf2:focus-visible~.lf-tabs label[for=lf2],#lf3:focus-visible~.lf-tabs label[for=lf3],#lf4:focus-visible~.lf-tabs label[for=lf4],#lf5:focus-visible~.lf-tabs label[for=lf5],#lf6:focus-visible~.lf-tabs label[for=lf6]{outline:2px solid var(--secondary)}
#lf1:checked~.lf-p1,#lf2:checked~.lf-p2,#lf3:checked~.lf-p3,#lf4:checked~.lf-p4,#lf5:checked~.lf-p5,#lf6:checked~.lf-p6{display:block}
#lf1:checked~.lf-d .lf-q,#lf2:checked~.lf-d .lf-m,#lf3:checked~.lf-d .lf-t,#lf4:checked~.lf-d .lf-m,#lf5:checked~.lf-d .lf-a,#lf6:checked~.lf-d .lf-m,#lf6:checked~.lf-d .lf-a{border-color:var(--secondary);box-shadow:0 0 0 3px var(--highlight)}
#lf1:checked~.lf-d .lf-a1,#lf5:checked~.lf-d .lf-a3,#lf6:checked~.lf-d .lf-a3,#lf6:checked~.lf-d .lf-a1{color:var(--secondary)}
#lf3:checked~.lf-d .lf-a2 .go,#lf4:checked~.lf-d .lf-a2 .back{color:var(--secondary);background:var(--highlight)}
#lf3:checked~.lf-d .lf-c code.u,#lf4:checked~.lf-d .lf-c code.u,#lf5:checked~.lf-d .lf-c code.u{color:#fff;background:var(--off);border-color:var(--off)}
#lf6:checked~.lf-d .lf-t,#lf6:checked~.lf-d .lf-a2{opacity:.25}
#lf6:checked~.lf-d .lf-loop{visibility:hidden}
@media (max-width:640px){
.lf-d{grid-template-columns:1fr;grid-template-rows:none}
.lf-q,.lf-m,.lf-t,.lf-a,.lf-ar,.lf-loop{grid-column:1;grid-row:auto}
.lf-a1,.lf-a3{height:1.6rem}.lf-a1{font-size:0}.lf-a1::after{content:"↓";font-size:1.1rem}.lf-a2 i{font-size:0}.lf-a2 .go i::after{content:"↓";font-size:1.05rem}.lf-a2 .back i::after{content:"↑";font-size:1.05rem}
.lf-a2{flex-direction:row;gap:.8rem;padding:.3rem 0}
.lf-q{order:1}.lf-a1{order:2}.lf-m{order:3}.lf-a2{order:4}.lf-t{order:5}.lf-a3{order:6}.lf-a{order:7}.lf-loop{order:8;padding:.4rem 0 0}
}
</style>
<div class="lf" role="group" aria-label="Figure 2: how LactobacillaceaeAI answers one real question">
<input type="radio" name="lf" id="lf1" checked><input type="radio" name="lf" id="lf2"><input type="radio" name="lf" id="lf3"><input type="radio" name="lf" id="lf4"><input type="radio" name="lf" id="lf5"><input type="radio" name="lf" id="lf6">
<div class="lf-tabs"><label for="lf1"><b>1</b>Question</label><label for="lf2"><b>2</b>Thought</label><label for="lf3"><b>3</b>Action</label><label for="lf4"><b>4</b>Observation</label><label for="lf5"><b>5</b>Answer</label><label for="lf6"><b>vs</b>Same model, no tools</label></div>
<div class="lf-d">
<div class="lf-n lf-q"><h4>Question</h4><p>“Is <em>Lactobacillus reuteri</em> homo- or heterofermentative, and who says so?”</p></div>
<div class="lf-ar lf-a1">→</div>
<div class="lf-n lf-m"><h4>Model</h4><p><strong>Claude Haiku 5.5</strong><br>reads the question, picks tools, writes the answer</p></div>
<div class="lf-ar lf-a2"><span class="go"><i>→</i><br>Action</span><span class="back"><i>←</i><br>Observation</span></div>
<div class="lf-n lf-t"><h4>21 tools</h4>
<div class="lf-g off">15 offline lookups · curated tables</div>
<div class="lf-c off"><code class="u">map_old_name</code><code>lookup_species</code><code>get_type_genome</code><code>lookup_genus</code><code class="u">lookup_fermentation</code><code>lookup_pathway</code><code>lookup_gene</code><code>gene_distribution</code><code>lookup_lifestyle</code><code>lookup_isolation</code><code>names_by_year</code><code>name_changes</code><code>whats_new</code><code>explain_decision</code><code>get_expert_notes</code></div>
<div class="lf-g live">4 live checks</div>
<div class="lf-c live"><code>ncbi_name_check</code><code>ncbi_genome_lookup</code><code>lpsn_lookup</code><code>search_pubmed</code></div>
<div class="lf-g lit">2 literature searches</div>
<div class="lf-c lit"><code>search_papers</code><code>search_canon</code></div>
</div>
<div class="lf-ar lf-a3">↓</div>
<div class="lf-loop">↻ Action and Observation repeat, up to 8 steps</div>
<div class="lf-n lf-a"><h4>Answer</h4><p>from the records, with a DOI, or “not in the database”</p></div>
</div>
<div class="lf-p lf-p1"><span class="lf-k">1 · Question</span><p>A real question, asked on 29 November 2026. It uses an old name and asks for a source.</p></div>
<div class="lf-p lf-p2"><span class="lf-k">2 · Thought</span><p>The model needs two records before it can answer: the fermentation type, and what <em>Lactobacillus reuteri</em> is called now. It does not answer yet.</p><p class="lf-fine">This step is my summary of why the next call makes sense; the model’s own reasoning is not logged.</p></div>
<div class="lf-p lf-p3"><span class="lf-k">3 · Action: two tool calls at once</span>
<pre>lookup_fermentation(name = "Lactobacillus reuteri")
map_old_name(name = "Lactobacillus reuteri")</pre>
<p>Both are offline lookups on the curated tables, highlighted among the 21 tools above. They run on the server, not in the model.</p></div>
<div class="lf-p lf-p4"><span class="lf-k">4 · Observation: what the tools returned (excerpt)</span>
<pre>lookup_fermentation →
  name: Limosilactobacillus reuteri
  fermentation_type: heterofermentative
  fermentation_type_from: its genus, Limosilactobacillus
  table1: Qiao &amp; Gänzle 2026, Food Microbiology 134:104945, Table 1
          https://doi.org/10.1016/j.fm.2025.104945
  table1_properties_apply_to: the group this species's genus belongs to,
          not to Limosilactobacillus reuteri as measured</pre>
<pre>map_old_name →
  current_name: Limosilactobacillus reuteri
  authority: (Kandler et al. 1982) Zheng et al. 2020
  lpsn_status: validly published under the ICNP; correct name
  lpsn_record: https://doi.org/10.83108/rn.10805</pre>
<p>Every DOI the answer will use is already here. The record also says how far the claim reaches: the type is recorded for the genus, not measured for this species.</p></div>
<div class="lf-p lf-p5"><span class="lf-k">5 · Answer, written from the records</span>
<p class="lf-quote"><strong>Heterofermentative, as recorded for its genus <em>Limosilactobacillus</em>.</strong> The current name is <strong><em>Limosilactobacillus reuteri</em></strong> (formerly <em>Lactobacillus reuteri</em>). The classification comes from Qiao &amp; Gänzle 2026, Table 1 (<a href="https://doi.org/10.1016/j.fm.2025.104945">10.1016/j.fm.2025.104945</a>). That table is modified from Gänzle 2015 (<a href="https://doi.org/10.1016/j.cofs.2015.03.001">10.1016/j.cofs.2015.03.001</a>) and Qiao et al. 2022. Table 1 is a group-level summary, so the same type applies to the other species in the genus.</p>
<p>Two model calls, two tool calls, then stop.</p></div>
<div class="lf-p lf-p6"><span class="lf-k">Same question · same model and settings · no tools</span>
<p class="lf-quote base">“<em>Lactobacillus reuteri</em> is <strong>heterofermentative</strong>. It ferments glucose through the phosphoketolase pathway… The classification is usually attributed to the species description and later compilations… I’m less certain of the exact author list and journal for the 1980 paper, so please check it before citing.”</p>
<p>The fact is right, but the sources come from memory and it cannot show the reader where to check. It gives no DOI and no record, does not say whether the type was measured for the species or recorded for the genus, and adds a type strain nobody asked for.</p></div>
</div>
<p><strong>Figure 2.</strong> How <em>Lactobacillaceae</em>AI answers a question, shown on one real trace. Click the steps. The model picks tools (Action), reads what they return (Observation), and repeats for at most 8 steps before writing the answer; every DOI, accession or link in the answer comes back from a tool. The trace was recorded on 29 November 2026 with the agent that runs the chat box; the “no tools” answer is the same model with the benchmark’s baseline settings, asked the same day. Tool output is shortened and reformatted from JSON; no values are changed.</p>

*Lactobacillaceae*AI runs on Claude Haiku 5.5 with **21 tools**, and stops after at most 8 steps:

- **15 offline lookups** on the curated tables: old name → current name, species, genus, type-strain genome, fermentation type, 13 carbohydrate pathways, which genera encode an enzyme, lifestyle, isolation source, names per year.
- **4 live checks** against NCBI Taxonomy, NCBI Datasets, LPSN and PubMed, for "is this still current?".
- **2 literature searches**: the 381 papers LPSN links to these names, and the full text of 8 core papers.

The model never types a DOI, an accession or a link itself. Tools return them. The idea is the same as [GeneGPT](https://doi.org/10.1093/bioinformatics/btae075), which had a model call NCBI's web APIs instead of recalling gene facts.


## Does it work?

I wrote a 146-question benchmark in 19 categories: name changes, type strains and genomes, fermentation, pathways, genes, lifestyle, isolation source, made-up names, and questions it should decline. Same model, same settings, with and without the tools:

| | with the resource | same model, no tools |
|---|---|---|
| correct | **145/146** | 51/146 |
| made-up names refused | **10/10** | 4/10 |
| type strain correct | **12/12** | 1/12 |
| invented DOIs or links | **0** | 0 |
| a strain, accession or DOI given where it should have declined or not been asked | **1** | 5 |

![[lactobacillaceaeai-benchmark.png]]

**Figure 3.** Benchmark results, run 22 November 2026: 146 questions in 19 categories. Claude Haiku 5.5 with the curated resource and its tools, against the same model with the same settings and no tools. Answers were graded automatically by a script against the curated release.

The caveats, stated plainly. The questions are generated from the same curated release, so the benchmark tests whether the agent reads the resource correctly, not whether the resource is complete. I loosened the automatic grader after seeing answers, and each rule is recorded. Expert grading is still to come.

> [!note] Where the agent needed help
> - **One unasked record.** In the benchmark the agent gave a real species' correct record when nobody had asked for it (the one entry in the last row of the table). A style rule in its answer guide now covers this case.
> - **One error only a person could catch.** Asked about a fake *Weissella* name, the agent refused correctly, then called *Weissella* "outside the *Lactobacillaceae*". That was true before 2020. **The model's memory was out of date. The resource was not.**

## Three things I learned

**1. Curation is the work; the AI is the easy part.**
Most of this data cannot be scraped. The metabolism layer comes from our review: 98 enzyme slots, with the share of genomes encoding each across 36 genera and 99 species ([Qiao & Gänzle 2026](https://doi.org/10.1016/j.fm.2025.104945)). The paper shows these only as heatmap colour, so the values were rebuilt from the analysis. Lifestyle per species comes from my thesis ([Qiao 2025](https://doi.org/10.7939/83003)). Where sources disagree, the rule is written down: follow LPSN and NCBI. Applying it, 13 old names that appear only in LactoTax were found in neither LPSN nor NCBI. They stay searchable but are not counted.

**2. "Not in the database" has to be a state, not a hope.**
Asking a model to be careful does not make it careful. Here the model can only report what a tool returned, so a missing record stays missing. Asked which species encode maltose phosphorylase, *Lactobacillaceae*AI said its sources hold no per-species list. That is true: our 2026 review did not map that enzyme. A general AI answered the same question with a confident table of species.

**3. Tell the model what to do, and show it.**
My first answer-style file was a list of don'ts, and the habits slipped through. Rewritten as positive rules with example answers, it worked. That is also [Anthropic's own advice](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices): tell Claude what to do instead of what not to do. To change how an answer reads, I now edit an example, not the code.

## Conclusion

With the right tools, a small model answered 145 of 146 benchmark questions and refused every made-up name; without them, the same model got 51. The benchmark tests whether the agent reads the resource correctly, not whether the resource is complete, and expert grading is the next step. What makes the answers right is the curated resource, not the model.

## What it costs

A small model and a short tool loop. So far, the chat box on the website has cost about 2 CAD in total.

## Try it

The best figure for this post is the chat box itself. Open [nanzhen102.github.io/lactobacillaceae](https://nanzhen102.github.io/lactobacillaceae#ask) and click **Ask *Lactobacillaceae*AI** at the bottom right. Ask it something you already know the answer to, and tell me where it is wrong. Every correction makes the list better for the next person.

---

## Acknowledgements

Thanks to Michael Gänzle (University of Alberta), co-author of the review the metabolism data come from ([Qiao & Gänzle 2026](https://doi.org/10.1016/j.fm.2025.104945)), for his questions and for testing the chat box. The name map draws on [LPSN](https://lpsn.dsmz.de/) (DSMZ) and [LactoTax](https://www.lactobacillus.ualberta.ca/) (Sander Wuyts and colleagues).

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

## Citation

Please cite this post as:

Nanzhen Qiao, "LactobacillaceaeAI: an AI that answers from a source, not from memory", November 2026. https://nanzhen102.github.io/lactobacillaceae
