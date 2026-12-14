# Contributing

Thanks for helping people explore Neotropolis. Additions, corrections, and recovered sources are welcome.

## Suggest a resource

You can [suggest a resource](https://github.com/garrettmickley/awesome-neotropolis-lore/issues/new?template=add-resource.yml) without editing Markdown. Include the direct link and tell us what makes it useful. If you maintain the source or participated in its creation, let us know.

To edit the list yourself, fork the repository, update `readme.md`, and open a pull request. Keep each pull request focused on one resource or one closely related change. Explain why a reader interested in the setting, characters, factions, or history would benefit.

## What belongs here

- Publicly accessible material about Neotropolis lore, story events, characters, factions, in-world media, or the creation of those experiences.
- Official guides, creator and faction websites, substantive interviews, documented participant accounts, and clearly identified player fiction.
- Older material with continuing historical value, with the edition or year in the description.
- A direct source with a useful description. For a long recording, include a relevant timestamp in the contribution.

Prioritize a creator's own publication. Where the only surviving copy is an archive, identify the original author, publication date when known, and the archive. Avoid adding the same resource under multiple headings. A series can use one landing page when that page reliably leads to its installments.

## Explain the source's perspective

Official setting material, faction-created stories, firsthand recollections, and player fiction all matter here. Describe the type of source when it might be misunderstood. N3 broadcasts speak in character. A calendar records a plan, and a later recap may record its outcome.

Give video and podcast entries a year that makes the chronology clear. A broadcast released before the 2026 festival may recap the story of 2225. For an in-world year, keep the two-century offset explicit.

Descriptions should help readers choose what to open. Save mission solutions, secret locations, and plot outcomes for the linked work. Mention substantial story spoilers where helpful. Use respectful language about creators, performers, and other participants.

## Format an entry

Use this format, keeping the description concise and ending with a period.

```markdown
- [Resource title](https://example.com/resource) - Description of what the resource contains and why it is useful.
```

Use the published name where possible, an ordinary hyphen before the description, sentence case in descriptions, and HTTPS when supported. Prefer a stable direct URL without tracking parameters. Preserve parameters required to identify a video, playlist, document, or timestamp.

Add entries to the most relevant section. Annual records and broadcasts run chronologically. Keep a faction's related pages together. Update the contents if adding a heading.

## Check the change

Open the proposed link and confirm that the title and description fit the source. Check the rendered Markdown and existing entries for duplicates. GitHub runs `awesome-lint` on pull requests.

To run the same formatting check locally with Node.js 22 or later, use these commands from the repository directory.

```sh
npm ci --ignore-scripts
npm test
```

The separate link workflow can detect an unavailable page. A timeout, rate limit, sign-in requirement, or rejection of automated requests needs human review before removing a useful resource. Document a verified replacement or an archived copy in the pull request.

Known access restrictions are recorded as exact URL exceptions in `.lychee.toml`, with the reason and date of independent content review. These sources still need manual review when maintaining the list. Remove an exception when automated access works again. Avoid excluding an entire host or accepting all error responses.

## Correct an entry

Use the [correction form](https://github.com/garrettmickley/awesome-neotropolis-lore/issues/new?template=correction.yml) for a bad URL, incorrect date, misleading description, or source attribution. Include the affected entry and supporting evidence. A faction or creator's own correction is especially useful.

## Reuse and attribution

Contributions to this list's original descriptions and organization are offered under [CC0 1.0](license). Linked publications, fictional settings, images, music, and videos keep their respective owners' rights. Link to those works and credit their authors. Only contribute text or files that you have the right to contribute.
