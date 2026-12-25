---
name: ad-variants
description: 'Takes one finished video ad and returns up to five versions of it with new first seconds, and leaves
  every frame and sound after them as it was. Use when: An ad worked and gets tired, or people scroll past its first
  seconds, and the rest of it is good. Someone wants to test openings against each other, and only the opening may
  differ. Asked for as "This ad is getting tired. Give me three new hooks.", "Este anuncio ya no funciona como antes.
  Dame tres comienzos nuevos.". Not for: another headline, offer or presenter further back in the ad; an opening
  in which somebody says new words to the camera; a whole new ad; the same ad in other shapes.'
---

# Give a finished ad new openings

Takes one finished video ad and returns up to five versions of it with new first seconds, and leaves every frame and sound after them as it was.

Not for:
- Another headline, offer or presenter further back in the ad: use change-anything-in-a-video for one thing in the picture. This tool touches the first seconds only.
- An opening in which somebody says new words to the camera: use a tool that makes a person in a photo speak, for that clip. The openings made here have no voice.
- A whole new ad: use video-ad-from-product-link for a product page, or remake-an-ad for the rhythm of an ad that somebody likes.
- The same ad in other shapes: use resize-video-for-every-format.

**Ask first:** When a face is seen in the frames that go to the model, ask "Do you have the rights to show this person in new pictures?" before you ask for a price, and pass their answer on with `--rights`.

## Which way

- **A shell, and a key in `OPENCLIPS_API_KEY`:** use the command. A key spends top-up credits only.
- **No shell, or no key:** use the hosted server at `https://mcp.openclips.ai`. It also spends plan and sign-up credits.

Either way, show the price that comes back and wait for the person's yes. A wish for the result is not that yes.

One yes covers every step, up to the sum that was shown: the first frame of opening 1, the first frame of opening 2, the first frame of opening 3, the first frame of opening 4, the first frame of opening 5, the clip of opening 1, the clip of opening 2, the clip of opening 3, the clip of opening 4, the clip of opening 5, the clip of opening 1, the clip of opening 2, the clip of opening 3, the clip of opening 4, the clip of opening 5.

**Say this in the same message as the price, before the yes, and leave none of it out:** The first seconds are drawn by a model from frames of the ad. Three of ten openings in our own tests were wrong in a way that nobody would publish. Order two and choose. Before you publish, compare the product with the real one, and see that it does what your ad says.

## How to make it good

1. **Run it with the ad alone.** It is free, and it gives you `sheet.jpg`, with a row for each shot, and `end-of-opening.jpg`. Open both. See what the ad sells, what its words say and where its first thought ends.
2. Set `--until` to the end of that thought. When words of the old opening are still on the right half of `end-of-opening.jpg`, take a later second, or they flash up after the cut.
3. Read the first words that stay. They are often the second half of a sentence ("See the pothole. / Before it sees you."), so your words have to lead into them. And look at the first picture that stays: an opening in the same place from the same side jumps at the cut.
4. Ask the person whether somebody speaks there, or only music plays, and set `--sound`. When somebody talks, end the opening in one of `plan.found.pauses`, so that no word is cut. An end up to second 3.5 costs less than a later one.
5. Write three openings that differ in their idea, and not in their camera angle. Three that work often: the proof first (the thing that the ad shows at its end), the trouble before the product, a thing that is about to happen and has to be seen. The movement is under way in the very first frame ("a hand is already pulling the loaf out"), and one glance is enough to understand it. Write only what a camera would see, and only things that are true of this product.
6. Write the words last, and short: what can be read in the time. They finish what the picture starts and do not repeat it. A question, a dry remark or an order is better than a claim. A number, a price or a promise has to stand in the ad already, or the person says that it is true.
7. Say in `--promise` what the ad says that the product does, as it has to look when the opening ends. A model likes a strong picture more than a true one: it made the cloth of a rain jacket dark and wet. A shot that shows the opposite of the ad is worse than no new opening.
8. A person is shown with their whole head, or the shot shows hands alone.
9. Run the command with them. It is still free, and says the price for all openings together. Show the person what `next.ask` says, and wait for their yes.
10. **Then look at the first frames,** when the answer shows them. The product has to be the one of the ad, with all its parts, and the decisive thing has to be still to come. Wrong is `--frame again --because "2: ..."`, and right is `--frame good`.
11. Watch each finished file from its start to a few seconds after the cut, and stop on the last half second of the opening: does the product still do what the ad says? If not, do not hand that file over. A new take is one new call with that one shot, written anew, and `--number` for its place. For water, cloth and cars that must not touch, take `--model seedance-2.6`. Say its price first. Give the person the files and the plan, and say which opening you would bet on, and why.

## The command

