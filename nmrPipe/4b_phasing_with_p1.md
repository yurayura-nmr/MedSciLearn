# Setting the Pivot Point and Phasing with p1 in nmrPipe

A p0 correction alone phases the spectrum correctly at one point only. 
If peaks far from that point are still out of phase, you need a **p1** correction. 
To make p1 behave predictably, you first set a **pivot point**: the position in the spectrum that p1 leaves untouched.

> **Before you start:** the `ft.com` script for your experiment has run once,
> and you can display the spectrum with `nd` (or `nmrDraw`).
> Replace `ft.com` below with the script you are actually using (for example `ft_hnco.com`).

---

## 1. Phase one point with p0 only

1. Open the spectrum with `nd`.
2. Pick the **right-most or left-most peak** of the spectrum.
3. Press **h** (horizontal trace) and use **only the p0 slider** until this peak is perfectly in phase.

> **Tip:** to make the next steps easier, you may save this p0 in the script, process once, and then reload the spectrum.
> Do this by putting the p0 value into the `PS` line of `ft.com`, running `./ft.com`, and reopening with `nd`.
> If you do this, the current p0 in the script is the value you will add to in step 3.

---

## 2. Set the pivot point

When p0 is correct at **one point** in the spectrum:

1. **Click below the peak, in the grey area of nmrDraw.**
2. An **arrow** appears at that position. This is the pivot point.

The pivot now stays fixed: whatever you do with p1 will not change the phase at the arrow.

---

## 3. Phase the far end with p1

1. Move to the part of the spectrum **farthest away from the arrow**.
2. Use the **p1 slider, NOT p0**, until the peaks there are perfectly in phase.

> **Important:** even though you only moved p1, the displayed **p0 and p1 values both change**.
> This is expected, because p1 is applied around the pivot point. Note down **both** values.

---

## 4. Add the values to the script

Open the script:

```
gedit ft.com &
```

Find the `PS` line, for example:

```
| nmrPipe -fn PS -p0 0 -p1 0 -di                \
```

The new values must be **added to the values already in the script**:

- If the script currently has `-p0 0 -p1 0`, use your noted values **as they are**.
- If the script has other values, **add** your noted p0 and p1 to the existing ones. Be careful with **negative** phases: in that case you **subtract**.

| Script value | Noted value | New value in script |
|------|------|------|
| p0 = 0 | p0 = +7 | p0 = +7 |
| p0 = +7 | p0 = +3 | p0 = +10 |
| p0 = +7 | p0 = -3 | p0 = +4 |
| p0 = -5 | p0 = +3 | p0 = -2 |

The same rule applies to p1. (The numbers in the table are only examples.)

> **Safest way to edit:** do not retype the whole line.
> Click next to the number after `-p0` (or `-p1`) and change only that number, so the `|` at the start and the `\` at the end of the line stay intact. Save with **Ctrl+S**.

---

## 5. Reprocess

```
./ft.com
```

---

## 6. Check the result

Display the spectrum again with `nd` (or `nmrDraw`) and use **h** to check the horizontal trace on a peak at the left side and one at the right side of the spectrum. 
All peaks should now be perfectly in phase. If not, repeat from step 1 with the new script values.

---

## Summary

| Step | Action |
|------|--------|
| 1 | Phase the right-most or left-most peak with **p0 only** |
| 2 | Click in the **grey area** below the peak to set the pivot arrow |
| 3 | Phase the farthest part with the **p1 widget**; note down both p0 and p1 |
| 4 | **Add** (or subtract, for negative phases) the values to the `PS` line in `ft_*.com` |
| 5 | Run `./ft_*.com` |
| 6 | Reopen with `nd` or `nmrDraw` and confirm the phase |
