# 🐰 Animator + Mochi

A little animation studio in your browser. Write a `draw` function, hit play, and watch it move.
It also has **Mochi**, a round, bunny-eared virtual pet that lives on the canvas.

---

## 🍡 Meet Mochi

Mochi has two feelings you can track:

| Stat | Starts at | What it means |
| --- | --- | --- |
| 😊 **Mood** | 50 | 0 is super sad, 100 is thrilled |
| 🍓 **Fullness** | 30 | Eating makes Mochi rounder, and exercise slims it down |

Mochi's state is saved in your browser, so it's still there when you come back.

### Care buttons

| Button | Effect | What you'll see |
| --- | --- | --- |
| 🍓 **Feed** | fullness +15, mood +5 | A strawberry drops into Mochi's mouth |
| ✋ **Pet** | mood +10 | A hand strokes its head and hearts float up |
| 💧 **Splash** | mood −15 | Water drops rain down and splash |
| 🏃 **Exercise** | fullness −20 | A dumbbell pumps while sweat flies |
| 📱 **Doomscroll** | fullness −10 | Mochi stares at an endless feed |

### Watch out

- 🚫 **Too hungry to work out.** Below 20 fullness, Mochi refuses to exercise.
- ⚠️ **Stuffed.** From 85 fullness the meter warns you, and at 100 it says **FULL!**
- 💥 **Boom.** If you feed a full Mochi, it explodes. Press **🐣 New Mochi** to start over.
- ⏳ **Time passes.** Every 5 seconds, mood drifts back toward 50 and Mochi gets a bit hungrier.

### Moods

😭 super sad → 😠 grumpy → 😐 neutral → 😊 happy → 🤩 thrilled ✨

---

## ✏️ Drawing

Every drawing is a `draw` function that returns a list of `Path`s:

```gleam
fn draw(shape_slider: Int) -> List(Path) {
  [Path(Line(Point(0, 0), Point(100, 100)), 0, 10, 2)]
}
```

`Path(shape, start, end, thickness)` draws a shape between two times.

**Shapes**

| Shape | Description |
| --- | --- |
| `Line(start, end)` | A plain line |
| `ColorLine(start, end, color)` | A coloured line |
| `Circle(center, radius, color)` | A circle outline |
| `Arc(center, radius, from, to, color)` | Part of a circle, in degrees (0° points right, 90° points down) |
| `Vanish(shape, at)` | The shape disappears at time `at` |

Colours are `Rgb(r, g, b)`, with each part from 0 to 255.

**Pet drawings:** a draw function written as `draw(shape_slider, mood, fullness)` gets Mochi's current state.