```bash
openclips ad-variants --input bakery.mp4 --until 3.5 --sound new --shots "A bread knife presses into the dark crust, the crust cracks and steam rises. / A hand takes the last round loaf from an empty wooden shelf." --promise "the loaf is whole or freshly cut, with a dark open crust" --words "Hear that? / Last one."
```

This shows the price and pays nothing. No file leaves the computer. After the person's yes, run the line in `next.command`, with the person's own words in the open place at its end:

```bash
openclips ad-variants --input bakery.mp4 --until 3.5 --sound new --shots "A bread knife presses into the dark crust, the crust cracks and steam rises. / A hand takes the last round loaf from an empty wooden shelf." --promise "the loaf is whole or freshly cut, with a dark open crust" --words "Hear that? / Last one." --approve <estimate> --said "<the person's own words>"
```

When `openclips` is not found, or does not know `ad-variants` because it is older, put `uvx --from 'openclips-core>=0.17.0'` before the line.

| Option | Values | What it does |
|---|---|---|
| `--input` | `mp4`, `mov` (needed) | The finished ad, as it was exported. |
| `--shots` | text | What happens in each new opening, in one or two English sentences, with a slash and a space on both sides between two openings: "A knife cracks the crust and steam rises. / A hand pulls the last loaf from an empty shelf." At most five. The first call works without it and shows you the ad. |
| `--promise` | text | Needed beside --shots. How an opening has to end, as the ad says it of its product and a camera sees it: "the cloth is dry and the water has run off it". One sentence for all openings, or one for each. |
| `--words` | text | The words that stand on each opening, in the same order and in the language of the ad, and a - for none: "Hear that? / Last one. / -". |
| `--place` | text (`auto` when left out) | Where the words stand: auto, high or low, in a wide film also left or right, once for all openings or once for each ("auto / low"). With auto it is the calmest place that no app and no face takes. When they lie on the product, take another. It costs nothing. |
| `--until` | text | The second at which the old opening ends, such as 3.4. It counts as you name it. Without it, the first cut after a second and a half. |
| `--frames` | text | One to three seconds of the ad that show the model how it looks, such as "5.8, 8.6". Take frames with the whole product and the place. Without it the command picks two. |
| `--sound` | `auto`, `new`, `keep` (`auto` when left out) | Take new when somebody speaks in the old opening, and keep when only music plays there. With keep the sound of the new pictures lies quietly under the ad's own, in which the noises of the old pictures stay. With auto it is keep when the sound runs through the cut, and else new. |
| `--rights` | text | Only when a face is seen in the frames that go to the model. The person's own words when you asked them "Do you have the rights to show this person in new pictures?" |
| `--model` | `minimax-h3`, `seedance-2.6` (`minimax-h3` when left out) | Which model films the openings. The second one is more careful with water, cloth and anything that has to end as the ad promises, and it costs about three times as much for each clip. |
| `--number` | `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9` (`1` when left out) | The number of the first opening in the file names, for a second call that goes on after the first. |
| `--frame` | `good`, `again` | Your word on the first frames, once an answer has shown them to you. |
| `--because` | text | With `again`, the number of the opening and what is wrong with its frame, in at most 300 characters: "2: the lamp has two switches". |
| `--output` | a path | A folder that is there, for the files. Without it, beside the ad. |

You get: One MP4 for each opening, as long and as large as the ad, with a name that says its one difference, and a short plan for the test. It is called bakery-hook-01-hear-that.mp4, bakery-hook-02-last-one.mp4 and bakery-test-plan-hear-that.md for a bakery.mp4, unless `--output` names it.

While a yes stands, the same line goes on with the next step and pays it. It never goes above the sum of that yes.

After the first pictures it stops, with `state: look`. That question is for you and not for the person: open the files, compare what `next.why` names, then run `next.command` (`--frame good`) or `next.again` with what is wrong. The same line without that word never goes on. One yes covers at most 2 tries.

Exit code 0: the finished file is there. 1: it stopped, and `errors` says what to change. 3: it waits for the yes or for your look, or the work still runs, so make the same call again. Nothing is paid twice.

