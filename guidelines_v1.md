# Annotation Guidelines v1

## 1. Task

You will read short paragraphs from English Wikipedia articles about Uyghur culture. For each paragraph, choose **one label** that describes what the paragraph is **mainly about**.
There are 5 labels:
`language_literature`, `music_dance`, `geography`, `customs`, `other`
Every paragraph gets **exactly one** label. Do not leave any empty and do not use two labels.

## 2. Unit of annotation

One unit = **one paragraph** of a Wikipedia article (the text in the `text` column of the file).

- Read the whole paragraph, but only that paragraph. Do not look at the article title, the surrounding paragraphs or the URL, because the label should be based on the text alone.
- Before annotate PLEASE READ **Chapter3** and **Chapter4** !!
- Paragraphs that mainly list historical events, rulers, dynasties or dates were not selected for this dataset, so you should not meet many of them.
- 

## 3. Labels

### `language_literature`
Paragraphs about the Uyghur language, its writing systems, words and grammar, and about literature: poems, epics, folk tales, written works and their authors.

- Example: [TO FILL: a paragraph about the writing system or a poem]

### `music_dance`
Paragraphs about songs, singing, dance, musical instruments, musical genres (such as the Muqam) and performances.

- Example: [TO FILL: a paragraph about an instrument or the Muqam]

### `geography`
Paragraphs about places and the natural environment: cities, regions, mountains, deserts, rivers, climate and weather, location and size.
- Example: [TO FILL: a paragraph about a city or the climate]

### `customs`
Paragraphs about everyday life and traditions: food and drink, clothing, festivals, family customs, social habits and ways of living.
- Example: [TO FILL: a paragraph about a dish or clothing]

### `other`
Use only if the paragraph's main topic does not fit any of the four labels above (for example architecture, religion, or science).
- Example: [TO FILL: a paragraph that fits no other label]

`other` is **not** for paragraphs you are unsure about. If a paragraph fits two labels, follow the rules in section 4 and pick one of them.

## 4. Unclear cases ！！

1. **Main topic, not time period.** Label by what the paragraph is mainly about, not by the dates it mentions. A paragraph that mentions a century or a ruler but is mainly about music is `music_dance`. A paragraph about the climate of a city that also says when the city was founded is `geography`.
2. **Two topics in one paragraph.** Decide by the **first sentence**: which topic does it introduce? Use that label.
3. **Poetry and music.** If the paragraph is mainly about the words, story or author of a sung poem or epic, choose `language_literature`. If it is mainly about the melody, performance or instruments, choose `music_dance`.
4. **Instruments.** Paragraphs about how an instrument looks, is made or is played are `music_dance`.
5. **Festivals.** Choose `music_dance` if the paragraph is mainly about the songs and dances; choose `customs` if it is mainly about food, clothing or rituals.
6. **Language history.** A paragraph about how the language or writing system developed is `language_literature`.
7. **Still unsure after rules 1 to 6.** Pick the label you think fits best. Use `other` only if none of the four labels applies at all.


## 5. Format

- Write the label in a new column called `label` in your copy of the file.
- Copy the label names exactly as written above: lowercase, with an underscore where shown, and no spaces.
- Do not change the other columns.
- Annotate on your own, using only these guidelines.
