# How much of a style guide fits in a font?

When you change the font in your code editor, you expect a few things to look different. Maybe you can finally tell a lowercase l from the number 1. Maybe the two characters in an arrow have joined up. You’d be a little surprised if changing the font also turned on syntax highlighting.

That’s what [Shu built with Geist Mono Highlight](https://x.com/shuding/status/2135014212271550877). He took Geist Mono, a monospaced typeface for writing code, and made a version that can pick out keywords, strings and comments as you type. You can try it in [an ordinary text box on his site](https://geist-mono-highlight.vercel.app/). There’s a switch above the code. One setting gives you plain text. The other gives you syntax highlighting. The switch changes the font.

To appreciate how odd that is, it helps to look at a job your editor does hundreds of times a day.

```
return "return"; // return
```

The first “return” tells JavaScript to give a value back to the caller. The second is the value it gives back, a string containing six letters. The third is a fairly useless comment.

An editor usually has some knowledge of the language you’re writing in. It can recognize an opening quote, keep track of where the string ends and treat everything after the two slashes as a comment. Your color theme then decides what each of those things should look like. You can change your programming font a dozen times and the editor will keep making the same decisions about those three words.

Shu put enough of that decision-making into the font itself that you can get three colors in a plain HTML textarea. That last detail is what got me.

## Why a textarea is such a good demo

On a regular web page you can wrap a word in a span and give it a color. Try putting a span in a textarea and you’ll be editing the angle brackets along with the rest of your text.

One workaround is to keep two copies of the text. You type in a transparent textarea while a second layer underneath shows the highlighted code. Then you get to spend your afternoon figuring out why the cursor is three pixels to the left of the letter you’re editing.

Shu’s version takes advantage of a decision the browser has to make even when it’s drawing plain text. Which shape should it draw for each character?

Those shapes are called glyphs. OpenType lets a font supply several glyphs for the same character and rules for choosing one based on its neighbors. You’ve probably seen a font join an f and an i into a ligature. A color font gives you another possibility. You can draw the same letter r in exactly the same place, but in pink, green or gray.

That leaves the interesting part. How does a font know it’s inside a string?

## Where the colors come from

Shu had already built [GPU Lexer](https://gpu-lexer.vercel.app/). It splits source code into words, whitespace, line breaks and symbols. A small model uses nearby text and context from the file to assign labels such as keyword, string, comment and function. You can give it a piece of code without first telling it which programming language you’re using.

In Geist Mono Highlight, Shu put a compressed version of that model into Geist Mono. The font groups characters into words and looks in both directions for clues to their roles. The browser’s OpenType engine does this work on the CPU as it shapes the text. You can use the font without WebGPU, a JavaScript tokenizer or a grammar for each language.

There’s a nice detail in [the playground](https://geist-mono-highlight.vercel.app/#playground). Turn the theme off and push syntax depth up to 100. The keywords get heavier and the comments get lighter. The letters stay put. The same predictions that drive the six color themes can drive the weight of the type.

## The two spaces

I tried the line with the three returns in Shu’s demo. The first word came out pink and the second green. The last one was pink again.

On my screen, the text box was just wide enough to fit the two slashes at the end of the first line. The last “return” wrapped onto the next one. So I deleted the spaces on either side of the slashes.

```
return "return";//return
```

The last word hopped back up next to the slashes and turned gray.

As far as JavaScript was concerned, I’d changed absolutely nothing. As far as the font was concerned, I’d just supplied the missing evidence that the word was in a comment.

While you edit, the browser can hand the font one visible line at a time. Shu’s read-only preview uses JavaScript to arrange the text so the font can see across lines. The font still picks the colors.

I found myself wondering what else you could teach a font to notice. Code has a convenient set of conventions about what words mean and how to display them. A team writing documentation has conventions too, although you sometimes have to read quite a few pages to figure out what they are.

## What if each project had its own font?

At DocsAlot we spend a lot of time working with other people’s documentation. Which words get abbreviated? Is that the name of a product or the name of a command? How does the team write its own name?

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

Just to be sure, I tried “deletes client the server the”.

Still 36.

Then I added an s.

> The client deletes the servers.

43.

I looked up “rs” in the kerning table. Sure enough, +7.

I opened Shu’s demo to see a font color some JavaScript. Somehow I’d ended up pluralizing nouns to check a typesetter’s arithmetic.
