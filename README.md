# Apple Aesthetic Video

A Codex skill for making dark, typography-led explainers. Start with a relationship the audience can see, then let one moving object carry the story.

[![An outlined condor opens its wings, the outer strikes appear, and a pointer moves into the target zone.](examples/preview.gif)](https://raw.githubusercontent.com/kain26/apple-aesthetic-video/main/examples/iron-condor.mp4)

**[Watch the full film with sound](https://raw.githubusercontent.com/kain26/apple-aesthetic-video/main/examples/iron-condor.mp4)** · [Browse the ten-frame storyboard](references/iron-condor.jpg) · [Read the skill](SKILL.md)

## Example film · Iron Condor Intraday Framework

*MM Options Lab · by 麥麥期權 · Traditional Chinese · 1:22 · 1080p*

The animation above cuts together three excerpts from the reference film. Watch how the wings change meaning.

| Time | What to watch for |
| --- | --- |
| 00:12 | A thin outline opens into a condor. The viewer learns the shape before seeing the trade. |
| 00:45 | Two inner strikes mark the range. The wings spread toward the outer strikes as protection is added. |
| 00:53 | A pointer reaches the highlighted zone before the exit label appears. |
| 01:12 | The same wings return, now carrying the six steps of the framework. |

The film inspired the skill. Its trading examples belong to the original production. The reusable technique is to find a shape in your own subject and let it do more than one job.

## Install

Clone the repository into your personal Codex skills directory.

```sh
git clone https://github.com/kain26/apple-aesthetic-video.git ~/.codex/skills/apple-aesthetic-video
```

For a lightweight installation, copy just `SKILL.md`, `agents/`, and `references/` into `~/.codex/skills/apple-aesthetic-video/`. The files under `examples/` are for previewing the film.

## Try it in Codex

> Use $apple-aesthetic-video to make a 45-second film about a cache hit. Follow the first request all the way to the database. Let the second one come home early. Use English captions and a sparse electronic score.

> Use $apple-aesthetic-video to revise the supplied MP4. Update the threshold and its label together, preserve the moving pointer and original audio, and export a new version.

The skill provides creative direction, shot design, and export checks. Rendering requires a video-capable environment such as FFmpeg with a graphics or animation tool. The reference film uses Traditional Chinese. You can request any language, aspect ratio, or soundtrack.

Independent project inspired by Apple keynote presentations. Apple has no affiliation with this project.
