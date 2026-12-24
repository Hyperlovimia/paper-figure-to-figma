# Paper Figure to Figma

Rebuild a research figure from a screenshot, optionally using the paper or source assets. Keep text, shapes and connections editable in Figma or request a native PowerPoint deck.

## Use with CC Switch

Add `https://github.com/Hyperlovimia/paper-figure-to-figma` on branch `cc-switch` in CC Switch. Enable **paper-figure-to-figma** for the hosts you use. The repository root is the [skill](SKILL.md). Open a new session, attach a figure and try this request.

> Rebuild this figure in Figma. Preserve the labels and arrow directions, then compare the result with the reference.

Writing to Figma needs a connected account with edit access. For a local check, request an SVG preview. PowerPoint output needs Windows and desktop PowerPoint. Python 3.10+ can run the core tools directly. The skill uses uv for optional dependencies as needed.

## Local check

From the repository root, render the [example](examples/minimal.scene.json) and run the tests. The JavaScript tests use a simulated Figma API.

```sh
uv run --no-project python -B tools/prepare_scene.py examples/minimal.scene.json local-outputs
uv run --no-project python -B tools/scene_to_svg.py local-outputs/scene.resolved.json local-outputs/preview.svg
uv run --no-project --with pillow --with pymupdf --with vtracer==0.6.15 python -B -m unittest discover -s tools
node --test tools/test_figma_import.cjs
```

This branch adapts [the upstream project](https://github.com/sidiangongyuan/paper-figure-to-figma) for CC Switch. See the [license](LICENSE) and the [icon catalog](assets/icons/catalog.json) for sources and individual licenses. The `main` branch tracks upstream.
