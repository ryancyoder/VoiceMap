# Annotation Tool — Text Label System

## Concept

Text labels are "Skitch-style": a colored rounded-rectangle pill with white bold text, rendered in the user's chosen color. They are separate from the canvas drawing layer — they live as **floating DOM elements** while editing, then get **composited onto the output canvas** at save time.

---

## Data Model

Each label is an object in `_annotateTexts`:

```javascript
{ id, text, x, y, color, fontSize, el }
// color    = current pen/swatch color (e.g. '#ff3b30', '#ffcc00')
// fontSize = mapped from size button: { 3→16px, 7→22px, 15→32px }
// el       = reference to its DOM wrapper (null until added)
```

Size mapping constant:

```javascript
const _ANNOTATE_TEXT_SIZES = { 3: 16, 7: 22, 15: 32 };
```

---

## Live Editing (DOM Layer)

`_annotateAddTextEl(t)` builds a floating label element and appends it to `#annotateImgContainer`:

```javascript
function _annotateAddTextEl(t) {
  const wrap = document.createElement('div');
  wrap.className = 'annotate-text-wrap';
  wrap.style.left = t.x + 'px';
  wrap.style.top  = t.y + 'px';

  const span = document.createElement('span');
  span.className = 'annotate-text-input';
  span.contentEditable = 'true';
  span.spellcheck = false;
  span.style.fontSize   = t.fontSize + 'px';
  span.style.background = t.color;   // pill color = pen color
  span.textContent = t.text;
  span.dataset.ph = 'Type here…';    // placeholder via CSS ::before
  span.addEventListener('input',   () => { t.text = span.textContent; });
  span.addEventListener('keydown', e  => { if (e.key === 'Enter') { e.preventDefault(); span.blur(); } });

  const del = document.createElement('button');
  del.className = 'annotate-text-del';
  del.textContent = '✕';
  del.addEventListener('click', e => { e.stopPropagation(); _annotateTextRemove(t.id); });

  wrap.appendChild(span);
  wrap.appendChild(del);
  // ... drag logic (see below)
  document.getElementById('annotateImgContainer').appendChild(wrap);
  requestAnimationFrame(() => { span.focus(); _selectAll(span); }); // auto-focus for typing
}
```

### CSS

```css
.annotate-text-wrap {
  position: absolute;
  touch-action: none;
  cursor: move;
  box-sizing: border-box;
}

.annotate-text-input {
  display: block;
  font-weight: 800;
  color: #fff;
  font-family: -apple-system, 'Helvetica Neue', Arial, sans-serif;
  border: 2px solid rgba(0,0,0,0.38);
  border-radius: 6px;
  padding: 4px 10px;
  outline: none;
  cursor: inherit;
  box-shadow: 0 1px 5px rgba(0,0,0,0.35), inset 0 0 0 1px rgba(255,255,255,0.18);
  text-shadow: 0 1px 2px rgba(0,0,0,0.28);
  min-width: 60px;
  white-space: pre;
  background: transparent; /* overridden inline with t.color */
}

.annotate-text-input:empty::before {
  content: attr(data-ph);
  opacity: 0.55;
  pointer-events: none;
}
```

---

## Drag Logic

Three interaction modes on the wrap element:

| Condition | Behaviour |
|-----------|-----------|
| Apple Pencil (`pointerType === 'pen'`) | Always drag — never opens keyboard |
| Move mode (T button tapped twice) | Always drag regardless of input type |
| Edit mode + span not focused | Drag; tap without movement → focus span |
| Edit mode + span focused | Browser handles text cursor normally |

```javascript
let dragOx = 0, dragOy = 0, dragMoved = false, dragPtrType = '';

wrap.addEventListener('pointerdown', e => {
  if (del.contains(e.target)) return;
  const forcesDrag = e.pointerType === 'pen' || _annotateTextMode === 'move';
  if (!forcesDrag && document.activeElement === span) return;
  e.preventDefault();
  wrap.setPointerCapture(e.pointerId);
  dragMoved = false; dragPtrType = e.pointerType;
  const rect = document.getElementById('annotateImgContainer').getBoundingClientRect();
  dragOx = t.x - (e.clientX - rect.left);
  dragOy = t.y - (e.clientY - rect.top);
}, { passive: false });

wrap.addEventListener('pointermove', e => {
  if (!e.buttons) return;
  const forcesDrag = e.pointerType === 'pen' || _annotateTextMode === 'move';
  if (!forcesDrag && document.activeElement === span) return;
  dragMoved = true;
  const rect = document.getElementById('annotateImgContainer').getBoundingClientRect();
  t.x = (e.clientX - rect.left) + dragOx;
  t.y = (e.clientY - rect.top)  + dragOy;
  wrap.style.left = t.x + 'px';
  wrap.style.top  = t.y + 'px';
}, { passive: false });

wrap.addEventListener('pointerup', () => {
  if (!dragMoved && dragPtrType !== 'pen' && _annotateTextMode === 'edit') {
    span.focus(); _selectAll(span); // tap without drag → open keyboard
  }
  dragMoved = false; dragPtrType = '';
});
```

