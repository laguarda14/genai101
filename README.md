# Coding with AI: from vibe to verified

Slides and hands-on material for a half-day workshop on using generative AI tools to write research code faster, without giving up correctness, understanding or reproducibility.

- **Audience:** PhD students and scientific staff.
- **Format:** talks, live demos and hands-on exercises in pairs.
- **Tools:** tool-agnostic. Use the cloud AI assistant of your choice, no local models needed.
- **Instructors:** Susan Branchett and Luis Laguarda (TU Delft)

## Slides

| File in `slides/` | Topic | Presenter |
|------|-------|-----------|
| `01_ai-coding.md` | How AI writes code, asking well, from quick to reliable code | Luis Laguarda |
| `02_risks.md` | Risks and responsible use | Susan Branchett |
| `03_learning.md` | AI and learning | Susan Branchett |

The slides are written in [Marp](https://marp.app/) and built to PDF automatically by GitHub Actions on every push.

## Before the workshop

You need:

- a laptop with Python 3 and a code editor
- access to an AI assistant (e.g. ChatGPT, Copilot, Gemini, Claude, or any other)
- the hands-on material, cloned **with** its submodule:

```bash
git clone --recurse-submodules https://github.com/laguarda14/genai101.git
```

Already cloned without `--recurse-submodules`? Run:

```bash
git submodule update --init
```

## Hands-on exercises

The exercises live in `hands-on/`, a submodule pointing to [sebranchett/gen-ai4research-software-ex2](https://github.com/sebranchett/gen-ai4research-software-ex2), maintained by Susan Branchett. See the README there for instructions.

## Schedule

| Time | Block |
|------|-------|
| 13:00 | Welcome, how AI coding tools work |
| 13:45 | Hands-on 1: asking well |
| 14:30 | Break |
| 14:45 | From quick code to reliable code |
| 15:15 | Hands-on 2: checking AI-written code |
| 16:00 | Break |
| 16:10 | Risks and responsible use |
| 16:40 | AI and learning, wrap-up |

## Building the slides locally

```bash
npx @marp-team/marp-cli@latest --input-dir slides \
  --output build --pdf --html --allow-local-files
```

Or open the folder in VS Code with the Marp extension for a live preview.

## License and acknowledgements

Slides are licensed under [CC BY 4.0](LICENSE). The hands-on material has its own license; see its repository.

This workshop draws on the following sources:

- Addy Osmani, *Beyond Vibe Coding: From Coder to AI-Era Developer*. O'Reilly Media, 2025.
- Matt Pocock, AI coding workshops, AI Hero. <https://www.aihero.dev/>
- CodeRefinery, *Coding with AI* (lesson). <https://coderefinery.github.io/coding-with-ai/>
