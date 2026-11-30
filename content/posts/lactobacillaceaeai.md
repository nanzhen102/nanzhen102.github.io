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

![[lactobacillaceaeai-demo.gif]]
**Figure 1.** The live chat box on the website, recorded 27 November 2026. Two questions: an old name (*Lactobacillus casei*), answered with its current name, and a made-up name (*Lactobacillus fictus*), answered with "not in the database". The answers are shown as text below.

The two answers, as text:

> **Q:** What is *Lactobacillus casei* called now?
> **A:** ***Lacticaseibacillus casei*** (formerly *Lactobacillus casei*) is the current name. It was validly published under the ICNP, with authority (Orla-Jensen 1916) Zheng et al. 2020, and LPSN lists it as the correct name. …
> *looked up: map_old_name*

> **Q:** What is the type strain of *Lactobacillus fictus*?
> **A:** ***Lactobacillus fictus*** **is not in the database**, so I can't give its type strain. Did you mean one of these? …

The second answer matters more than the first.

## How it works

An agent is a model, a set of tools, and a loop. The model reads the question and picks a tool. The tool runs, and its result goes back to the model, which either calls another tool or writes the answer. The Hugging Face agents course calls this the [Thought → Action → Observation cycle](https://huggingface.co/learn/agents-course/unit1/agent-steps-and-structure); the pattern comes from [ReAct](https://arxiv.org/abs/2210.03629). Anthropic calls the building block an [augmented LLM](https://www.anthropic.com/engineering/building-effective-agents): a model with retrieval, tools and memory.

![[lactobacillaceaeai-loop.png]]
**Figure 2.** How *Lactobacillaceae*AI answers a question. The model picks a tool (Action), reads what the tool returns (Observation), and repeats for at most 8 steps before writing the answer. The offline tools read the curated resource; every DOI, accession or link in the answer comes back from a tool.

*Lactobacillaceae*AI runs on Claude Haiku 5.5 with **21 tools**, and stops after at most 8 steps:

- **15 offline lookups** on the curated tables: old name → current name, species, genus, type-strain genome, fermentation type, 13 carbohydrate pathways, which genera encode an enzyme, lifestyle, isolation source, names per year.
- **4 live checks** against NCBI Taxonomy, NCBI Datasets, LPSN and PubMed, for "is this still current?".
- **2 literature searches**: the 381 papers LPSN links to these names, and the full text of 8 core papers.

The model never types a DOI, an accession or a link itself. Tools return them. The idea is the same as [GeneGPT](https://doi.org/10.1093/bioinformatics/btae075), which had a model call NCBI's web APIs instead of recalling gene facts.

<style>
.lt-fig{margin:1.6rem 0;border:1px solid var(--lightgray);border-radius:10px;padding:1rem 1rem .6rem;background:var(--light)}
.lt-fig input{position:absolute;opacity:0;pointer-events:none}
.lt-q{font-size:.95rem;margin:0 0 .8rem;color:var(--dark)}
.lt-tabs{display:flex;flex-wrap:wrap;gap:.4rem;margin-bottom:.8rem}
.lt-tabs label{cursor:pointer;border:1px solid var(--lightgray);border-radius:999px;padding:.25rem .75rem;font-size:.85rem;color:var(--darkgray);background:var(--light);user-select:none}
.lt-tabs label:hover{border-color:var(--secondary)}
.lt-tabs label b{color:var(--secondary);margin-right:.3rem}
.lt-panel{display:none;font-size:.9rem;line-height:1.5}
.lt-panel p{margin:.3rem 0 .6rem}
.lt-panel pre{white-space:pre-wrap;word-break:break-word;font-size:.78rem;background:var(--highlight);border-radius:6px;padding:.6rem .7rem;margin:.4rem 0 .7rem}
.lt-tag{display:inline-block;font-size:.72rem;letter-spacing:.04em;text-transform:uppercase;color:var(--gray);margin-bottom:.2rem}
.lt-note{border-left:3px solid var(--secondary);padding:.2rem .7rem;margin:.6rem 0;color:var(--darkgray)}
.lt-base{border-left:3px solid var(--gray)}
#lt1:checked~.lt-tabs label[for=lt1],#lt2:checked~.lt-tabs label[for=lt2],#lt3:checked~.lt-tabs label[for=lt3],#lt4:checked~.lt-tabs label[for=lt4],#lt5:checked~.lt-tabs label[for=lt5]{border-color:var(--secondary);background:var(--highlight);color:var(--dark)}
#lt1:checked~.lt-p1,#lt2:checked~.lt-p2,#lt3:checked~.lt-p3,#lt4:checked~.lt-p4,#lt5:checked~.lt-p5{display:block}
#lt1:focus-visible~.lt-tabs label[for=lt1],#lt2:focus-visible~.lt-tabs label[for=lt2],#lt3:focus-visible~.lt-tabs label[for=lt3],#lt4:focus-visible~.lt-tabs label[for=lt4],#lt5:focus-visible~.lt-tabs label[for=lt5]{outline:2px solid var(--secondary)}
</style>
<div class="lt-fig" role="group" aria-label="Figure 3: one question, step by step">
<p class="lt-q"><strong>Question:</strong> “Is <em>Lactobacillus reuteri</em> homo- or heterofermentative, and who says so?”</p>
<input type="radio" name="lt" id="lt1" checked><input type="radio" name="lt" id="lt2"><input type="radio" name="lt" id="lt3"><input type="radio" name="lt" id="lt4"><input type="radio" name="lt" id="lt5">
<div class="lt-tabs"><label for="lt1"><b>1</b>Thought</label><label for="lt2"><b>2</b>Action</label><label for="lt3"><b>3</b>Observation</label><label for="lt4"><b>4</b>Answer</label><label for="lt5"><b>vs</b>Same model, no tools</label></div>
<div class="lt-panel lt-p1"><span class="lt-tag">Step 1 · the model reads the question</span><p>The question uses an old name and asks for a source. The model needs two records: the fermentation type, and what <em>Lactobacillus reuteri</em> is called now. It does not answer yet.</p><p style="color:var(--gray);font-size:.8rem">This step is my summary of why the next call makes sense; the model’s own reasoning is not logged.</p></div>
<div class="lt-panel lt-p2"><span class="lt-tag">Step 2 · the model calls two tools at once</span>
<pre>lookup_fermentation(name = "Lactobacillus reuteri")
map_old_name(name = "Lactobacillus reuteri")</pre>
<p>Both are offline lookups on the curated tables. They run on the server, not in the model.</p></div>
<div class="lt-panel lt-p3"><span class="lt-tag">Step 3 · what the tools returned (excerpt)</span>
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
<div class="lt-panel lt-p4"><span class="lt-tag">Step 4 · the answer, written from the records</span>
<p class="lt-note"><strong>Heterofermentative, as recorded for its genus <em>Limosilactobacillus</em>.</strong> The current name is <strong><em>Limosilactobacillus reuteri</em></strong> (formerly <em>Lactobacillus reuteri</em>). The classification comes from Qiao &amp; Gänzle 2026, Table 1 (<a href="https://doi.org/10.1016/j.fm.2025.104945">10.1016/j.fm.2025.104945</a>). That table is modified from Gänzle 2015 (<a href="https://doi.org/10.1016/j.cofs.2015.03.001">10.1016/j.cofs.2015.03.001</a>) and Qiao et al. 2022. Table 1 is a group-level summary, so the same type applies to the other species in the genus.</p>
<p>Two model calls, two tool calls, then stop.</p></div>
<div class="lt-panel lt-p5"><span class="lt-tag">The same question, same model and settings, no tools</span>
<p class="lt-note lt-base">“<em>Lactobacillus reuteri</em> is <strong>heterofermentative</strong>. It ferments glucose through the phosphoketolase pathway… The classification is usually attributed to the species description and later compilations… I’m less certain of the exact author list and journal for the 1980 paper, so please check it before citing.” It then adds a type strain nobody asked for, with “please verify”.</p>
<p>The fact is right, but the sources are from memory and it cannot show the reader where to check. It gives no DOI and no record, and it does not say whether the type was measured for the species or recorded for the genus.</p></div>
</div>
<p><strong>Figure 3.</strong> One real question, step by step. Click a step. The trace was recorded on 29 November 2026 with the same agent that runs the chat box; the “no tools” answer is the same model with the benchmark’s baseline settings, asked the same day. Tool output is shortened and reformatted from JSON; no values are changed.</p>

## Three things I learned

**1. Curation is the work; the AI is the easy part.**
Most of this data cannot be scraped. The metabolism layer comes from our review: 98 enzyme slots, with the share of genomes encoding each across 36 genera and 99 species ([Qiao & Gänzle 2026](https://doi.org/10.1016/j.fm.2025.104945)). The paper shows these only as heatmap colour, so the values were rebuilt from the analysis. Lifestyle per species comes from my thesis ([Qiao 2025](https://doi.org/10.7939/83003)). Where sources disagree, the rule is written down: follow LPSN and NCBI. Applying it, 13 old names that appear only in LactoTax were found in neither LPSN nor NCBI. They stay searchable but are not counted.

**2. "Not in the database" has to be a state, not a hope.**
Asking a model to be careful does not make it careful. Here the model can only report what a tool returned, so a missing record stays missing. Asked which species encode maltose phosphorylase, *Lactobacillaceae*AI said its sources hold no per-species list. That is true: our 2026 review did not map that enzyme. A general AI answered the same question with a confident table of species.

**3. Tell the model what to do, and show it.**
My first answer-style file was a list of don'ts, and the habits slipped through. Rewritten as positive rules with example answers, it worked. That is also [Anthropic's own advice](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices): tell Claude what to do instead of what not to do. To change how an answer reads, I now edit an example, not the code.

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
**Figure 4.** Benchmark results, run 22 November 2026: 146 questions in 19 categories. Claude Haiku 5.5 with the curated resource and its tools, against the same model with the same settings and no tools. Answers were graded automatically by a script against the curated release.

The caveats, stated plainly. The questions are generated from the same curated release, so the benchmark tests whether the agent reads the resource correctly, not whether the resource is complete. I loosened the automatic grader after seeing answers, and each rule is recorded. Expert grading is still to come.

> [!note] Where the agent needed help
> - **One unasked record.** In the benchmark the agent gave a real species' correct record when nobody had asked for it (the one entry in the last row of the table). A style rule in its answer guide now covers this case.
> - **One error only a person could catch.** Asked about a fake *Weissella* name, the agent refused correctly, then called *Weissella* "outside the *Lactobacillaceae*". That was true before 2020. **The model's memory was out of date. The resource was not.**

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