## The hosted calls
The numbers in these calls are examples. 1234 stands for the id of the workspace, 5678 for the id of the person's file, and 5679 and 5680 for ids that an earlier step gave. For expected credits send the price that the person said yes to. Send your own numbers in their place, without quotation marks.
1. `upload_media`: The ad is on the person's device. Send `{"workspace_id": 1234, "slots": [{"key": "ad", "label": "The finished ad", "accept": "video"}]}`. Gives: uploadSlot. The person picks the file in the panel, and await_media_upload gives the id of the ad.
2. `frames_from_video`: First, to see the ad. Without expectedCredits it says its small price. Send `{"workspace_id": 1234, "creativeId": 5678, "count": 12}`. Gives: Frames with their seconds. Choose the end of the opening, two frames that show the product and the place, and write the openings as described above.
3. `preview_cost`: Before anything else is paid, once for one picture and once for one clip, with the bodies of the two calls below. For the clip leave `images` out. Send `{"workspace_id": 1234, "family": "marketplace_proxy", "body": {"model": "minimax-h3", "prompt": "<the movement>", "params": {"resolution": "768P", "duration": 4, "aspectRatio": "9:16"}}}`. Gives: tokenCost. Show the sum for all openings, with the joining, and wait for a yes to it.
4. `generate_marketplace_image`: Once for each opening, after the yes. Send `{"workspace_id": 1234, "model": "gpt-image-2.6-sunburst", "prompt": "<the first frame of the new opening>", "images": ["<address of a frame>", "<address of the other>"], "params": {"size": "1152x2048", "quality": "high"}}`. Gives: The id of the picture. Wait for it with wait_for_creative and compare the product with the ad before you go on.
5. `generate_marketplace_video`: Once for each opening whose picture is right. Send `{"workspace_id": 1234, "model": "minimax-h3", "prompt": "<what happens and its sound>", "images": [5679], "params": {"resolution": "768P", "duration": 4, "imageRole": "first-frame"}}`. Gives: The id of the clip. Wait for it with wait_for_creative.
6. `edit_video`: Once for each opening. It puts the new opening in front of the rest of the ad. Send `loudness` as null too, or the ad gets another loudness. Send `{"workspace_id": 1234, "segments": [{"creativeId": 5680, "inS": 0, "outS": 3.5}, {"creativeId": 5678, "inS": 3.5, "outS": 15}], "format": "source", "reframe": "none", "cleanVoice": false, "snapToSpeech": false, "name": "<ad>-hook-01-<its idea>"}`. Gives: The version. In this call 3.5 is the second at which the old opening ends, and 15 the length of the ad. Wait for it with wait_for_job. For words on it use add_text_to_video afterwards, which has its own price.

**On the hosted route only, before the yes:** If the account has never bought anything, the file carries an OpenClips watermark over the whole picture. The first purchase of any kind ends that. You cannot see whether it applies, so say it with that "if" before you ask for the yes. Files from the command never carry one, so do not mention it there.

On the hosted route nobody compares the rest of the ad with the original, so look at the seconds after the cut yourself. The ad's own music cannot go on under the new opening there, and words on it cost extra. The command does both, measures every frame after the opening, and writes the names and the plan for the test.

## Look before you hand it over

- The command cannot read or hear what the ad says. You see its frames, and the person knows its sound. So ask them whether somebody speaks in the first seconds.
- Without its folder in the Workspace (`agent-tools`) the same call is paid again. Other words cost nothing, and another shot is a new request.
- Only the first seconds change, between one and eight of them. The new opening is exactly as long as the old one, so nothing after it moves.
- An opening has the sound of what is seen, or the ad's own music goes on under it. Nobody speaks in it. When a voice runs through the whole ad, it starts after the opening, which is quiet until then.
- Three of ten openings in our own tests were wrong in a way that nobody would publish. Order two and choose. A model can show the opposite of what an ad promises, such as wet cloth on a rain jacket. The command asks for the promise and tells you where to look, but it cannot see that itself.
- Bread or cloth that is torn, something that is woven, things that vanish and vehicles that have to stop short of something come out wrong too often. A hand that takes, cuts, pours, strokes or sets down, and fire, steam and rain, come out well.
- The words stand in one plain typeface, which can differ from the one in the ad.
- The rest of the ad is encoded once more together with the opening. With the command every frame is then compared with the original, and a file with a missing, doubled or visibly changed frame is not handed over.
- An ad in HDR colors or with an uneven frame rate is refused before any price. So is one that is longer than three minutes. Of several sound tracks the first one is kept.

## When something stops

- **The answer asks for the rights:** Nothing was paid. Ask the person the question in the answer, word for word, and wait. Or name frames without a face in --frames.
- **Words cannot be read in time:** Nothing was paid. Shorten them. The answer says how many words fit.
- **The ad has an uneven frame rate or HDR colors:** Nothing was paid. Ask for an export at a constant rate, in standard colors.
- **A step made no file:** The answer says what was paid. Make the call without its yes to see a price for the rest, and wait for a new yes. What is made is not paid again.
- **One opening came out wrong and the others are good:** Keep the good ones. Make a new call with that one shot alone, written anew, and --number for its place.
- **No key is set, or the credits are not enough:** The person makes a key at https://openclips.ai/settings/api and sets OPENCLIPS_API_KEY themselves. Never ask for it in the chat. A key spends top-up credits only. The hosted route needs no key, and also spends plan and sign-up credits.
- **The exit code is 3 after a yes:** Read `state`. With `look` it waits for your word on the first frames. With `running` the clips are made one after another, about two minutes each, so make the same call again. Nothing is paid twice.
