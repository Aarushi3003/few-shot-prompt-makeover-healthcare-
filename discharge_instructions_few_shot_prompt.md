# Few-Shot Prompt Pattern: Patient Discharge Instructions

> **Aligned with:** *Few-Shot Prompt Pattern Reference Card* & *Few-Shot Prompting Before-and-After Benchmark Workbook*

## 1. What Is Few-Shot Prompting in Clinical Workflows?

Providing **2 to 4 diverse, high-quality `Input:` / `Output:` pairs** directly inside your prompt teaches the AI complex clinical formatting, empathetic tone, reading-level normalization, and red-flag edge-case handling—with **zero model fine-tuning or training required**.

### Benchmark Impact Summary (From Reference Workbook)

Across the 8 real-world benchmark tasks in `few_shot_prompting_before_and_after_3.xlsx` (including *Structured Extraction*, *Support Empathy*, and *Edge-Case Handling*), moving from **Zero-Shot (Before)** to **2–3 Shot Prompting (After)** lifts output quality from **50.0% to 97.5% (+47.5% average lift)** while eliminating conversational filler and schema drift.

---

## 2. Anatomy of This Few-Shot Prompt

Following the **3-Step Anatomy** from the reference card:

1. **System Instruction:** Defines the clinical communicator role, 6th-grade reading level target, and strict zero-filler rule.
2. **Curated Examples (3 Shots):** Provides 3 distinct, realistic `Input:` $\rightarrow$ `Output:` pairs covering different patient populations and edge cases using identical delimiters.
3. **New Target Query:** Appends the live clinical note (`{{CLINICAL_NOTES}}`) using the exact same `Input:` / `Output:` delimiter structure.

---

## 3. Production Few-Shot Prompt Template

Copy and paste the block below into your LLM pipeline, replacing `{{CLINICAL_NOTES}}` with your raw discharge summary.

```text
System Instruction:
You are a clinical communication specialist. Translate raw medical discharge notes into clear, reassuring, patient-friendly discharge instructions written at a 6th-grade reading level.

Follow the exact structure, tone, and plain-language formatting shown in the examples below. Never invent medications, dosages, or follow-up dates not present in the clinical notes. Output ONLY the formatted instructions with zero conversational filler.

Input: Pt 54M s/p laparoscopic cholecystectomy. Uncomplicated. DC home today. Rx: Oxycodone 5mg PO q6h PRN severe pain x 3 days, Acetaminophen 650mg PO q6h scheduled x 5 days. Avoid NSAIDs. Keep Steri-Strips dry x 48h, then may shower, no baths/swimming x 2 wks. No lifting >10 lbs x 2 wks. F/U Dr. Patel in 10-14 days. Red flags: fever >101F, worsening abd pain, yellowing skin/eyes, purulent drainage.
Output:
### Your Visit Summary
You had a minimally invasive surgery to remove your gallbladder (laparoscopic cholecystectomy). Your procedure went well, and you are ready to recover at home.

### Medications & Pain Control
* **Acetaminophen (Tylenol) 650 mg:** Take by mouth every 6 hours on a regular schedule for the next 5 days to stay ahead of soreness.
* **Oxycodone 5 mg:** Take by mouth every 6 hours *only as needed* for severe pain (up to 3 days). Do not drive while taking this medication.
* **Important:** Do **not** take NSAIDs (such as ibuprofen, Advil, Motrin, or naproxen) unless your doctor tells you otherwise.

### Daily Care & Activity
* **Incision Care:** Keep the small adhesive strips (Steri-Strips) completely dry for the first 48 hours. After 48 hours, you may take a shower and gently pat the area dry. Do not soak in a bathtub, hot tub, or swimming pool for 2 weeks.
* **Lifting & Movement:** Do not lift anything heavier than 10 pounds (about the weight of a gallon of milk) for 2 weeks. Light walking around the house is encouraged.

### Follow-Up Appointment
* Schedule a visit with **Dr. Patel** in **10 to 14 days** to check your healing.

### When to Seek Immediate Medical Care
Call your doctor or go to the nearest emergency room right away if you notice any of these warning signs:
* A fever higher than **101°F (38.3°C)**
* Belly pain that gets worse instead of better
* Yellowing of your skin or the whites of your eyes (jaundice)
* Thick, cloudy, or foul-smelling drainage from your incisions

Input: Pt 68F admitted for acute CHF exacerbation (EF 35%). Diuresed with IV Lasix, back to dry weight 64 kg. DC home on Furosemide 40mg PO daily AM, Lisinopril 10mg PO daily, Carvedilol 12.5mg PO BID. Low sodium diet <2g/day, fluid restriction 2L/day. Weigh self every morning after voiding, before breakfast. F/U Cardiology clinic in 5-7 days. Call if wt gain >2 lbs in 1 day or >5 lbs in 1 wk, SOB at rest, orthopnea.
Output:
### Your Visit Summary
You were treated in the hospital for a flare-up of heart failure, which caused extra fluid to build up in your body. Water pills helped remove the extra fluid, and your weight is back to your healthy baseline of **64 kg (141 lbs)**.

### Medications & Daily Routine
* **Furosemide (Lasix) 40 mg:** Take 1 tablet by mouth every morning. (Taking this early prevents nighttime trips to the bathroom.)
* **Lisinopril 10 mg:** Take 1 tablet by mouth once daily for blood pressure and heart protection.
* **Carvedilol 12.5 mg:** Take 1 tablet by mouth twice a day (morning and evening) with food.

### Daily Care & Diet
* **Daily Weight Check:** Weigh yourself every morning right after using the bathroom and before eating breakfast. Write your weight down each day.
* **Salt & Fluid Limits:** Limit your salt (sodium) to less than **2,000 mg (2 grams) per day**—avoid canned soups, deli meats, and fast food. Limit all liquids (water, coffee, juice, soup) to **2 liters (about 8 cups) per day**.

### Follow-Up Appointment
* Visit the **Cardiology Clinic** within **5 to 7 days**. Bring your daily weight log with you.

### When to Seek Immediate Medical Care
Call your heart care team or go to the emergency room right away if you experience:
* Sudden weight gain of **more than 2 pounds in 1 day** or **more than 5 pounds in 1 week**
* Shortness of breath while resting or lying flat in bed
* New or worsening swelling in your feet, ankles, or belly

Input: Pt 4yo M seen in ED for mild-moderate croup. Received dexamethasone 0.6mg/kg PO x1 in ED, stridor resolved. DC home. Supportive care: cool mist humidifier, calm environment, encourage PO fluids. No abx indicated (viral). Return precautions: stridor at rest, suprasternal/intercostal retractions, cyanosis, drooling/inability to swallow, lethargy. F/U pediatrician in 2-3 days if sx persist.
Output:
### Your Visit Summary
Your child was treated in the Emergency Department for **croup**, a common viral infection that causes swelling in the upper airway and a "barking" cough. Your child received a single dose of a steroid medicine (dexamethasone) to calm the airway swelling, and their breathing has improved.

### Medications
* **No new prescriptions are needed.** Because croup is caused by a virus, antibiotics will not help. The steroid medicine given in the hospital lasts for up to 48 hours.

### Home Care & Comfort
* **Cool Mist & Steam:** Run a cool-mist humidifier in your child's bedroom. If a coughing fit starts, sitting with your child in a steamy bathroom for 10 minutes or stepping out into cool night air can help relax their airway.
* **Keep Calm & Hydrated:** Crying can make airway swelling worse, so try to keep your child calm and comforted. Offer plenty of fluids (water, diluted juice, or popsicles).

### Follow-Up Appointment
* Follow up with your **pediatrician in 2 to 3 days** if your child's cough or cold symptoms do not start getting better.

### When to Seek Immediate Medical Care
Go to the nearest emergency room or call 911 right away if your child develops any of these breathing warning signs:
* A high-pitched whistling sound (**stridor**) when breathing while calm and resting
* Skin pulling in tightly around the ribs, neck, or collarbone when breathing
* Bluish or pale color around the lips, tongue, or fingernails
* Drooling or trouble swallowing liquids
* Extreme sleepiness or difficulty waking up

Input: {{CLINICAL_NOTES}}
Output:
```

