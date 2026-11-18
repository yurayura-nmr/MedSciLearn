# MicroCal iTC200: Manual Syringe Wash Workaround

A workaround for when the automatic **Syringe Wash (Short/Long)** no longer works (for example, it produces no waste and the washing tool is out of service) but **Syringe Fill** and **Dry Syringe** still work.

The automatic wash is just *water, then methanol, then drying* (iTC200 manual MAN0560, sections 5.3.5 to 5.3.7). 
This procedure reproduces that sequence by using the working Syringe Fill routine to load each liquid, expelling it with the plunger controls, and finishing with **Dry Syringe**.

> **Status:** All steps (1 to 8) are tested on our instrument, including drying the methanol with Dry Syringe only.

## What you need

- Milli-Q water
- Methanol (MeOH)
- PCR tubes
- Kimwipe or other lab absorbent paper

## Before you start

- Use the **normal experimental schedule**, so the software expects about **39.4 µL** of sample to be loaded.
- Work with the pipette in a safe position, away from the cell. Never run the plunger controls while the syringe is inserted in the cell.
- Methanol is flammable and volatile. Keep volumes small, avoid open flames, and work in a ventilated area.
- If the Fill Port Adaptor (FPA) has to be connected to the pipette, **do not over-tighten it**. The manual warns that excessive force can damage the titration syringe.

## Procedure

### Rinse 1: Milli-Q

1. **Prepare the tube.** Pipette **100 µL of Milli-Q** into a PCR tube, as you would for a new sample, and place it in the **Load** position (the micro-centrifuge tube holder).
2. **Run the load routine.** Click **Syringe Fill** on the *Instrument Controls* tab and follow the on-screen prompts.
3. **Let the ITC load the water.** The instrument fills the syringe with Milli-Q as if it were sample.
4. **Empty the syringe.**
   1. Move the pipette to the **rest position**.
   2. Lay a Kimwipe (or other absorbent paper) under the needle tip.
   3. In the *Pipette* control pane on the *Instrument Controls* tab:
      - Click **Close Fill Port**.
      - Set **Distance** to **40 µL**.
      - Click **Dn** (down).
   
   The plunger moves down and expels the full 40 µL onto the paper.

### Rinse 2: Milli-Q again

5. Repeat steps 1 to 4 with fresh Milli-Q in a new PCR tube.

### Rinse 3: Methanol

6. Load **50 µL of methanol** into a PCR tube and run it through the same Syringe Fill routine as above (steps 1 to 3).

### Drying

7. **Run Dry Syringe.** Methanol is volatile, so the plunger commands do not need to be used to expel it. Click **Dry Syringe** on the *Instrument Controls* tab and follow the on-screen prompts. The washing module pulls a vacuum through the syringe for about 5.8 minutes.
8. The manual describes this routine as intended for a syringe that has been cleaned manually and left with methanol in it. The result can be checked visually by moving the plunger up and down (**Up** / **Dn** in the *Pipette* control pane).

## (Optional) Verification

Before running real samples after using this workaround:

1. Do a **water-into-water titration** (Milli-Q in the cell and in the syringe).
2. Check that the baseline is flat and the injection heats are small and consistent.
3. Large or persistent offsets, or a drifting baseline, suggest **leftover methanol** (dry longer) or **carryover** (add another Milli-Q rinse).

## Notes

- The official manual does not describe a manual wash. This procedure combines documented routines (Syringe Fill, Dry Syringe) with the documented plunger controls (Close Fill Port, Dn, Distance).
- If **Dry Syringe** fails or does not leave the syringe dry, check the washing module vacuum line. The manual's *No flow during washing* table (section 8.10) lists loose tubing, a loose vacuum tube, a clogged bottle filter, or a clogged pump. Running **Cell Buffer Rinse (Short)** after tightening the vacuum tube is the manual's quick check.
- A syringe that is partly clogged will cause fill problems and bad data. The manual describes a brush-and-wire cleaning method in section 7.5.
- Detergent cleaning of the syringe is only recommended by the manual for reverse titrations (protein in the syringe). It is not part of this procedure.

## Reference

MicroCal iTC200 System User Manual, MAN0560: sections 5.3.5 (Syringe wash, short), 5.3.6 (Syringe wash, long), 5.3.7 (Dry syringe), 5.4.1 (Loading the titration syringe), 7.5 (Replacing and cleaning the titration syringe), 8.10 (Washing module troubleshooting).
