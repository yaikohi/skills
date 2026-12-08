---
name: penpot-audit-kit
description: "Paste-ready Penpot plugin code — a full token-coverage audit (fills, strokes, fonts, margins, gaps, paddings, overflow), builders for tokenized boards and text, margin/gap repair passes, a theme-switch probe, and a freeze pass for detached snapshots. Triggers: 'audit the board', 'is everything token-bound', 'check both themes', 'fix unbound margins'."
metadata:
  topic: design-systems
  tools: [penpot-mcp]
---

# Penpot audit kit

Code to paste into `execute_code`. Define once per session into `storage`; it persists across calls.

The audit exists because **an eyeball check and a colour check both miss spacing.** Fills and fonts
are the obvious things to verify, so they are the things that get verified — while margins, gaps and
paddings sit unbound and a later token edit silently skips the board. Audit all seven.

API behaviours these helpers work around are in `penpot-gotchas`.

## Builders

```js
storage.txt = async function (chars, fontName, weight, sizeTok, colorTok, name) {
  const f = penpot.fonts.findByName(fontName);
  const v = f.variants.find(x => x.fontWeight === weight) || f.variants[0];
  const t = penpot.createText(chars);
  t.name = name || 'text';
  f.applyToText(t, v);
  t.growType = 'auto-width';
  await t.applyToken(penpotUtils.findTokenByName(sizeTok), ['fontSize']);
  await t.applyToken(penpotUtils.findTokenByName(colorTok), ['fill']);
  return t;
};

storage.box = function (name, dir, opts) {
  const b = penpot.createBoard();
  b.name = name; b.fills = []; b.strokes = [];
  const f = b.addFlexLayout();
  f.dir = dir;
  f.alignItems = (opts && opts.align) || 'start';
  if (opts && opts.justify) f.justifyContent = opts.justify;
  if (opts && opts.wrap) f.wrap = 'wrap';
  f.horizontalSizing = (opts && opts.hs) || 'auto';
  f.verticalSizing = (opts && opts.vs) || 'auto';
  return b;
};

// instantiate a library component, optionally a specific variant
storage.inst = function (compName, props) {
  const c = penpot.library.local.components.find(x => x.name === compName);
  if (c.isVariant && c.isVariant()) {
    return c.variants.variantComponents()
      .find(v => Object.entries(props || {}).every(([k, val]) => v.variantProps[k] === val))
      .instance();
  }
  return c.instance();
};
```

## The audit

```js
storage.fullAudit = function (board) {
  const hardFill = [], hardStroke = [], badFont = [], noSizeTok = [],
        unboundMargin = [], unboundGap = [], unboundPad = [];
  const FONTS = ['Fraunces', 'Space Mono'];            // set to the project's real faces
  const scan = (s, isRoot) => {
    if (s.type === 'text') {
      if (!FONTS.includes(s.fontFamily)) badFont.push(s.name + '=' + s.fontFamily);
      if (!s.tokens || !s.tokens.fontSize) noSizeTok.push(s.name + ' @' + s.fontSize + 'px');
      if (!s.tokens || !s.tokens.fill) hardFill.push(s.name + ' (text)');
    }
    if (s.fills && s.fills.length && (!s.tokens || !s.tokens.fill)) hardFill.push(s.name);
    if (s.strokes && s.strokes.length && (!s.tokens || !s.tokens.strokeColor)) hardStroke.push(s.name);
    const lc = s.layoutChild;
    if (lc && !isRoot) for (const [p, t] of [['topMargin','marginTop'],['bottomMargin','marginBottom'],
                                             ['leftMargin','marginLeft'],['rightMargin','marginRight']])
      if (lc[p] && !(s.tokens && s.tokens[t])) unboundMargin.push(s.name + ' ' + p + '=' + lc[p]);
    if (s.flex) {
      if (s.flex.columnGap && !(s.tokens && s.tokens.columnGap)) unboundGap.push(s.name + ' columnGap');
      if (s.flex.rowGap && !(s.tokens && s.tokens.rowGap)) unboundGap.push(s.name + ' rowGap');
      for (const [p, t] of [['leftPadding','paddingLeft'],['rightPadding','paddingRight'],
                            ['topPadding','paddingTop'],['bottomPadding','paddingBottom']])
        if (s.flex[p] && !(s.tokens && s.tokens[t])) unboundPad.push(s.name + ' ' + p + '=' + s.flex[p]);
    }
  };
  scan(board, true);
  penpotUtils.analyzeDescendants(board, (rt, s) => { scan(s, false); return null; });
  const overflow = [];
  penpotUtils.analyzeDescendants(board, (rt, s) => {
    const dR = (board.bounds.x + board.bounds.width) - (s.bounds.x + s.bounds.width);
    const dL = s.bounds.x - board.bounds.x;
    if (dR < -0.01 || dL < -0.01) overflow.push(s.name);
    return null;
  });
  const u = a => [...new Set(a)];
  return { hardcodedFills: u(hardFill), hardcodedStrokes: u(hardStroke), nonSystemFonts: u(badFont),
           textMissingSizeToken: u(noSizeTok), unboundMargins: u(unboundMargin),
           unboundGaps: u(unboundGap), unboundPaddings: u(unboundPad), horizontalOverflow: u(overflow) };
};
```

