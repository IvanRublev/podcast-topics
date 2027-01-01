<div align="center">

<h1>🎙️ podcast-topics</h1>

<p>
  An agent skill that turns a long podcast episode into a structured Markdown topics file from its published transcript, by default from <a href="https://podscripts.co">PodScripts</a>, then <a href="https://podprose.org">podProse</a>.
</p>

<p>
  <a href="https://code.claude.com/docs/en/skills"><img src="https://img.shields.io/badge/Claude_Code-agent_skill-D97757?logo=claude&logoColor=white" alt="Claude Code agent skill" /></a>
  <a href="https://github.com/IvanRublev/podcast-topics/actions/workflows/skill-scan.yml"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FIvanRublev%2Fpodcast-topics%2Fbadges%2Fskillspector.json" alt="SkillSpector recommendation" /></a>
  <a href="https://github.com/IvanRublev/podcast-topics/actions/workflows/skill-scan.yml"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FIvanRublev%2Fpodcast-topics%2Fbadges%2Fskillevaluator.json" alt="SkillEvaluator quality grade" /></a>
  <a href="https://github.com/IvanRublev/podcast-topics/blob/main/LICENSE"><img src="https://img.shields.io/github/license/IvanRublev/podcast-topics.svg" alt="license" /></a>
</p>

<h4>
    <a href="https://github.com/IvanRublev/podcast-topics/issues/">Report Bug</a>
  <span> · </span>
    <a href="https://github.com/IvanRublev/podcast-topics/issues/">Request Feature</a>
</h4>

</div>

It keeps every idea: an outline section by section, a mind map, key terms, principles and mental models, quotes, contrarian takes, things to try, and finally the books, shows, people and tools the speakers mentioned.

## Install

```
npx skills add IvanRublev/podcast-topics
```

The installer places the skill in the skills folder of each agent you pick. To install by hand, copy `skills/podcast-topics/` into your agent's skills folder (for Claude Code, `~/.claude/skills/`).

## Use

Ask your agent to use the podcast-topics skill as shown below:

```
/podcast-topics diary of a ceo wasting time on the wrong business idea
```

What happens next:

1. The skill lists matching episodes with the guests, release date and length the source lists, by default from [PodScripts](https://podscripts.co), and from [podProse](https://podprose.org) when PodScripts does not have the show. You pick one.
2. It downloads the transcript and converts it to Markdown with a number on each paragraph (`P0123`).
3. It proposes a focus and the speakers' background (the host and each guest) for you to confirm or edit.
4. It extracts the topics part by part, checks every quote against the transcript, and writes `<episode-slug> - topics.md` in `./podcast-topics/<episode-slug>/`.


You can start the skill in several ways:

```
/podcast-topics https://podprose.org/post/1780/the-diary-of-a-ceo-passive-income-experts-they-re-making-1m-transcript
/podcast-topics ./episode-transcript.md
/podcast-topics diary of a ceo wasting time, from <site or service>
```

## Limits

- The topics file points to paragraph numbers. Section bullets also show timestamps when the source gives them (PodScripts does, podProse does not). The skill is not designed for finding topics in the audio but to extract and summarize what was discussed.
- The default sources may not be word for word: podProse carries edited text, and PodScripts carries speech-to-text with no speaker names, which the skill infers from the guest background you confirm. Quotes match that text, not the audio. Shows or episodes neither source carries are not found.
- A source you name or a file you give must hold the full text. Quotes are checked against that text.

## Quality checks

CI runs [SkillSpector](https://github.com/NVIDIA/SkillSpector) (security risk score must be 0) and [SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) (quality grade must be A) on every push and pull request. See [AGENTS.md](AGENTS.md) to run them locally.

## Credits

Prompt design is adapted from the [podcast-to-notes](https://github.com/sheldum03/podcast-to-notes-skill) skill. See [NOTICE](NOTICE).

## Licence

MIT, see [LICENSE](LICENSE).
