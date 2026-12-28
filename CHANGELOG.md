# Changelog

## 0.3.0

Support DSH 0.3 and 0.4 (`engines.dsh` is now `>=0.3.0-rc.1 <0.5.0-0`), using
0.4.0-rc.1 as the development baseline. Require Node `^24.22.3 || >=26.13.1` and
develop against React 19. Fix browser requests being refused with 403 on these
hosts: each browser login now has its own Peer, so the previous comparison with
one fixed browser Peer never matched. Both API routes register with the host web
server as `auth: 'required'` and accept only a Peer whose principal is the owner.
Cross-site, origin, content-type, body-size and debug-scope checks are unchanged.
Run CI on Node 24.22.3 and 26.13.1, and check the declared DSH range with the
host's own compatibility evaluator before packaging. DSH 0.2 hosts should stay
on 0.2.2. No stored-data, model-tool or legacy-route changes.

## 0.2.2

Add a GitHub Actions workflow for npm trusted publishing. It publishes the frozen
GitHub Release tarball with OIDC after checking the annotated source tag, the
successful Node 22/24 CI, server SHA-256 digests and package identity. Verify-only
runs and matching already-published versions do not upload anything. Preserve
the existing runtime, Windows fixes, storage format and four model tools.

## 0.2.1

Treat Windows EPERM from opening or syncing a parent directory as an unsupported
directory durability check after the file replacement has completed. Share this
handling across the journal, generation receipts and debug copies. Retain real
file/rename failures, other directory errors, and the original error cause.
Keep the achievement center and debug banner below the Windows desktop caption
row, using the host's published height and fullscreen marker. Fit normal, short
and narrow windows within the remaining viewport without changing Web or macOS
placement. Add regression coverage for Windows drive/UNC path observation and
simulated Windows persistence failures. No model-tool or stored-data changes.
Native Windows host validation remains outside the locally verified scope.

## 0.2.0

Prepare the first stable package as `dsh-achievement-helper`. Retain the local
achievement journal, browser retry keys, plugin identity and four model tools.
Add the new public API route with the previous route as an authenticated alias.
Include release instructions, content and Git identity checks, and frozen
artifact verification. This version is a local release candidate until the
public channels have been verified.

## 0.2.0-rc.6

Reduce achievement collection cards to about half their previous height. Pair a
half-height badge with the title and source, keep progress on its own full-width
row, and retain readable text, selection and equipment controls across narrow
windows. No data, model-tool, character-art or rule changes.

## 0.2.0-rc.5

Update the eight xianxia display ranks without changing archived card identities.
Show each card’s base probability and exact next-ten average including guarantees.
Keep the ten-pull SR guarantee and add a per-theme fifty-card hard SSR pity,
derived from existing receipts; every SSR resets it and appearance changes do
not. Add browser display-name overrides and reset for all achievements and
characters, including presets, while retaining original conditions, progress,
earned snapshots, spending and ownership. Renaming stays isolated in debug.
Old archives are not rewritten on read; downgrading after a name save requires
the matching complete plugin-storage backup. Four model tool schemas remain
unchanged.

## 0.2.0-rc.4

Add independent flat/pixel appearance selection for all ten themes, with twenty
transparent atlases representing the same eighty character identities. Theme
appropriate effects increase with rarity; uploaded art retains precedence.
Preserve existing archives without a read-time rewrite and isolate appearance
changes in debug copies. Canceling auxiliary generation before dispatch no
longer creates a spurious unknown-usage receipt. Keep the four model tool
schemas unchanged. Downgrading after saving the new preference requires the
matching complete plugin-storage backup.

## 0.2.0-rc.3

Add an exact achievement generation count (1–6, default 3) and deletion of
custom goals while retaining earned records, point spending and durable
identities. Unify theme selection across achievements, character collection,
generation and debug draws; hide other-theme results and equipment until
switching back. Present built-in character names as genre ranks and professions
without rewriting archived canonical cards. Keep schema 2 and existing images.
Recover draws rejected before commit and retain original generation requests
when a start response is uncertain, avoiding accidental duplicate model work.
New artwork is being reviewed as a separate four-style comparison.

## 0.2.0-rc.2

Rename the setup tab to “自定义生成” without changing generation flow. Replace
default vector portraits with ten generated, themed illustration atlases and
make equipment actions visible on ten-pull results. Add browser-only debug
copies with quick completion, draw-and-wear, charms, reset and exit. Debug data
never merges into the real archive; real work continues recording separately.

## 0.2.0-rc.1

Add configurable profile frame heights with live previews, ten complete themes,
and themed character collections. One earned achievement funds one ten-pull;
draws commit point spending, duplicates and guaranteed rarity atomically.
Add model-generated and custom character pool entries, local animated images,
reduced-motion presentation and character equipment. Migrate v1 archives while
retaining earned records, deduplication identities and existing equipment.
Four tools remain, with expanded character and theme parameters.

## 0.1.0-rc.3

Compact responsive layouts and smaller badges/icons. Replace prompt-copy setup
with data-source, theme-direction and template-style selection followed by one
bounded model generation and validated automatic application. Add cancellation,
durable request deduplication and attributed auxiliary usage receipts. Render
equipment as a slim frame next to the account area; preserve the native account
menu. Existing collections and settings are retained on upgrade.

## 0.1.0-rc.2

Freeze archived definitions and guard award creation by active status. Preserve
damaged identity files while showing an unavailable archive instead of failing
the whole host. Recover writer locks only for a proven dead local process.
Keep unsupported/partial observation explicit and drain pending facts on unload.

## 0.1.0-rc.1

First local candidate. A personal achievement journal with three themes,
runtime-observed progression, collectible badges, equipment, model-configured
bounded rules, explicitly attributed milestone reports and quiet feedback.

This candidate is not published. Only the validated web profile is supported.
Four fixed model tools affect model-visible tool declarations on installation;
theme and achievement definition changes do not register new tools.
