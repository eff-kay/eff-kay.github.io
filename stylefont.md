# How much of a style guide fits in a font?

I deleted two spaces from a line of JavaScript and the last word changed color.

```
return "return"; // return
```

I was playing with [Geist Mono Highlight](https://geist-mono-highlight.vercel.app/), an experimental font [Shu shared on X](https://x.com/shuding/status/2135014212271550877). The first “return” was pink. The second was green. The third should have been gray, since it was in a comment.

On my screen, the last word wrapped onto the next line. It was pink.

I took out the spaces on either side of the two slashes.

```
return "return";//return
```

Now the slashes and the last word fit together on the same line. The word turned gray.

I liked this bug almost as much as the demo. It gave away where the syntax highlighter was running.

## How do you color half a textarea?

A textarea gives you a string. If you want three occurrences of the same word to appear in three different colors, where do you put the markup?

One way to do it is to keep two copies of the text. You let the user type in a transparent textarea and draw a highlighted copy underneath. Then you get to spend your afternoon figuring out why the cursor is three pixels to the left of the letter you’re editing.

Shu’s demo lets you switch between Geist Mono and Geist Mono Highlight. Try it with the cursor in the middle of a word. The colors come and go. You’re still editing the same plain text in the same textarea.

The browser has to turn characters into drawings before it can put anything on the screen. Those drawings are called glyphs. A font can give the browser several glyphs for the same character and instructions for choosing one based on its neighbors. You’ve probably seen a font join an f and an i into a ligature.

Now imagine that several versions of the letter r have exactly the same outline and width. One is pink, one is green and one is gray. If you can work out what role the word plays while the browser is choosing glyphs, you have a syntax highlighter.

## Where the colors come from

Shu had already built [GPU Lexer](https://gpu-lexer.vercel.app/). It splits source code into words, whitespace, line breaks and symbols. A small model uses nearby text and context from the file to assign labels such as keyword, string, comment and function. You can give it a piece of code without first telling it which programming language you’re using.

In Geist Mono Highlight, Shu put a compressed version of that model into Geist Mono. The font groups characters into words and looks in both directions for clues to their roles. The browser’s OpenType engine does this work on the CPU as it shapes the text. You can use the font without WebGPU, a JavaScript tokenizer or a grammar for each language.

There’s a nice detail in [the playground](https://geist-mono-highlight.vercel.app/#playground). Turn the theme off and push syntax depth up to 100. The keywords get heavier and the comments get lighter. The letters stay put. The same predictions that drive the six color themes can drive the weight of the type.

That also explains my disappearing comment. While you edit, the browser can hand the font one visible line at a time. If the slashes are in the previous chunk, the font has lost a rather important clue. Shu’s read-only preview uses JavaScript to arrange the text so the font can see across lines. The font still picks the colors.

The bit I kept coming back to was that a prediction could be a drawing. An editor that knows how to display the font already knows how to show you the result.

## What if each project had its own font?

At DocsAlot we spend a lot of time working with other people’s documentation. Give me a few pages from a project and I can usually pick up conventions nobody thought to put in a style guide. Which words get abbreviated? Is that the name of a product or the name of a command? How does the team write its own name?

I wanted to try a fairly specific version of Shu’s idea. Could I send a new contributor a font made from our docs, have them select it in their editor, and get a useful review comment before they’d even saved the file?

I built [Stylefont](https://stylefont.docsalot.dev/) to try it. Here’s a sentence you can test with the [DocsAlot font](https://github.com/slashml/stylefont/blob/main/DocsAlot.ttf).

> Connect Github to Docsalot, then import your OpenApi spec.

The font draws a red wave under “Github”, “Docsalot” and “OpenApi”. Change them to “GitHub”, “DocsAlot” and “OpenAPI” and the waves disappear. The letters you typed are still the ones you get when you copy the sentence.

The sample font uses a handpicked list of names. To build one for an unfamiliar project, I had two questions. Which spellings should go into the font? And once we’ve agreed on a spelling, how do we mark every other way of writing it?

## Learning a convention once

For a custom font, you give Stylefont a public documentation page or paste a sample. It keeps the original capitalization. Lowercase the input first and “OpenAPI” and “OpenApi” become the same training example.

The browser trains a small classifier. It takes the spellings it finds on the page as tentative positive examples. It makes negative examples by flipping one letter’s case at a time, skipping variants that also occur on the page. It looks at the whole token and sequences of two and three characters. The score and the frequency of each spelling help rank the suggestions you see.

You get the final say. A reference page might contain “openapi” in a hundred file paths and “OpenAPI” in three sentences. Taking a vote would be a terrible way to decide how to write the heading.

Once you approve “OpenAPI”, the compiler can throw away a lot of work. Seven letters give us 128 capitalization variants. We can describe the 127 we want to flag with two instructions. Leave the exact spelling alone. Otherwise, match the whole word allowing either case at each position.

Those instructions go into the OpenType glyph substitution table, GSUB. Each letter in a match gets an alternate glyph with a little piece of a wavy line underneath. Set the letters next to each other and the pieces join up.

This works offline in editors with contextual alternates enabled. The wave is part of the drawing, which has one slightly embarrassing consequence. If you print a draft with the font active, you can print your mistakes in red.

## Can you measure how much a paragraph sounds like your docs?

I also tried giving the font a second job. Shu used the choice of glyph to show a prediction. I wanted to see what I could get out of the distance between glyphs.

For the sample I used 29 pages each from DocsAlot and Backboard. I trained a logistic regression to tell the two collections apart using the frequencies of adjacent letters within words. For a custom URL, the browser compares chunks of your page against those 58 reference pages.

This time I deliberately ignored case. That leaves 26 × 26 possible letter pairs. Each gets a weight in the font’s positioning table, GPOS, where a type designer might ordinarily adjust the space between an A and a V.

Take “docs”. In [our font](https://github.com/slashml/stylefont/blob/main/DocsAlot.json), the weights for “do”, “oc” and “cs” are −50, −40 and −30. The typesetter adds those adjustments as it lays out the word. Measure it once with kerning on and once with kerning off. The ordinary widths of the letters cancel out.

You can check the arithmetic with Node and HarfBuzz’s hb-shape installed.

```
git clone https://github.com/slashml/stylefont
cd stylefont
node measure.cjs docs
```

```
do -50
oc -40
cs -30
{ off: 2314, on: 2194, delta: -120, expected: -120 }
```

There’s one wrinkle. The model learns from frequencies per hundred pairs, while the typesetter adds raw counts. For a paragraph with N pairs, I multiply the score before the sigmoid by N/100. This preserves its sign for N greater than zero and lets me fold one hundredth of the intercept into each pair’s weight. I scale and round those weights to integers, which can flip a close call.

The browser demo uses the sign of that difference to pick the closer sample. The magnitude is in units of length. It would be a stretch to call it a measure of good writing.

I tried two more sentences.

> The client deletes the server.

> The server deletes the client.

Both got 36 font units wider. Moving entire words around preserves every letter pair the model counts. If you’re the client, you probably care about the difference.

## The next rule I’d like to write

Here’s a line I’d use as a test for the next version.

> Save your OpenApi spec as openapi.yaml.

I want a wave under the first occurrence and a quiet life for the second. I ran that sentence through HarfBuzz with DocsAlot.ttf. It flagged both. The period looks like a perfectly reasonable place for a word to end.

I’d start by keeping the examples that led to each rule. When someone approves “OpenAPI”, show them a few matches from prose, filenames and code blocks. Let them approve an exception for “openapi.yaml”. Then compile that longer exception ahead of the general rule and test the resulting font against the original examples.

There’s a limit to how far I’d take this. A font can see the letters in a filename if the editor gives them to it together. Knowing that a paragraph belongs to a fenced code block three lines up is a job I’d leave to the editor.

That’s why I keep thinking about those two spaces in Shu’s demo. Before I put another rule in a font, I’d like to know the smallest piece of text a person needs to see to make the same decision. Then I’d check whether the font gets to see it too.
