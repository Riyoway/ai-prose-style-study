# AI Prose Style Study

Repeated paragraph structure can stand out across texts with very different vocabulary. This study examines what readers notice in AI-generated prose, how GPT and Claude differed in specific experiments, and what an editor can change. The examples cover nine languages.

[November 2026 update](2026-11-update.md) · [Nine-language literature review](evidence.md) · [Worked edits](examples.md)

## November 2026 update

ChatGPT began rolling out its GPT-6.2 Sol-based Chat version on 23 November. Claude's current lineup includes Sonnet 5.5, Opus 5.5, and Fable 5.2. The update covers these versions and the settings in which they were evaluated. [OpenAI release notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes) · [Claude model lineup](https://platform.claude.com/docs/en/models/overview)

Two published Japanese tests illustrate why the task belongs beside the model name. In a short explainer, Fable 5.2 came in 11 characters below GPT-6.2 Sol. In a workplace summary, it came in 137 characters above Sol. Both were single runs, and the tasks and software differed between the tests. The numbers are useful for checking a specific length budget. [FeelFlow's short explainer](https://feelflow.net/blog/2026-11-gpt-6-2-astra-sol-comparison/) · [ISH Group's workplace tests](https://www.wantedly.com/companies/ishg/post_articles/1107654)

In 1,200 English stories from the same 400 prompts, the median number of blank-line-separated blocks was 10 for Astra 6.2, 14 for Fable 5.2, and 13 for Opus 5.5. The task is constrained fiction, and the update records how the counts were obtained. [Matched fiction analysis](2026-11-update.md#recount-of-1200-matched-english-fiction-outputs)

## What readers noticed in earlier studies

- **An opening or conclusion that does little work.** In a study of English nonfiction, frequent users of writing models described generic introductions, conclusions that repeated the article, and passages that explained ideas without giving the reader new information. Recurring contrasts and three-part lists were among the sentence patterns they mentioned. The reported frequencies describe their explanations, including explanations for incorrect judgments. [Russell et al.](https://aclanthology.org/2025.acl-long.267/)
- **The same outline applied to different subjects.** A 2025 study compared the questions that successive passages answered in creative writing and obituaries. Replacing vocabulary can leave that sequence in place. The recurrence depended on the models and the genre. [Namuduri et al.](https://arxiv.org/abs/2504.09373)
- **General language where the reader needs a fact.** Multilingual readers cited missing dates, names, and other concrete details when describing generated news and answers. They also noted differences in local expression and in how writers varied their structure. In some tasks they preferred the model-written text. [Wang et al.](https://aclanthology.org/2026.acl-long.639/)
- **Polish that fits the wrong setting.** In an English corpus comparison, instruction-tuned models often packed information into nouns and participial clauses. That register can suit some technical prose. In a German reading-task study, reviewers found that dense wording and frequent linking expressions could coexist with weak explanations of how facts were connected. [Reinhart et al.](https://www.pnas.org/doi/10.1073/pnas.2422455122) · [Drackert et al.](https://www.cambridge.org/core/journals/annual-review-of-applied-linguistics/article/how-good-are-llms-in-generating-input-texts-for-reading-tasks-in-german-as-a-foreign-language/7E4BDD5DA784AF506718D8D4821A5074)

English Wikipedia editors have documented habits they encounter in submitted prose, including inflated claims of significance, repeated antithesis, triplets, and outlook sections with little content. The guide reflects their experience with encyclopedia articles. [Wikipedia editor guidance](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)

Readers' hunches can be misleading. English-speaking participants in one profile study often treated contractions and first-person wording as signs of a human author and made mistakes when relying on them. In a Polish translation experiment, the sampled Claude configuration used more dashes than the sampled GPT configuration across eight translations of one excerpt. To establish authorship, check the source and how the text was produced. [Jakesch et al.](https://arxiv.org/abs/2206.07271) · [Sopot and Kenny](https://aclanthology.org/2026.stygenai-1.6/)

## A practical editing pass

1. Read the source notes and a few pieces written for the same audience. Identify the decision, action, or question the piece serves.
2. Read the first sentence of each paragraph. Give each paragraph a distinct job. Move the actual change, answer, or action ahead of background that readers can look up later.
3. Replace general promises with information the reader can use. A date, condition, command, observation, or named responsibility belongs in the draft when the source supports it. Keep qualifiers that affect the meaning.
4. Read the result in the target language. Check forms of address, terms, sentence breaks, and locale conventions. Use lists for genuine sequences and groups. Use prose where readers need the relationship between ideas.
5. Check the edited text against the source on a final read. Pay particular attention to quotations, commitments, and what has actually been verified.
