# Visual ID Brand Style

A brand style to give an assistant before it designs something, so that colours, type, corners, shadows and motion stay consistent.

## Files

| File | Language | Characters | When to use it |
|---|---|---|---|
| [english/visual-id-brand-style-v1.md](english/visual-id-brand-style-v1.md) | English | about 880 | **Recommended.** For slides, web pages, graphics and animations when you prompt in English. |
| [arabic/visual-id-brand-style-v1-ar.md](arabic/visual-id-brand-style-v1-ar.md) | Arabic (RTL) | about 1,900 with display tags | **Recommended.** Same style, for when you prompt in Arabic. |

Use one file only. In the Arabic file, leave out the `<div>` lines when you paste. The `<code dir="ltr">` tags keep values in the right order on screen; an assistant can read them as they are.

## Use in Claude or ChatGPT

- **One design:** paste the text into a new chat, then describe what you want made.
- **Every design in a project:** paste the text into the project's instructions in Claude or ChatGPT.

The motion values (`back.out(1.6)`, `power3.inOut`) are GSAP easing names. They apply to animated work only.
