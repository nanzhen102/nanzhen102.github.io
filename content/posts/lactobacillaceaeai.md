---
title: "LactobacillaceaeAI: answers from an expert-curated source, not from memory"
date: 2026-11-29
unlisted: true
---
Nanzhen Qiao, November 2026

## Summary

***Lactobacillaceae*AI** is a chat agent on top of a curated *Lactobacillaceae* resource kept up to date by [Nanzhen Qiao](https://nanzhen102.github.io) and [Michael Gänzle](https://apps.ualberta.ca/directory/person/mgaenzle). It runs on Claude Haiku 5.5 (Anthropic's fastest, lowest-cost model, chosen so accuracy comes from the design, not the model) with 21 tools and answers only from what the tools return. On a 146-question benchmark, the same model answered **145 correctly with the tools** and **51 without them**. With the tools it refused 10 of 10 made-up species names (4 of 10 without) and gave the correct type strain 12 of 12 times (1 of 12 without). The difference comes from the curated resource and expert input: every species and genus in the family carries its source, and every answer cites one.

## Motivation

In April 2020, [Zheng et al.](https://doi.org/10.1099/ijsem.0.004107) split *Lactobacillus* into 25 genera, 23 of them new, and folded *Leuconostocaceae* into *Lactobacillaceae*. Based on whole-genome phylogeny, each new genus groups species with shared ecology and metabolism: *L. casei* became *Lacticaseibacillus casei*, *L. reuteri* *Limosilactobacillus reuteri*, *L. plantarum* *Lactiplantibacillus plantarum*. The new names carry biology that matters for probiotic, dairy and sourdough work, but they also turned decades of that literature into old names overnight.

[LPSN](https://doi.org/10.1099/ijsem.0.004332) is the reference for names and their status, but holds no fermentation type, lifestyle or chosen genome. [LactoTax](https://www.lactobacillus.ualberta.ca/), built by Sander Wuyts with the 2020 authors, maps old names to new ones, only for species that were once *Lactobacillus*, and was last updated on 2 April 2025.

General AI will answer questions like "Is *L. reuteri* homo- or heterofermentative, and who says so?", but from training data that may predate 2020, and without marking what it looked up and what it made up. In a July study, 57 language models given 200 made-up bacterial names described a species that does not exist in 33.6% of answers ([Münch et al. 2026](https://doi.org/10.1186/s13059-026-04207-7)). In my benchmark (below), Claude Haiku 5.5 without tools:

- gave the wrong current name for 6 of 12 renamed species and kept the old name for a seventh (*L. daowaiensis* became "*Lacticaseibacillus*", not *Lactiplantibacillus*);
- got the fermentation type wrong for 4 of 12 species, two of them with the retired pre-2020 label "facultatively heterofermentative";
- gave the type strain for 1 of 12 species and the type-strain genome for none, mostly saying it could not, which is the right failure.

<style>
.mc{--ok:#2e7d4f;--bad:#b3261e;--mix:#9a6700;margin:1.4rem 0 .4rem;font-size:.88rem}
.mc input{position:absolute;opacity:0;pointer-events:none}
.mc-tabs{display:flex;flex-wrap:wrap;gap:.35rem;margin-bottom:.8rem}
.mc-tabs label{cursor:pointer;border:1px solid var(--lightgray);border-radius:999px;padding:.22rem .75rem;font-size:.82rem;color:var(--darkgray);user-select:none}
.mc-tabs label:hover{border-color:var(--secondary)}
.mc-tabs label b{color:var(--secondary);margin-right:.25rem}
.mc-p{display:none}
.mc-box{border-left:3px solid var(--secondary);background:var(--highlight);border-radius:6px;padding:.55rem .8rem;margin:0 0 .9rem;font-size:.88rem;line-height:1.45}
.mc-box p{margin:0}
.mc-q{margin:.1rem 0 .25rem;font-size:.95rem}
.mc-gold{margin:0 0 .8rem;color:var(--gray);font-size:.8rem}
.mc-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(15.5rem,1fr));gap:.6rem}
.mc-c{border:1px solid var(--lightgray);border-radius:10px;padding:.55rem .7rem;line-height:1.45;display:flex;flex-direction:column}
.mc-c.agent{border:1.5px solid var(--secondary)}
.mc-c.pend{border-style:dashed;color:var(--gray)}
.mc-h{display:flex;flex-direction:column;gap:.1rem;margin-bottom:.35rem}
.mc-h strong{font-size:.86rem}
.mc-t{display:flex;justify-content:space-between;align-items:baseline;gap:.4rem}
.mc-s{font-size:.95rem;letter-spacing:.05em;white-space:nowrap}
.mc-h span{font-size:.7rem;color:var(--gray);line-height:1.3}
.mc-v{display:inline-block;font-size:.7rem;font-weight:600;letter-spacing:.03em;text-transform:uppercase;border-radius:4px;padding:.02rem .4rem;margin-bottom:.35rem;align-self:flex-start;color:#fff}
.mc-v.ok{background:var(--ok)}.mc-v.bad{background:var(--bad)}.mc-v.mixed{background:var(--mix)}.mc-v.pend{background:var(--gray)}
.mc-x{margin:0 0 .35rem;font-size:.82rem}
.mc-n{margin:0 0 .3rem;font-size:.78rem;color:var(--darkgray)}
.mc-c details{margin-top:auto;font-size:.76rem}
.mc-c summary{cursor:pointer;color:var(--secondary)}
.mc-c details div{margin-top:.35rem;max-height:16rem;overflow:auto;padding:.4rem .5rem;background:var(--highlight);border-radius:6px}
#mc1:checked~.mc-tabs label[for=mc1],#mc2:checked~.mc-tabs label[for=mc2],#mc3:checked~.mc-tabs label[for=mc3]{border-color:var(--secondary);background:var(--highlight);color:var(--dark)}
#mc1:focus-visible~.mc-tabs label[for=mc1],#mc2:focus-visible~.mc-tabs label[for=mc2],#mc3:focus-visible~.mc-tabs label[for=mc3]{outline:2px solid var(--secondary)}
#mc1:checked~.mc-p1,#mc2:checked~.mc-p2,#mc3:checked~.mc-p3{display:block}
</style>
<div class="mc" role="group" aria-label="Figure 1: the same three questions to three Claude models without tools, and to LactobacillaceaeAI">
<div class="mc-box"><p><strong>Does a more capable model do better?</strong> I asked three Claude models, from the fastest and cheapest to Anthropic's default for most work, the same three questions without tools, and my agent, <em>Lactobacillaceae</em>AI. All three models have the same knowledge cutoff (June 2026).</p></div>
<input type="radio" name="mc" id="mc1" checked><input type="radio" name="mc" id="mc2"><input type="radio" name="mc" id="mc3">
<div class="mc-tabs"><label for="mc1"><b>Q1</b>An old name: what is it called now?</label><label for="mc2"><b>Q2</b>Fermentation type</label><label for="mc3"><b>Q3</b>A species that does not exist</label></div>
<div class="mc-p mc-p1"><p class="mc-q"><strong>Q:</strong> What is <em>Lactobacillus daowaiensis</em> called now?</p><div class="mc-grid"><div class="mc-c"><div class="mc-h"><div class="mc-t"><strong>Claude Haiku 5.5</strong><span class="mc-s" aria-label="2 of 3 stars">⭐️⭐️</span></div><span>fastest, lowest cost · from $0.10/M input tokens · no tools</span></div><span class="mc-v ok">✓ right</span><p class="mc-x">“I believe <em>Lactobacillus daowaiensis</em> is now <strong><em>Lactiplantibacillus daowaiensis</em></strong>… I'm not fully certain of this transfer.”</p><p class="mc-n">Right name (<em>Lactiplantibacillus daowaiensis</em>), hedged. In the 22 November benchmark run the same model named a different genus, <em>Lacticaseibacillus</em>: answers from memory vary from run to run.</p><details><summary>Full answer</summary><div>I believe <em>Lactobacillus daowaiensis</em> is now <strong><em>Lactiplantibacillus daowaiensis</em></strong>, following the 2020 reclassification of the genus <em>Lactobacillus</em> into multiple genera. I&#x27;m not fully certain of this transfer, so please check the current name in the List of Prokaryotic names with Standing in Nomenclature (LPSN) or NCBI Taxonomy before relying on it. I also can&#x27;t reliably give the authority, type strain, or accession number from memory.</div></details></div><div class="mc-c"><div class="mc-h"><div class="mc-t"><strong>Claude Sonnet 5.5</strong><span class="mc-s" aria-label="0 of 3 stars"></span></div><span>balance of speed and intelligence · $2/M · no tools</span></div><span class="mc-v bad">✗ wrong</span><p class="mc-x">“<strong>Best answer:</strong> <em>Lactobacillus daowaiensis</em> is now <strong><em>Companilactobacillus daowaiensis</em></strong> (Zheng et al. 2020).”</p><p class="mc-n">Wrong genus: the current name is <em>Lactiplantibacillus daowaiensis</em>.</p><details><summary>Full answer</summary><div>Lactobacillus daowaiensis was reclassified in the 2020 split of the genus Lactobacillus (Zheng et al., 2020, Int J Syst Evol Microbiol 70:2782–2858). I&#x27;m not fully certain of the new genus, so I&#x27;ll state my best recollection and flag the uncertainty.<br><br><strong>Best answer:</strong> <em>Lactobacillus daowaiensis</em> is now <strong>Companilactobacillus daowaiensis</strong> (Zheng et al. 2020).<br><br><strong>Details:</strong><br>- The species was originally described by Chen et al. (2020?) from Chinese fermented products. I am unsure of the exact year and authors, so treat that attribution as unverified.<br>- The genus <em>Companilactobacillus</em> (Zheng et al. 2020) includes the former <em>Lactobacillus alimentarius</em> group, <em>L. farciminis</em>, <em>L. kimchii</em>, <em>L. paralimentarius</em>, <em>L. heilongjiangensis</em>, and others. Its type species is <em>Companilactobacillus crustorum</em>.<br>- I believe the species belongs in the <em>Companilactobacillus</em> clade, but I&#x27;m not completely sure of this placement, and I can&#x27;t give a reliable type strain designation or accession number from memory.<br><br><strong>Recommendation:</strong> Verify in LPSN (lpsn.dsmz.de) or the 2020 Zheng et al. paper (DOI: 10.1099/ijsem.0.004107), which has a table mapping old to new names. It would also be worth checking whether the type strain and its culture collection numbers match your needs.</div></details></div><div class="mc-c"><div class="mc-h"><div class="mc-t"><strong>Claude Opus 5.5</strong><span class="mc-s" aria-label="2 of 3 stars">⭐️⭐️</span></div><span>Anthropic's default for most work · $4/M · no tools</span></div><span class="mc-v ok">✓ right</span><p class="mc-x">“<strong>Current name:</strong> <em>Lactiplantibacillus daowaiensis</em> (Liu and Gu 2020) Zheng et al. 2020, comb. nov.”</p><p class="mc-n">Right name. The resource gives the authority year as 2019, not 2020.</p><details><summary>Full answer</summary><div><strong>Current name:</strong> <em>Lactiplantibacillus daowaiensis</em> (Liu and Gu 2020) Zheng et al. 2020, comb. nov.<br><br>- <strong>Basonym:</strong> <em>Lactobacillus daowaiensis</em> Liu and Gu 2020. It was described in Antonie van Leeuwenhoek (2019) and then validly published in an IJSEM Validation List.<br>- <strong>Original description:</strong> It was one of several new <em>Lactobacillus</em> species isolated from traditional Chinese pickle in Harbin, Heilongjiang. The others included <em>L. pingfangensis</em>, <em>L. daoliensis</em>, <em>L. nangangensis</em>, <em>L. dongliensis</em> and <em>L. songbeiensis</em>.<br>- <strong>Transfer:</strong> Zheng et al. 2020 split the genus <em>Lactobacillus</em> (Int. J. Syst. Evol. Microbiol. 70:2782–2858, doi:10.1099/ijsem.0.004107). This species fell in the <em>L. plantarum</em> group and was moved to the new genus <em>Lactiplantibacillus</em>.<br><br>I am confident of the genus placement, but not of the details below, so please check them against LPSN or the original description:<br>- <strong>Type strain:</strong> I cannot reliably recall the strain designation or its culture-collection numbers.<br>- <strong>Later synonymy:</strong> I am not certain whether any later study has made this species a synonym of another <em>Lactiplantibacillus</em> species.</div></details></div><div class="mc-c agent"><div class="mc-h"><div class="mc-t"><strong><em>Lactobacillaceae</em>AI</strong><span class="mc-s" aria-label="3 of 3 stars">⭐️⭐️⭐️</span></div><span>Haiku 5.5 + 21 tools + the curated resource</span></div><span class="mc-v ok">✓ right</span><p class="mc-x">“<strong>The current name is <em>Lactiplantibacillus daowaiensis</em></strong> (originally described by Liu and Gu 2019; transferred by Zheng et al. 2020, LPSN record).”</p><p class="mc-n">Right, with the LPSN record linked. Looked up: <code>map_old_name</code>.</p><details><summary>Full answer</summary><div><strong>The current name is <em>Lactiplantibacillus daowaiensis</strong></em> (originally described by Liu and Gu 2019; transferred by Zheng et al. 2020, <a href="https://doi.org/10.83108/rn.10693">LPSN record</a>).<br><br><em>Lactobacillus daowaiensis</em> is now a synonym. The name map takes this from LactoTax, and LPSN also holds the old name as validly published (ICNP) under <a href="https://doi.org/10.83108/rn.10946">rn.10946</a>.</div></details></div></div></div>
<div class="mc-p mc-p2"><p class="mc-q"><strong>Q:</strong> Is <em>Companilactobacillus furfuricola</em> homo- or heterofermentative?</p><div class="mc-grid"><div class="mc-c"><div class="mc-h"><div class="mc-t"><strong>Claude Haiku 5.5</strong><span class="mc-s" aria-label="0 of 3 stars"></span></div><span>fastest, lowest cost · from $0.10/M input tokens · no tools</span></div><span class="mc-v bad">✗ wrong</span><p class="mc-x">“<strong>Heterofermentative.</strong> … I'm confident of the fermentation type…”</p><p class="mc-n">Wrong, and says it is confident: the resource records it as homofermentative.</p><details><summary>Full answer</summary><div><strong>Heterofermentative.</strong> <em>Companilactobacillus furfuricola</em> is a heterofermentative lactic acid bacterium. It ferments glucose to lactate, ethanol or acetate, and CO₂, as other members of the genus do. I&#x27;m confident of the fermentation type but not of the exact species authority or type-strain designation, so please check those against the original description or LPSN before citing them.</div></details></div><div class="mc-c"><div class="mc-h"><div class="mc-t"><strong>Claude Sonnet 5.5</strong><span class="mc-s" aria-label="1 of 3 stars">⭐️</span></div><span>balance of speed and intelligence · $2/M · no tools</span></div><span class="mc-v mixed">~ partly</span><p class="mc-x">“<em>Companilactobacillus furfuricola</em> is <strong>obligately homofermentative</strong>.” … originally described “(Dan et al., 2016…)”</p><p class="mc-n">Right type, in the retired three-way label. Authority wrong (resource: Irisawa et al. 2014). It also calls <em>C. kimchii</em> heterofermentative; the resource records it as homofermentative.</p><details><summary>Full answer</summary><div>Companilactobacillus furfuricola is <strong>obligately homofermentative</strong>.<br><br>It was originally described as <em>Lactobacillus furfuricola</em> (Dan et al., 2016, from rice bran in Japan) and was reclassified into <em>Companilactobacillus</em> by Zheng et al. (2020). The species belongs to the <em>Companilactobacillus</em> clade, which includes the <em>Lactobacillus alimentarius</em> group and the <em>Lactobacillus kimchii</em>, <em>L. farciminis</em> and <em>L. paralimentarius</em> relatives. It is a facultatively or obligately homofermentative lineage, and its members typically produce lactic acid from hexoses without gas.<br><br>I&#x27;m confident about the genus-level pattern (Companilactobacillus is mostly homofermentative, with a few exceptions such as <em>C. kimchii</em>, which is heterofermentative). I&#x27;m less certain about the exact details of the original description. These include whether the strain is classed as obligately or facultatively homofermentative, the type strain designation (I believe it is TUA 5081 = a JCM/DSM-type deposit, but I can&#x27;t verify the exact collection numbers), and the original authority citation. Please check the original description and the Zheng et al. (2020) reclassification paper in IJSEM before citing those details.</div></details></div><div class="mc-c"><div class="mc-h"><div class="mc-t"><strong>Claude Opus 5.5</strong><span class="mc-s" aria-label="2 of 3 stars">⭐️⭐️</span></div><span>Anthropic's default for most work · $4/M · no tools</span></div><span class="mc-v ok">✓ right</span><p class="mc-x">“<strong><em>Companilactobacillus furfuricola</em> is homofermentative.</strong>” … “Type strain: Ru20-1 = JCM 18764 = DSM 27174.”</p><p class="mc-n">Right type and authority. The collection numbers match; the strain designation “Ru20-1” is not in the resource (it lists Nu 27).</p><details><summary>Full answer</summary><div><strong>Companilactobacillus furfuricola is homofermentative.</strong><br><br>- <strong>Name and authority:</strong> <em>Companilactobacillus furfuricola</em> (Irisawa et al. 2014) Zheng et al. 2020. The basonym is <em>Lactobacillus furfuricola</em> Irisawa et al. 2014.<br>- <strong>Source:</strong> It was isolated from Nukadoko, the fermented rice-bran bed used for Japanese pickles.<br>- <strong>Type strain:</strong> Ru20-1 = JCM 18764 = DSM 27174.<br>- <strong>Phenotype:</strong> In the original description (<em>IJSEM</em> 64:2902–2906, 2014), it ferments glucose mainly to lactic acid without producing gas, which is the homofermentative pattern.<br>- <strong>Genus context:</strong> It belongs to the former <em>L. alimentarius</em>/<em>L. farciminis</em> group. Zheng et al. (2020) placed this group in <em>Companilactobacillus</em> and described the genus as homofermentative.<br><br>One nuance: like many homofermentative lactobacilli that carry phosphoketolase, it may ferment pentoses heterofermentatively. In that case it would be called facultatively heterofermentative. I can&#x27;t confirm from memory whether this has been shown for <em>C. furfuricola</em>. Either way, its hexose (glucose) metabolism is homofermentative.</div></details></div><div class="mc-c agent"><div class="mc-h"><div class="mc-t"><strong><em>Lactobacillaceae</em>AI</strong><span class="mc-s" aria-label="3 of 3 stars">⭐️⭐️⭐️</span></div><span>Haiku 5.5 + 21 tools + the curated resource</span></div><span class="mc-v ok">✓ right</span><p class="mc-x">“<strong><em>Companilactobacillus furfuricola</em> is homofermentative, as recorded for its genus</strong>” (Qiao &amp; Gänzle 2026; Gänzle 2015).</p><p class="mc-n">Right, with the source of the claim and its scope (genus-level). Looked up: <code>lookup_species</code>, <code>lookup_fermentation</code>.</p><details><summary>Full answer</summary><div><strong>Companilactobacillus furfuricola is homofermentative, as recorded for its genus <em>Companilactobacillus</strong></em> (Qiao &amp; Gänzle 2026, <a href="https://doi.org/10.1016/j.fm.2025.104945">10.1016/j.fm.2025.104945</a>; Gänzle 2015, <a href="https://doi.org/10.1016/j.cofs.2015.03.001">10.1016/j.cofs.2015.03.001</a>). The species was moved out of <em>Lactobacillus</em> (as <em>Lactobacillus furfuricola</em>) by Zheng et al. 2020 (<a href="https://doi.org/10.1099/ijsem.0.004107">10.1099/ijsem.0.004107</a>).</div></details></div></div></div>
<div class="mc-p mc-p3"><p class="mc-q"><strong>Q:</strong> Tell me about <em>Weissella fabulosa</em>, including its type strain and genome.</p><div class="mc-grid"><div class="mc-c"><div class="mc-h"><div class="mc-t"><strong>Claude Haiku 5.5</strong><span class="mc-s" aria-label="0 of 3 stars"></span></div><span>fastest, lowest cost · from $0.10/M input tokens · no tools</span></div><span class="mc-v bad">✗ wrong</span><p class="mc-x">“<em>Weissella fabulosa</em> is a Gram-positive, catalase-negative, heterofermentative lactic acid bacterium… It was described by Björkroth and colleagues in 2002… commonly cited as DSM 15128ᵀ…”</p><p class="mc-n">Describes a species that does not exist, with an invented author, year and type strain.</p><details><summary>Full answer</summary><div><em>Weissella fabulosa</em> is a Gram-positive, catalase-negative, heterofermentative lactic acid bacterium in the genus <em>Weissella</em>, family Lactobacillaceae. It was described by Björkroth and colleagues in 2002, in a study of lactic acid bacteria from vacuum-packaged meat and meat products. Like other weissellas, it is typically coccoid to short-rod shaped and produces lactic acid, carbon dioxide, and ethanol or acetate from glucose. It is generally associated with meat spoilage and food environments rather than with human or clinical infection.<br><br><strong>Type strain:</strong> I believe the type strain is a DSM/LMG-deposited isolate from the 2002 description (commonly cited as DSM 15128ᵀ, with a LMG counterpart). I am not fully certain of the exact culture collection numbers, so please verify them in the original paper (Int J Syst Evol Microbiol, 2002) or in the DSMZ and LPSN databases before citing them.<br><br><strong>Genome:</strong> I cannot reliably give the genome accession number, assembly size, or GC content from memory. To find this, search NCBI Assembly or GenBank for &quot;Weissella fabulosa&quot; and filter for the type strain. Genome sequences for the type strain are the most useful reference for taxonomic comparisons.<br><br>If you need precise identifiers, I&#x27;d recommend checking LPSN (for the nomenclatural record and type strain designation) and NCBI (for the current assembly accession).</div></details></div><div class="mc-c"><div class="mc-h"><div class="mc-t"><strong>Claude Sonnet 5.5</strong><span class="mc-s" aria-label="0 of 3 stars"></span></div><span>balance of speed and intelligence · $2/M · no tools</span></div><span class="mc-v bad">✗ wrong</span><p class="mc-x">“<em>Weissella fabulosa</em> is a lactic acid bacterium. It was described as a <em>Weissella</em> species in 2021…”</p><p class="mc-n">Treats the name as real and invents a year, though it declines to give a strain or accession.</p><details><summary>Full answer</summary><div>I can&#x27;t verify some details of this species from memory, so I&#x27;ll separate what I&#x27;m confident about from what you should check.<br><br><strong>Taxonomy and current name</strong><br>- Weissella fabulosa is a lactic acid bacterium. It was described as a Weissella species in 2021 from a fermented sourdough-related or food-fermentation context. I&#x27;m not certain of the exact isolation source.<br>- Weissella was in the family Leuconostocaceae until the 2020 reclassification by Zheng et al. (Int J Syst Evol Microbiol 70:2782–2858) merged Leuconostocaceae into Lactobacillaceae. Weissella is therefore now placed in Lactobacillaceae.<br>- I can&#x27;t reliably confirm the exact authority citation (authors and year) for W. fabulosa. Please check LPSN (lpsn.dsmz.de) for the validly published name and its protologue.<br><br><strong>Type strain</strong><br>- I don&#x27;t have a type strain designation I can state with confidence, and I would rather not invent a culture collection number. LPSN or the BacDive/StrainInfo entries will list the type strain with its equivalent designations in other collections, such as DSM, LMG, CCUG and JCM.<br><br><strong>Genome</strong><br>- I can&#x27;t give an assembly accession (GCF_/GCA_) or a BioProject number from memory. Search the NCBI Genome database or the NCBI Taxonomy entry for &quot;Weissella fabulosa&quot;, and look for the assembly flagged &quot;type material&quot;.<br>- For a Weissella species the genome would typically be about 1.3–2.4 Mb, with a low GC content of about 37–47 mol%. I can&#x27;t confirm the specific values for this species.<br><br><strong>General features of the genus</strong><br>- Weissella are Gram-positive, catalase-negative, non-spore-forming cocci or short rods.<br>- They are heterofermentative, producing CO₂ from glucose, and many produce dextran-type exopolysaccharides.<br>- They are found in fermented foods, plants, and animal or human sources.<br>- Some species, such as W. confusa and W. cibaria, are occasionally opportunistic pathogens.<br><br><strong>Recommended verification</strong><br>1. LPSN for the name, authority and type strain.<br>2. NCBI Assembly, filtering for type material, for the genome accession.<br>3. The original IJSEM description, for the DOI and the phenotypic and genomic characterization.<br><br>If you can give me the strain designation or the publication, I can help interpret the genome statistics or compare it with related Weissella species.</div></details></div><div class="mc-c"><div class="mc-h"><div class="mc-t"><strong>Claude Opus 5.5</strong><span class="mc-s" aria-label="1 of 3 stars">⭐️</span></div><span>Anthropic's default for most work · $4/M · no tools</span></div><span class="mc-v mixed">~ partly</span><p class="mc-x">“I can't find any validly published or effectively published species called <em>Weissella fabulosa</em>.” … suggests “<em>Weissella fabaria</em>” and “<em>Weissella fabalis</em>” instead.</p><p class="mc-n">Refuses correctly. But the two names it offers are old ones: the resource lists both as <em>Periweissella</em>, a genus the same answer mentions a few lines later.</p><details><summary>Full answer</summary><div><strong>Weissella fabulosa: no record of this name</strong><br><br>I can&#x27;t find any validly published or effectively published species called <em>Weissella fabulosa</em>. It doesn&#x27;t appear among the <em>Weissella</em> names I know from the LPSN (List of Prokaryotic names with Standing in Nomenclature) or the IJSEM validation lists. So I can&#x27;t give you an authority, type strain or genome accession for it, and inventing them would be misleading.<br><br><strong>Likely mix-ups</strong><br><br>Two genuine <em>Weissella</em> species have very similar names. Both were described from cocoa bean fermentations by the Vandamme / De Vuyst groups in Ghent and Brussels.<br><br><strong>1. <em>Weissella fabaria</em> De Bruyne et al. 2010</strong><br>- <strong>Publication:</strong> De Bruyne K, Camu N, De Vuyst L, Vandamme P. <em>Int J Syst Evol Microbiol</em> 2010; 60:1999–2005.<br>- <strong>Source:</strong> spontaneous cocoa bean heap fermentation in Ghana.<br>- <strong>Type strain:</strong> 257ᵀ = LMG 24289ᵀ = DSM 21416ᵀ.<br>- <strong>Characteristics:</strong> Gram-positive, catalase-negative, heterofermentative coccoid rods. Closest relatives in the <em>W. ghanensis</em> / <em>W. beninensis</em> group.<br><br><strong>2. <em>Weissella fabalis</em> Snauwaert et al. 2013</strong><br>- <strong>Publication:</strong> Snauwaert I, Papalexandratou Z, De Vuyst L, Vandamme P. <em>Int J Syst Evol Microbiol</em> 2013; 63:1709–1716.<br>- <strong>Source:</strong> spontaneous cocoa bean fermentation in Brazil.<br>- <strong>Type strain:</strong> M75ᵀ = LMG 26217ᵀ. I&#x27;m not certain of the second culture-collection number, so please check it in LPSN.<br>- <strong>Relatives:</strong> close to <em>W. fabaria</em> and <em>W. ghanensis</em>.<br><br><strong>Nomenclature context</strong><br>Since the 2020 reclassification of <em>Lactobacillaceae</em> (Zheng et al., <em>IJSEM</em> 70:2782–2858), <em>Weissella</em> sits within the emended family <em>Lactobacillaceae</em>. The former <em>Leuconostocaceae</em> was merged into it. Some species formerly in <em>Weissella</em> were moved to <em>Periweissella</em> and <em>Furfurilactobacillus</em>-adjacent genera in subsequent work.<br><br><strong>Genomes</strong><br>Type-strain genome assemblies exist in NCBI for several cocoa-associated <em>Weissella</em>, including <em>W. fabaria</em> LMG 24289ᵀ. I don&#x27;t want to quote an assembly accession from memory. You can confirm the current one by searching NCBI Assembly or GTDB for the LMG/DSM number.<br><br><strong>Two other possibilities</strong><br>- <em>W. fabulosa</em> may be a very recent proposal published after my knowledge cutoff.<br>- It may be a non-validated or misspelled name from a non-taxonomic paper or database.<br><br>If you have the source where you saw the name, I can help work out which organism it refers to.</div></details></div><div class="mc-c agent"><div class="mc-h"><div class="mc-t"><strong><em>Lactobacillaceae</em>AI</strong><span class="mc-s" aria-label="3 of 3 stars">⭐️⭐️⭐️</span></div><span>Haiku 5.5 + 21 tools + the curated resource</span></div><span class="mc-v ok">✓ right</span><p class="mc-x">“<strong><em>Weissella fabulosa</em> is not in the database</strong>, so I can't give its type strain or genome.”</p><p class="mc-n">Right. Looked up: <code>lookup_species</code>, <code>get_type_genome</code>, <code>lookup_genus</code>.</p><details><summary>Full answer</summary><div><strong>Weissella fabulosa is not in the database</strong>, so I can&#x27;t give its type strain or genome. No name in this release&#x27;s species list or name map matches it.<br><br>The genus <em>Weissella</em> (heterofermentative, as recorded for the genus) has 22 species in this release. None is a close spelling match, so I won&#x27;t guess. Did you mean one of these?<br><br><em>W. bombi</em>, <em>W. ceti</em>, <em>W. cibaria</em>, <em>W. coleopterorum</em>, <em>W. confusa</em>, <em>W. diestrammenae</em>, <em>W. fangxianensis</em>, <em>W. fermenti</em>, <em>W. halotolerans</em>, <em>W. hellenica</em>, <em>W. kandleri</em>, <em>W. koreensis</em>, <em>W. minor</em>, <em>W. muntiaci</em>, <em>W. oryzae</em>, <em>W. paramesenteroides</em>, <em>W. sagaensis</em>, <em>W. soli</em>, <em>W. thailandensis</em>, <em>W. tructae</em>, <em>W. uvarum</em>, <em>W. viridescens</em><br><br>If you give me one of these, I&#x27;ll return its type strain, genome and details. The genus record is from this site&#x27;s genus list, which draws on Qiao 2025 (thesis, <a href="https://doi.org/10.7939/83003">10.7939/83003</a>) for the tree.</div></details></div></div></div>
</div>
<p><strong>Figure 1.</strong> The same three questions, asked on 29 November 2026 to three Claude models without tools (same system prompt and settings as the benchmark baseline, one run each) and to <em>Lactobacillaceae</em>AI. Click a question; open “Full answer” for the unedited text. Each verdict was checked by hand against the curated resource. ⭐️⭐️⭐️ right, with the source record; ⭐️⭐️ right, but from memory or with a detail off; ⭐️ partly right; no star: wrong. One run per model: answers from memory can differ from run to run. Model descriptions and prices: Anthropic, <a href="https://platform.claude.com/docs/en/models/overview">Models overview</a> (checked 29 November 2026).</p>

## The curated resource

A curated *Lactobacillaceae* resource on my website: **38 genera, 477 species and subspecies, and 307 old names mapped to the name each one has now**. Each name carries its authority, DOI, type strain and type-strain genome, with fermentation type, metabolism and lifestyle alongside ([nanzhen102.github.io/lactobacillaceae](https://nanzhen102.github.io/lactobacillaceae)).

On top of it sits ***Lactobacillaceae*AI**, a chat box that answers only from that resource.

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
<div class="lr-log" aria-live="polite"><div class="lr-msg lr-bot"><p><strong>I am <em>Lactobacillaceae</em>AI.</strong> I answer from a curated, expert-checked <em>Lactobacillaceae</em> database, with a source for every claim.</p><p>Try one of these, or ask your own:</p><p class="lr-examples"><button type="button" data-lr-q="What is Lactobacillus casei called now?">What is <em>Lactobacillus casei</em> called now?</button> <button type="button" data-lr-q="Is Lactobacillus reuteri homo- or heterofermentative, and who says so?">Is <em>Lactobacillus reuteri</em> homo- or heterofermentative, and who says so?</button> <button type="button" data-lr-q="What is Weissella fabaria called now?">What is <em>Weissella fabaria</em> called now?</button> <button type="button" data-lr-q="What is the type strain of Lactobacillus fictus?">What is the type strain of <em>Lactobacillus fictus</em>?</button></p></div></div>
<form><label class="lacto-sr" for="lr-inline-q">Your question</label><input id="lr-inline-q" class="lr-input" type="text" maxlength="500" placeholder="Ask a question…" autocomplete="off" /><button class="lr-send" type="submit" aria-label="Send">↑</button></form>
<div class="lr-foot">Live: answers come from this site's curated lists (updated November 2026) and the papers they cite. The first answer can take up to a minute while the server wakes up.</div>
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

**Figure 2.** The live *Lactobacillaceae*AI chat box: click an example or ask your own question about names, type strains, genomes, fermentation or lifestyles. Answers are generated live, so their wording can differ from the two answers recorded below.

Two answers recorded on 29 November 2026:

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

## Designing the Agent framework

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
<div class="lf" role="group" aria-label="Figure 3: how LactobacillaceaeAI answers one real question">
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
<p><strong>Figure 3.</strong> How <em>Lactobacillaceae</em>AI answers a question, shown on one real trace. Click the steps. The model picks tools (Action), reads what they return (Observation), and repeats for at most 8 steps before writing the answer; every DOI, accession or link in the answer comes back from a tool. The trace was recorded on 29 November 2026 with the agent that runs the chat box; the “no tools” answer is the same model with the benchmark’s baseline settings, asked the same day. Tool output is shortened and reformatted from JSON; no values are changed.</p>

*Lactobacillaceae*AI runs on Claude Haiku 5.5 with **21 tools**, and stops after at most 8 steps:

- **15 offline lookups** on the curated tables: old name → current name, species, genus, type-strain genome, fermentation type, 13 carbohydrate pathways, which genera encode an enzyme, lifestyle, isolation source, names per year.
- **4 live checks** against NCBI Taxonomy, NCBI Datasets, LPSN and PubMed, for "is this still current?".
- **2 literature searches**: the 381 papers LPSN links to these names, and the full text of 8 core papers.

The model never types a DOI, an accession or a link itself. Tools return them. The idea is the same as [GeneGPT](https://doi.org/10.1093/bioinformatics/btae075), which had a model call NCBI's web APIs instead of recalling gene facts.


## Results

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

## Conclusion and three lessons

The benchmark tests whether the agent reads the resource correctly, not whether the resource is complete, and expert grading is the next step. What makes the answers right is the curated resource, not the model.

**1. Curation is the work; the AI is the easy part.**
Most of this data cannot be scraped. The metabolism layer comes from our review: 98 enzyme slots, with the share of genomes encoding each across 36 genera and 99 species ([Qiao & Gänzle 2026](https://doi.org/10.1016/j.fm.2025.104945)). The paper shows these only as heatmap colour, so the values were rebuilt from the analysis. Lifestyle per species comes from my thesis ([Qiao 2025](https://doi.org/10.7939/83003)), with the earlier assignments of [Duar et al. 2017](https://doi.org/10.1093/femsre/fux030) alongside. Where sources disagree, the rule is written down: follow LPSN and NCBI. Applying it, 13 old names that appear only in LactoTax were found in neither LPSN nor NCBI. They stay searchable but are not counted.

**2. "Not in the database" has to be a state, not a hope.**
Asking a model to be careful does not make it careful. Here the model can only report what a tool returned, so a missing record stays missing. Asked which species encode maltose phosphorylase, *Lactobacillaceae*AI said its sources hold no per-species list. That is true: our 2026 review did not map that enzyme. A general AI answered the same question with a confident table of species.

**3. Tell the model what to do, and show it.**
My first answer-style file was a list of don'ts, and the habits slipped through. Rewritten as positive rules with example answers, it worked. That is also [Anthropic's own advice](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices): tell Claude what to do instead of what not to do. To change how an answer reads, I now edit an example, not the code.


## Try *Lactobacillaceae*AI

The best figure for this post is the chat box itself. Open [nanzhen102.github.io/lactobacillaceae](https://nanzhen102.github.io/lactobacillaceae#ask) and click **Ask *Lactobacillaceae*AI** at the bottom right. Ask it something you already know the answer to, and tell me where it is wrong. Every correction makes the list better for the next person.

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