---

## Creating and Removing Labels

```javascript
function _annotateTextCreate(x, y) {
  const fontSize = _ANNOTATE_TEXT_SIZES[_annotateSize] || 22;
  const t = { id: makeId(), text: '', x, y, color: _annotateColor, fontSize, el: null };
  _annotateTexts.push(t);
  _annotateAddTextEl(t);
}

function _annotateTextRemove(id) {
  const idx = _annotateTexts.findIndex(t => t.id === id);
  if (idx === -1) return;
  _annotateTexts[idx].el?.remove();
  _annotateTexts.splice(idx, 1);
}

function _annotateTextDismiss() {
  _annotateTexts.forEach(t => t.el?.remove());
  _annotateTexts = [];
}
```

Labels are created on canvas tap when the text tool is active:

```javascript
// In the canvas pointerup handler:
if (_annotateTool === 'text' && _annotateTextMode === 'edit' && !focused) {
  _annotateTextCreate(pos.x, pos.y);
}
```

---

## Save / Compositing (Canvas Layer)

At save time, DOM labels are re-drawn onto the output canvas at full resolution. Since `background` on a DOM element doesn't transfer to canvas, the pill is redrawn manually.

### Rounded rect helper

Safari didn't reliably support `ctx.roundRect`, so the path is built manually:

```javascript
function _annotateRoundRect(ctx, x, y, w, h, r) {
  ctx.beginPath();
  ctx.moveTo(x + r, y);
  ctx.lineTo(x + w - r, y);     ctx.arcTo(x + w, y,     x + w, y + r,     r);
  ctx.lineTo(x + w, y + h - r); ctx.arcTo(x + w, y + h, x + w - r, y + h, r);
  ctx.lineTo(x + r, y + h);     ctx.arcTo(x,     y + h, x,     y + h - r, r);
  ctx.lineTo(x, y + r);         ctx.arcTo(x,     y,     x + r, y,         r);
  ctx.closePath();
}
```

### Composite loop

```javascript
// Scale factors: display pixels → full-resolution output pixels
const scaleX = out.width  / container.clientWidth;
const scaleY = out.height / container.clientHeight;
const avgScale = (scaleX + scaleY) / 2;

ctx.textBaseline = 'top';

for (const t of _annotateTexts) {
  if (!t.text.trim()) continue;

  const fs  = t.fontSize * avgScale;
  ctx.font  = `800 ${fs}px -apple-system,"Helvetica Neue",Arial,sans-serif`;
  const tw  = ctx.measureText(t.text).width;

  const px  = 10 * scaleX;           // horizontal padding
  const py  = 5  * scaleY;           // vertical padding
  const bx  = t.x * scaleX;
  const by  = t.y * scaleY;
  const bw  = tw + px * 2;
  const bh  = fs * 1.25 + py * 2;
  const rad = 6 * avgScale;

  // Background pill
  _annotateRoundRect(ctx, bx, by, bw, bh, rad);
  ctx.fillStyle   = t.color;
  ctx.fill();

  // Subtle dark border for contrast on any background
  ctx.strokeStyle = 'rgba(0,0,0,0.38)';
  ctx.lineWidth   = 2.5 * avgScale;
  ctx.stroke();

  // White text
  ctx.fillStyle = '#ffffff';
  ctx.fillText(t.text, bx + px, by + py + fs * 0.05);
}
```

---

## Color and Size

Labels share state with the pen tool — no separate pickers:

- **Color**: `_annotateColor` (set by swatch buttons, e.g. `#ff3b30`, `#ffcc00`, `#34c759`, `#007aff`, `#ffffff`, `#000000`)
- **Size**: `_annotateSize` → `_ANNOTATE_TEXT_SIZES` → font px

---

## Key Pattern to Port

1. **Editing**: `contentEditable` span inside an absolutely-positioned drag wrapper. Set `background` inline from the label color. White bold text on top.
2. **Save**: Use `ctx.measureText` to compute pill width, then draw filled rounded rect + stroke + `fillText` at scaled coordinates.
3. **Drag vs. type**: `setPointerCapture` + movement threshold. Apple Pencil always drags; finger tap focuses for typing.
