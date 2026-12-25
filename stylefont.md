# How much of a style guide fits in a font?

I built a font that can tell you how we write our company’s name. It also gives these two sentences exactly the same score.

> The client deletes the server.

> The server deletes the client.

I checked. Both sentences get 36 font units wider when I turn on kerning. If you’re the client, you probably care about the difference.

This started with [Michael Chomsky’s Slop Sans](https://x.com/michael_chomsky/status/2135554079753711864), which built on an idea from Shuding. What caught my attention was the output of the classifier. You could read it by measuring the width of a line of text.

At DocsAlot, I wanted to try this with a company’s documentation. A lot of our style guide already exists as examples scattered across hundreds of pages. Could I give someone a font made from those pages and have it carry some of our editorial decisions into whatever editor they happen to use?

I ended up putting two things in the same TrueType file. One is a statistical model of the docs. The other is a short list of decisions an editor has made. The most useful bug I ran into was a reminder of why I needed both.

## How to run a dot product by typesetting a word

Take the word “docs”. It has three adjacent pairs of letters, “do”, “oc” and “cs”. The [weights for the DocsAlot font](https://github.com/slashml/stylefont/blob/main/DocsAlot.json) are −50, −40 and −30 respectively.

A linear classifier would multiply the count of each pair by its weight and add up the results. For this word every count is one, so the sum is −120.

A typesetter already knows how to do that addition. Normally a font designer might want to tuck an A a little closer to a V. The font tells the typesetter how much to adjust the distance it advances after drawing the first letter. I used that same mechanism to store a weight for every pair of lowercase English letters in the OpenType glyph positioning table, GPOS.

Here’s the entire experiment. With Node and HarfBuzz’s hb-shape installed, run these commands.

```
git clone https://github.com/slashml/stylefont
cd stylefont
node measure.cjs docs
```

I get this output.

```
do -50
oc -40
cs -30
{ off: 2314, on: 2194, delta: -120, expected: -120 }
```

The script asks HarfBuzz to lay out the same word twice, once with kerning disabled and once with it enabled. Subtracting the two widths cancels out the ordinary widths of the glyphs. What’s left is the sum we calculated by hand.

## What the 676 numbers mean

For the sample font, I took 29 pages from DocsAlot and 29 from Backboard. I lowercased each page, split it into runs of a through z, and counted pairs within each word. That gives me 26 × 26 possible features.

I trained a logistic regression on pair frequencies per hundred pairs. There’s a small wrinkle here. The typesetter adds up raw counts, and the model also has an intercept. How do you get the two to agree?

Suppose a paragraph has N pairs. Divide the model’s score before the sigmoid by 100 and multiply it by N. For any paragraph with at least one pair, the sign stays the same. Now each occurrence contributes its learned weight plus one hundredth of the intercept. That’s a number I can put in the font.

I multiply those numbers by 80 and round to integers. Rounding can flip a close call. The [browser demo](https://stylefont.docsalot.dev/) measures the difference in width and uses its sign to pick the closer sample. A tie gets reported as “No signal”.

This also explains the two sentences at the top. Moving whole words around preserves every pair I count. Even a change in subject matter can move the score more than an edit to the prose. I wouldn’t use it to grade a writer.

## Why the underline needs a separate rule

In an early demo, “OpenApi” slipped through without an underline. That raised a question. What about “OpenaPI”? There are 128 ways to capitalize those seven letters. All of them look identical to the paragraph model.

When you give [Stylefont](https://stylefont.docsalot.dev/) a public docs URL, it compares the page with the 58 reference pages for the spacing experiment. For names, I keep the original spelling around. A separate classifier sees words as they appear on the page, along with examples made by flipping the case of individual letters. It uses the token and short sequences of characters to help rank candidate spellings. You review the suggestions before building the font.

That review matters. A page might use “openapi” in a command and “OpenAPI” in the sentence explaining it. Both can be right. The font has no idea which part of a Markdown file is a shell command.

Once you choose “OpenAPI”, the compiler writes a rule into the glyph substitution table, GSUB. It skips the preferred spelling and matches either case at each position for the remaining whole-word variants. Each matching glyph gets swapped for a copy with a piece of a wavy underline drawn underneath it.

The text stays exactly as you typed it. Copy “Github” into another app and you’ll still have “Github”. Switch fonts and the warning goes away. Print the page with the font active and the warning can end up on paper.

The underlines work offline in editors that support and enable contextual alternates. The browser demo has its own highlighting code, so I also [test the generated fonts directly](https://github.com/slashml/stylefont/blob/main/check.cjs) with HarfBuzz.

## What I’d put in the next font

I’d keep the list of names short enough that someone can read it in one sitting. I’d also make it easy to see the sentences each suggestion came from. If “openapi” turns up 80 times in code blocks and twice in prose, I want to know that before I pick a rule.

The part I like most about a style guide in a font is how little authority it has. It can put a red line under a word. It can’t change a single character of my document.
