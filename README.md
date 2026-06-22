# Code → Miro prototypes

A scratchpad repo for porting HTML prototypes (built in Claude Design) into Miro
boards as multi-screen prototypes via Claude Code.

## Setup

1. **Clone the repo**

   ```bash
   git clone https://github.com/miroapp-dev/canvas-26-flex-fund-code-to-miro.git
   cd canvas-26-flex-fund-code-to-miro
   ```

2. **Start Claude Code**

   ```bash
   claude
   ```

## Adding a new HTML prototype

Use the `claude-design-to-code` skill to import a design from Claude Design.

1. In Claude Design, click **Handoff to Claude Code** and copy the prompt it
   gives you.
2. Paste that prompt into Claude Code, and **append**:

   ```
   what's the folder name you want to call this
   ```

   Claude will ask for a folder name, then create `<folder-name>/index.html`
   (plus any image assets) sanitized for Miro's prototype uploader — no
   `<script>`, no `:target` modals, no inlined fonts, under the ~100K char
   ceiling.

## Uploading to Miro

Once the folder exists, `cd` into it and prompt Claude:

```
bring the website in the current folder into this miro board: <BOARD_URL>
```

Replace `<BOARD_URL>` with the target Miro board URL (e.g.
`https://miro.com/app/board/uXjVL.../`). The `code-to-miro` skill handles the
upload — discovering screens, uploading image assets, and creating the
prototype on the board.
