# Browse Texts

## Basic Browsing

When a library is loaded, a list of the works it offers appears under the words **Works in this Corpus**.

Clicking on any one of those will load the CTS URN of its *first citable node* into the text-box to the left of the screen.

Clicking the **Retrieve Passage** button will load the passage identified by the CTS URN in the box. This may take a few seconds (up to 20 for a large text with many citable nodes).

Once a passage is loaded, the arrow-buttons allow navigation, forward and backwards.

Clicking on another text in the **Works in this Corpus** list will clear the display, and enter the URN to the newly selected text’s first citable node to the URN text field. Clicking **Retrieve Passage** will load the new passage of text.

## Seeing More

You can see more than one citable node of a text by manipulating the CTS URN in the text-box on the left, next to the **Retrieve Passage** button.

For example, in the default `million.cex` library, there is a Greek edition of Herodotus. Its first citable node is identified by the URN `urn:cts:greekLit:tlg0016.tlg001.loebgrc:1.0`.

In that URN, `1.0` is the **passage component**.

If `urn:cts:greekLit:tlg0016.tlg001.loebgrc:1.0` is in the URN text-box, and you click **Retrieve Passage**, the app will load the first passage of Herodotus’ *Histories* in Greek.

At that point, clicking the ➡️ button will load the next citable node, which is `urn:cts:greekLit:tlg0016.tlg001.loebgrc:1.1`.

By editing the URN in the text-box, you can request a **range** of passages that includes the first two citable nodes. That URN looks like this: `urn:cts:greekLit:tlg0016.tlg001.loebgrc:1.0-1.1`.

By virtue of how CTS-URNs work, you can **always drop the right-hand element of the passage-component**. So if you wanted to see all of Book 1 of Herodotus, the URN would be: `urn:cts:greekLit:tlg0016.tlg001.loebgrc:1`.

(Note that displaying very large passages of text may stress the single-page-application version of CITE-App.)

## Parallel Versions

When a passage of text is displayed, *if there is another version of that text in the current library* (for example, another edition, or one or more translations), the **See All Versions of Passage** button will become active.

Clicking that button will retrieve (after a short pause) *every* version of the text that has citable nodes identified by the *passage component* of the current CTS-URN.

Navigation by means of the arrow buttons will produce the previous or next passages *from the originally chosen version of the text*.

## How Navigation Works

If the app is currently showing **only one** citable node, the ⬅️ and ➡️ buttons will show the previous and next passages, respectively.

If the app is currently showing **more than one (= N)** citable nodes, the ⬅️ and ➡️ buttons will show the previous and next N citable nodes, respectively.

The might cause confusion. For example, in the default library, `million.cex`, the URN for the provided text of the Quran is `urn:cts:citedemo:arabic.quran.v1:`. The first citable node is `urn:cts:citedemo:arabic.quran.v1:1.1` (Surah 1, Ayah 1).

If you requested the text defined by `urn:cts:citedemo:arabic.quran.v1:1` (Quran, Surah 1), the app will display all seven Ayat of Surah 1. 

Clicking the ➡️ button will retrieve `urn:cts:citedemo:arabic.quran.v1:2.1-2.7`, the first seven Ayat of Surah 2, even though Surah 2 contains 286 Ayat. 

Navigation tries to present the same number of citable nodes with each click.

To see all of Surah 2, simply request it specifically: `urn:cts:citedemo:arabic.quran.v1:2`.
