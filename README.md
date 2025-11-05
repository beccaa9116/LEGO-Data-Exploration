# 🧱 LEGO Data Analysis — Exploring Themes, Colors, and Complexity 💛

This project explores **LEGO’s design evolution** using open data from the [Rebrickable Datasets](https://rebrickable.com/downloads/).  
Through a mix of data analysis, storytelling, and visualization, it uncovers how LEGO sets have grown in **complexity**, how **colors** define design language, and how iconic themes like **Harry Potter** shape creative trends.

---

## 🌟 Project Overview

This notebook combines **data analytics** and **creativity**, showcasing how data can reveal the hidden patterns behind LEGO’s magic.

The analyses include:
1. 🎨 **Piece Color Rarity** — Which colors are rarest and most common in LEGO’s entire catalog?  
2. 🧱 **Set Complexity Over Time** — Have LEGO sets become more intricate across decades?  
3. 🔁 **Parts Reuse Analysis** — Which pieces are most frequently reused across different sets?  
4. 🪄 **Harry Potter Theme Analysis** — A mini-case study on one of LEGO’s most beloved franchises:
   - Set release trends over time  
   - Complexity comparison vs all LEGO sets  
   - Unique color usage and palette visualization  

---

## 📊 Datasets Used
All data was obtained from [Rebrickable’s public dataset downloads](https://rebrickable.com/downloads/):

| File | Description |
|------|--------------|
| `sets.csv` | Contains all LEGO sets with year, theme, and number of parts |
| `themes.csv` | LEGO theme hierarchy (parent and child relationships) |
| `colors.csv` | Color names and RGB codes for each LEGO color |
| `parts.csv` | Metadata on individual LEGO parts |
| `inventories.csv` | Maps LEGO sets to their inventory IDs |
| `inventory_parts.csv` | Links each inventory ID to the parts and colors used |

---

## 🧠 Technologies Used
- **Python** 🐍  
  - `pandas` for data wrangling  
  - `matplotlib` + `seaborn` for visualization  
- **Jupyter Notebook** for analysis presentation  
- **Rebrickable open datasets**

---

## 📈 Key Insights

- LEGO sets have grown **in complexity** over the years — both in scale and detail.  
- A handful of **core colors and pieces** dominate across thousands of sets, reflecting design efficiency.  
- The **Harry Potter** theme shows clear surges in releases aligned with film launches, and its palette leans toward **dark, muted tones** — echoing Hogwarts’ aesthetic.  
- LEGO’s creative strategy balances **standardization** (reuse and compatibility) with **innovation** (theme diversity and evolving design).

---

## 🪄 Example Visuals
| Analysis | Example |
|-----------|----------|
| Rarest Colors | ![Rarest Colors](docs/rarest_colors.png) |
| Set Complexity Over Time | ![Complexity Over Time](docs/complexity_trend.png) |
| Harry Potter Palette | ![Harry Potter Colors](docs/hp_palette.png) |

> *(Note: If running locally, plots are generated dynamically — no image files required.)*

---

## ⚙️ How to Run the Notebook

1. Clone or download this repository:
   ```bash
   git clone https://github.com/beccaa9116/lego-data-analysis.git
   cd lego-data-analysis
