# The CBCAcoNH: Assigning Cα and Cβ (i-1)

In Lesson 8 you assigned carbonyl carbons from the HNCO. Now we do the same with the **CBCAcoNH**, which gives us the **Cα and Cβ of the previous residue (i-1)**.

> **Remember:** In a CBCAcoNH, the <sup>1</sup>H<sup>N</sup> and <sup>15</sup>N of a peak belong to amino acid **i**, but the <sup>13</sup>Cα and <sup>13</sup>Cβ belong to the **previous** amino acid, **i-1**. This is the same logic as the HNCO, with one difference: **every root resonance now gives you two peaks** (Cα and Cβ) instead of one.

> **Before you start:** You need your processed CBCAcoNH, loaded into CCPN with the correct type synonym (as in Lesson 7), the HSQC window, and the peak list of root resonances.

---

## 1. Create a New Window (`CACB`)

The Cα and Cβ shifts are in a **completely different range** than the carbonyl (CO ~170-180 ppm; Cα/Cβ ~10-75 ppm). The `CO` window cannot show them, so we need a new window.

1. Go to **Window**, then **Create**.
2. Set the axes:

| Axis | Nucleus |
|------|---------|
| x-axis | <sup>1</sup>H |
| y-axis | <sup>13</sup>C |
| z-axis | <sup>15</sup>N |

3. Name the window **`CACB`**.
4. Click **Create window**.
5. Make sure the CBCAcoNH is displayed in this window, and set the y-axis range to cover roughly **10 to 75 ppm**.

---

## 2. Navigate Automatically

Same as in Lesson 8:

1. Open the **peak list** and choose the **HSQC**.
2. Tick **Find Peak** and check that the window is your HSQC window.
3. Select **Go to position** and choose the window **`CACB`**.

Clicking an entry in the peak list now takes you to the right <sup>1</sup>H/<sup>15</sup>N position in both windows. Press **`n`** to erase the guide markers when the window gets crowded.

---

## 3. What You Should See in the Strip

> **Orientation:** in the strip the <sup>13</sup>C axis runs with **low ppm at the top** and high ppm at the bottom. Below, "**upper**" and "**lower**" always mean the position of the peak **on the screen**.

For most residues you will see **two peaks** in the strip: the **Cα** and the **Cβ** of residue i-1.

- **Typical case:** the **Cβ is the upper peak** (lower ppm, ~25-45 ppm) and the **Cα is the lower peak** (higher ppm, ~50-65 ppm).
- **Signs:** in many CBCAcoNH versions, Cα and Cβ peaks have **opposite signs** (one positive, one negative, shown in different colors). This depends on the pulse program, so check your own spectrum. If they differ in sign, this is a very helpful way to tell them apart.

### Cases to Recognize (Spin System Hints)

These patterns already tell you something about residue **i-1**:

| Pattern | What it means |
|---------|---------------|
| **Only one peak, in the middle of the window, around 43-47 ppm** | Almost certainly a **Glycine** at i-1. Glycine has **no Cβ**, so only the Cα appears. |
| **A peak very high up in the window (~17-22 ppm)** | **Alanine** at i-1. This is its Cβ, the topmost Cβ of all amino acids. The Cα is at ~52 ppm. |
| **Both peaks in the lower part of the window and close together (Cα ~58-63 ppm, Cβ ~63-70 ppm)** | **Serine or Threonine** at i-1. See the warning below. |

> **Caution, Ser/Thr: the order can be inverted!**
> For almost all amino acids the **Cβ is the upper peak** and the **Cα is the lower peak**. For **Ser and Thr** the Cβ (Ser ~63-64 ppm, Thr ~69-70 ppm) is at **higher ppm** than the Cα (Ser ~58 ppm, Thr ~62 ppm). So the Cβ is the **lower** peak, and the two peaks can **swap places** or end up very close together. If you automatically call the lower peak Cα, you will get Ser/Thr wrong. Check the **sign** of the peaks and the typical shift values above. Both peaks also sit in the lower part of the window, which helps you recognize them.

### Typical Cβ Shifts (Helpful for a First Guess)

These are given in **ppm**, not screen position (remember: low ppm is at the top).

| Cβ range | Residues |
|----------|----------|
| ~17-22 ppm | Ala |
| ~28-34 ppm | Val, Glu, Gln, Pro, Lys, Arg, Met, His, Trp, Cys (reduced) |
| ~37-42 ppm | Ile, Leu, Asp, Asn, Phe, Tyr |
| ~62-70 ppm | Ser, Thr |

> **Note:** these are average values. Shifts vary with secondary structure and local environment, so use them as a hint, not as proof.

---

## 4. Pick and Assign Both Peaks

1. **Pick both peaks** in the `CACB` strip (Cα and Cβ).
2. For each peak, **right-click** and choose **Assign**, or press **`a`**.
3. CCPN should already **offer the assignments of the <sup>1</sup>H and <sup>15</sup>N**, because these were done before in the HSQC.
4. For the <sup>13</sup>C:
   - Choose **Add new and assign** for the first peak and assign it to **Cα of residue i-1** (or **Cβ**, depending on the peak).
   - Do the same for the second peak with the other carbon.

**Example (ubiquitin):** For the root resonance **V70**, the two peaks belong to **L69**. The <sup>1</sup>H and <sup>15</sup>N go to V70. The **upper** peak (~42 ppm) is the **Cβ of L69** and the **lower** peak (~55 ppm) is the **Cα of L69**.

> **For Gly:** if there is only one peak (~45 ppm), assign **only the Cα**. Do not create a Cβ.

---

## 5. Continue Down the List

Go through the peak list and repeat for the next root resonance:

1. Click the next entry in the peak list.
2. Find the two peaks (or one, for Gly) in the `CACB` strip.
3. Pick them and assign them (`a`).

Assign **as many i-1 Cα and Cβ as you can**.

> **Use the carbonyl as a cross-check:** the HNCO gave you the C' of the same i-1 residue. If you can already tell the identity of residue i-1 from the Cα/Cβ pattern (Gly, Ala, Ser/Thr), check that it fits with the sequence and with what you assigned in Lesson 8.

> **Look out for prolines:** proline has no amide proton, so it never appears as a root resonance. But it can be the i-1 residue, so its Cα/Cβ show up in the strip of the residue **following** the proline.

---

## Summary of Actions

| Action | Purpose |
|--------|---------|
| **Window**, **Create**: x = <sup>1</sup>H, y = <sup>13</sup>C, z = <sup>15</sup>N, name `CACB` | Window for the Cα/Cβ range |
| **Find Peak** = yes, **Go to position** = `CACB` | Jump to the same position in both windows |
| `n` | Erase the guide markers |
| Pick **two** peaks in `CACB`, then **`a`** | Assign Cα and Cβ of residue i-1 |
| **Add new and assign** for each <sup>13</sup>C | Create the Cα and Cβ resonances of i-1 |
| Upper peak = Cβ, lower peak = Cα | The normal case |
| One peak only, middle of the window (~45 ppm) | Glycine, Cα only, no Cβ |
| Peak very high in the window (~17-22 ppm) | Alanine Cβ |
| Both peaks low in the window, Cβ below Cα (~63-70 ppm) | Ser/Thr, **inverted order** |

**This is the end of the ninth lesson.**