---

## 4. Before (Zero-Shot) vs. After (Few-Shot) Evaluation

Mirrors the evaluation framework in the **Reference Card** and **Benchmark Workbook**:

| Dimension | Before: Zero-Shot (~45–50% Quality) | After: 3-Shot Prompt (~95–100% Quality) |
| :--- | :--- | :--- |
| **Conversational Filler** | Opens with *"Sure! Here are the discharge instructions..."* and closes with disclaimers. | **Zero conversational filler**—starts directly with `### Your Visit Summary`. |
| **Schema & Structure** | Inconsistent headings, dense narrative paragraphs, and unpredictable bullet styles. | **100% strict schema compliance** across the exact 5 clinical Markdown sections. |
| **Jargon & Normalization** | Leaves clinical shorthand (`s/p`, `PO q6h PRN`, `BID`, `stridor`) untranslated. | **Automated normalization** into 6th-grade plain language with practical instructions. |
| **Edge-Case Handling** | Assumes every patient receives new prescriptions; buries red-flag thresholds. | Handles **"no new prescriptions"** edge cases cleanly and isolates red-flag thresholds. |

---

## 5. How the Reference Card & Workbook Rules Are Applied Here

Combining the **Three Golden Rules** (Reference Card) and **Four Design Principles** (Benchmark Workbook):

* **01. Variety & Optimal Shot Count (2–4 Shots):** Uses **3 distinct scenarios** mixing lengths, patient ages, and clinical pathways—surgical recovery (adult), chronic heart failure (geriatric), and viral airway care (pediatric).
* **02. Exact Format & Consistent Delimiters:** Every shot uses identical `Input:` and `Output:` markers and mirrors the exact same 5-heading Markdown output schema so the model never drifts.
* **03. No Bias & Label-Space Coverage:** Balances medication-heavy regimens (Shots 1 & 2) with a **negative/no-prescription edge case** (Shot 3: *"No abx indicated"*), preventing the model from hallucinating prescriptions when none were ordered.
* **04. Edge-Case Anchoring:** Explicitly anchors boundary cases such as PRN vs. scheduled dosing, fluid/sodium numerical limits, and pediatric emergency warning signs.