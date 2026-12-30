# Blind video review

Would you deliver a property tour that invents a garden outside the window? Watch three takes of the same room, choose one or reject all three, then see the settings behind each shot.

[Run the test in your browser](https://founden-bot.github.io/ai-video-blind-test/) or [download the HTML file](https://github.com/founden-bot/ai-video-blind-test/releases/latest/download/ai-video-blind-test.html) and open it in your browser.

## Run a review

1. Choose **Product**, **Logo**, **Real estate** or **Animation**. Each brief comes with its source image, prompt and three clips. To test your own work, select **Choose local clips** and pick two to four videos together.
2. Use **Play together** to compare movement. Replay a tricky section with the individual controls. Videos start muted, so turn on sound for one take at a time to judge speech.
3. Pick one take or **Reject all takes**. The reviewer reveals the shuffled order and the model settings or local filenames. Add a note about the shot. Use **Review again** for another round.
4. Choose **Save reviews** to download a JSON file with each brief, the letter assigned to each take, the decision and your notes. Save before closing the tab. Share the file with your team only if it can see the filenames and notes.

## What the examples test

| Brief | Check |
| --- | --- |
| Product | Does NORTH stay readable when the camera orbits the mug? |
| Logo | Do the croissants move independently while the letters hold still? |
| Real estate | Does the camera invent any rooms, windows or scenery? |
| Animation | Does the golfer miss the ball and speak the requested line? |

All twelve clips were generated from four source images. Within each set, Seedance 2.0 Mini, Veo 3.1 Lite and Wan 3.0 received the same image and prompt. Each setup is represented once and settings differ. You can compare the delivered shots, but one sample cannot tell you how often a model succeeds. Native controls may also reveal differences in duration. For a more controlled review, use multiple takes at the same duration, resolution and frame rate, and repeat with different briefs.

## Privacy and reproduction

The browser loads the supplied example media from GenMagic. Local files play through temporary browser URLs. Choices and notes stay in memory until you export them. No account, API key, install or rendering service is needed to review. After a decision, you can open a supplied example in GenMagic Studio to inspect or edit the setup. Generating new footage uses credit and requires a separate action.

[scenes.json](scenes.json) contains the inputs, prompts, model IDs and clip URLs. To change the briefs, edit the inline data array in [index.html](index.html). The HTML file runs by itself, so no build or local server is required. Add #room, #logo, #mug or #golf to its URL to start with a particular brief.
