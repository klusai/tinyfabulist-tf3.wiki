<h2>What the Agreement Metric Scores / Measures</h2>
<p>If you use a metric inspired by <a href="https://aclanthology.org/2025.depling-1.4.pdf">Assessing the Agreement Competence of Large Language Models</a>, or a version you extend (MAS with subject-verb, noun-adjective etc.), here’s what it concretely captures:</p>

Feature | What is being tested | Why it matters
-- | -- | --
Subject-Verb Agreement (Person, Number) | Does the model correctly match person/number between subject and verb (including in harder contexts: relative clauses, long distance, attractors) | Many grammatical errors stem from mismatches here; critical for intelligibility in Romanian and similar languages
Noun-Adjective Agreement (Gender, Number) | Does adjective match gender/number of the noun it modifies, even in adjectival phrases, predicative adjectives, etc. | Romanian has gender & number rules; adjectives that disagree are clearly ungrammatical or awkward
Determiner-Noun Agreement | Definite/indefinite articles (or demonstratives, possessives) matching gender/number of noun | Very frequent in Romanian; also error type that humans notice immediately
Performance in adversarial settings | For example, an “attractor” noun between controller and target; relative clauses; distance grows; less frequent forms (plural, feminine etc.) | These probe whether the model has really learned abstractions (agreement rules), rather than relying on superficial surface patterns or proximity heuristics
Probability or surprisal difference between correct vs incorrect variants | Not just whether the model can produce the correct form, but whether it prefers it over wrong alternatives under the same context | Helps distinguish weak vs strong certainty in the model; more robust for ranking checkpoints


<hr>
<h2>Why This is Especially Useful for Base Models</h2>
<ul>
<li>
<p>Base models often are pretrained with general data; their grammatical competence (especially for rarer forms) emerges gradually. Agreement scoring reveals that emergence.</p>
</li>
<li>
<p>They often haven’t seen instruction-fine tuning or human-preference data; grammatical competence is a foundational aspect of “good generation” even before other tasks.</p>
</li>
<li>
<p>When deciding which base checkpoint to freeze or which to carry forward for fine tuning, ranking by agreement lets you make more informed choices (not just by loss, but by linguistic quality).</p>
</li>
</ul>