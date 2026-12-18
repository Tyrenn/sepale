---
"@sepale/style": minor
"@sepale/components": minor
---

`Button` takes a `loading` prop: while the work the press started runs, a spinner (`Loading`, `spinner`) comes before the label, or after it with `loadingAt="end"`, in the size `loadingSize` gives (`xs` by default); it takes the place of the icon on its side, if there is one, so the button keeps its width, the button is `aria-busy` and disabled (an `<a>` loses its `href` and gets `.btn-disabled`, as when disabled), so a second press cannot send the work twice. It carries a new part, `.btn-loading`, for a family to dress the state; every family keeps the button's own look while it loads instead of the disabled one.
