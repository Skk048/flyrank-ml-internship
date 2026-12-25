# Reading and design notes
I compared journal articles, explanatory web essays and model documentation before choosing a single HTML article with a print view. Readers can scan the abstract, inspect exact figures and follow the code without a separate dashboard. These sources informed the presentation. All measurements come from the project notebooks.

## Paper structure

[PLOS Computational Biology, Ten simple rules for structuring papers](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005619)

Use a decision question, a standalone abstract and result headings that describe the evidence. Keep each claim beside its denominator.

## Explaining variation

[Distill, How to Use t-SNE Effectively](https://distill.pub/2016/misread-tsne/)

Compare conditions at the same scale. Show every fold to expose uneven performance. Keep the aggregate view usable without interaction.

## Use and limits

[Model Cards for Model Reporting](https://research.google/pubs/model-cards-for-model-reporting/)

Name the intended user and the action that remains outside the evidence. Report the repeated use of the same validation set.

## Layout

[US Web Design System, Typography](https://designsystem.digital.gov/components/typography/)

Keep paragraphs in a narrow text column. Reserve the wider measure for comparisons. Move navigation above the article on small screens.

## Accessible charts

[W3C WAI, Complex Images](https://www.w3.org/WAI/tutorials/images/complex/)

Include a text takeaway and exact table values. Keep the data readable in monochrome and accessible without a mouse.

## Quantitative scales

[Office for National Statistics, Bar charts](https://service-manual.ons.gov.uk/data-visualisation/chart-types/bar-charts)

Anchor each bar at zero. Use separate scales for prior clicks and decline counts, with direct labels instead of a dual axis.

## Evaluation

[scikit-learn, Cross-validation](https://scikit-learn.org/stable/modules/cross_validation.html)

Explain how client groups move together. Display all five held-out results and state which observations were reused when proposing the queue.

## Reproducibility

[NeurIPS Paper Checklist](https://neurips.cc/public/guides/PaperChecklist)

Expose the data selection, thresholds, exact dependencies, seed and rerun path alongside limits on generalization. Link to a fixed snapshot of the analysis.

## Mobile reflow

[W3C, Reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html)

Fit the page at 320 CSS pixels and let long titles wrap.

## Print

[MDN, Printing](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Media_queries/Printing)

Keep the full findings visible on paper and hide navigation controls.
