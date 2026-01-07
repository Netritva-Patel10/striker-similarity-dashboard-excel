# ⚽ Striker Similarity Dashboard (Excel)

## 📌 Project Overview
This project is an Excel-based **Striker Similarity and Performance Comparison Dashboard** designed to identify the **closest stylistic alternative** to a selected forward using **percentile-based attacking metrics**.

Rather than comparing raw totals, the model focuses on **playing style similarity**, making it useful for scouting, recruitment shortlisting, and replacement analysis.

---

## 🧠 Methodology
- All attacking metrics are converted into **percentiles (0–100)** to allow fair comparison across players.
- A **similarity score** is calculated using the **average absolute difference** between percentile values.
- The player with the **lowest similarity score** is identified as the closest stylistic match.

This approach highlights *how* players perform rather than *how much* they produce.

---

## 📊 Key Metrics Used
- Goals per 90
- Expected Goals (xG) per 90
- Shots per 90
- Shots on Target per 90
- Assists per 90
- Box Touches per 90

---

## 🕸️ Radar Comparison
The dashboard includes a **radar chart** that visually compares:
- **Base Player** (selected striker)
- **Closest Stylistic Match** (model output)

### How to interpret the radar:
- Overlapping shapes indicate higher stylistic similarity
- Gaps highlight trade-offs (e.g., shot volume vs efficiency)
- All values are expressed as percentiles (0–100)

The radar is designed for **pattern recognition**, while exact values are provided in a supporting stats table.

---

## 🧭 How to Use the Dashboard
1. Navigate to the **Similarity_Model** sheet.
2. Use the **“Select Base Player”** dropdown to choose a striker.
3. The model automatically identifies the **closest stylistic match**.
4. Open the **Dashboard** sheet to view:
   - Selected base player
   - Closest match
   - Radar comparison
   - Percentile-based stats table
5. Changing the base player dynamically updates all results.

---

## 🔒 Sheet Protection
Dashboard and visualisation sheets are protected to:
- Prevent accidental edits
- Preserve layout and formatting
- Ensure a clean viewing experience

Analytical logic and raw data are maintained separately to support transparency and maintainability.

---

## 🛠️ Tools & Techniques Used
- Microsoft Excel
- Advanced formulas (XLOOKUP, PERCENTILE, RANK)
- Data Validation (Dropdowns)
- Radar Charts
- VBA  
  *(Used to automate similarity ranking due to limitations in older Excel versions)*

---

## 🎯 Use Cases
- Player scouting and recruitment
- Stylistic replacement analysis
- Shortlisting comparable forwards
- Data-driven performance profiling

---

## 📝 Notes
This project is part of a broader football analytics portfolio focused on **talent identification, similarity modelling, and performance analysis using accessible tools like Excel**.
