# SX-01 README kit: setup

1. Open your profile repo: `github.com/Shivam909058/Shivam909058`.
2. Copy everything from this kit into the repo root: `README.md`, `assets/`, `profile/`, `.github/`.
   (`.github` is a hidden folder. On macOS press Cmd+Shift+. in Finder to see it.)
3. Commit and push.
4. The **Profile telemetry** workflow starts by itself on that push. It renders the stats, streak,
   top-languages and snake cards in the SX-01 colours and commits them to `profile/`.
   You can also run it any time from **Actions → Profile telemetry → Run workflow**.
5. If the workflow fails with a permission error, open **Settings → Actions → General →
   Workflow permissions**, choose **Read and write permissions**, save, and run it again.

After that the cards refresh every day at 09:07 IST.

## Editing

- Every section is a standalone animated SVG in `assets/`. Text is real SVG `<text>` with embedded,
  subset fonts, so small text changes can be made in a text editor. If you add new characters,
  they may fall back to a system font, because each SVG only carries the glyphs it uses.
- Colours: void `#07080C`, panel `#0D1017`, ink `#E8ECF4`, muted `#8A93A6`,
  volt `#D7FF1F`, plasma `#FF3D8B`, ion `#34E7FF`, heat `#FF8A1F`.
- Fonts: Tektur (display), JetBrains Mono (terminal), Silkscreen (HUD labels). All are SIL Open Font License.