Every list empty, or every entry a named exception, is the bar.

Keep `FONTS` current. A stale whitelist turns `nonSystemFonts` into a false negative on the face you
just introduced, and into false alarms on the one you just removed — either way the check stops
meaning anything. Update it in the same pass that changes a typeface.

## Repair passes

Set `SPACE` to the project's spacing scale.

```js
const SPACE = { 2:'space.0-5', 4:'space.1', 6:'space.1-5', 8:'space.2', 10:'space.2-5', 12:'space.3',
                14:'space.3-5', 16:'space.4', 20:'space.5', 24:'space.6', 32:'space.8', 40:'space.10' };

storage.bindMargins = async function (board) {
  const T = n => penpotUtils.findTokenByName(n), targets = [];
  penpotUtils.analyzeDescendants(board, (rt, s) => {
    const lc = s.layoutChild; if (!lc) return null;
    for (const [p, t] of [['topMargin','marginTop'],['bottomMargin','marginBottom'],
                          ['leftMargin','marginLeft'],['rightMargin','marginRight']]) {
      const v = Math.round(lc[p] || 0);
      if (v && SPACE[v] && !(s.tokens && s.tokens[t])) targets.push({ s, t, name: SPACE[v] });
    }
    return null;
  });
  for (const x of targets) await x.s.applyToken(T(x.name), [x.t]);
  await new Promise(r => setTimeout(r, 400));
  return targets.length;
};

// gaps bound by a multi-property call resolve to 0; write numerically, then re-bind, then verify
storage.fixGaps = async function (board) {
  const T = n => penpotUtils.findTokenByName(n), VAL = Object.fromEntries(
    Object.entries(SPACE).map(([px, name]) => [name, Number(px)]));
  const targets = [];
  penpotUtils.analyzeDescendants(board, (rt, s) => {
    if (!s.flex || !s.tokens) return null;
    if (s.tokens.columnGap && !s.flex.columnGap) targets.push({ s, prop: 'columnGap', tok: s.tokens.columnGap });
    if (s.tokens.rowGap && !s.flex.rowGap) targets.push({ s, prop: 'rowGap', tok: s.tokens.rowGap });
    return null;
  });
  for (const t of targets) {
    const v = VAL[t.tok]; if (!v) continue;
    if (t.prop === 'columnGap') t.s.flex.columnGap = v; else t.s.flex.rowGap = v;
    await new Promise(r => setTimeout(r, 120));
    await t.s.applyToken(T(t.tok), [t.prop]);           // first pass may land the value, not the binding
  }
  await new Promise(r => setTimeout(r, 600));
  return targets.length;
};
```

`fixGaps` can leave the value correct and the binding dropped. Re-run the audit and re-apply the
token to anything still listed — that second apply sticks, because the binding is genuinely absent.

## Theme probe

```js
storage.themeProbe = async function (readFn) {
  const cat = penpot.library.local.tokens;
  const dark = readFn();
  cat.themes.find(t => t.name === 'Light').toggleActive();
  await new Promise(r => setTimeout(r, 1600));
  const light = readFn();
  cat.themes.find(t => t.name === 'Dark').toggleActive();
  await new Promise(r => setTimeout(r, 1400));
  return { dark, light, restored: readFn() };
};
```

Pass a function returning the hexes you care about. Equal values on both sides means a binding is
missing, not that the themes agree.

## Freeze (detached snapshots)

For a side-by-side board showing both palettes at once: only one theme can be live, so the second
half must hold literal values. Detach first — writes inside an instance are ignored — then sentinel
each colour so the assignment is a real change and the binding drops.

```js
storage.freeze = async function (root) {
  const SENT = '#010203', targets = [root];
  penpotUtils.analyzeDescendants(root, (rt, s) => { targets.push(s); return null; });
  for (const s of targets) {
    if (s.fills && s.fills.length) {
      const real = s.fills.map(f => ({ fillColor: f.fillColor, fillOpacity: f.fillOpacity }));
      s.fills = [{ fillColor: SENT, fillOpacity: 1 }]; s.fills = real;
    }
    if (s.strokes && s.strokes.length) {
      const real = s.strokes.map(k => ({ strokeColor: k.strokeColor, strokeOpacity: k.strokeOpacity,
                                         strokeWidth: k.strokeWidth, strokeAlignment: k.strokeAlignment }));
      s.strokes = [{ strokeColor: SENT, strokeOpacity: 1, strokeWidth: 1, strokeAlignment: 'center' }];
      s.strokes = real;
    }
  }
  await new Promise(r => setTimeout(r, 400));
  return targets.length;
};
```

Prove it: flip the theme and confirm the frozen half does not move. Name the board with the date it
was taken, since it goes stale the moment a token changes.
