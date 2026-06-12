# Indian Medicine Dataset

A comprehensive collection of data about various medicines available in India, split into type-specific datasets for ease of consumption and performance.

* **Total Medicines**: 253,973
* **Category Partitioning**: 14 Type-specific JSON files

---

## Dataset Split & File Breakdown

To avoid dealing with a single massive 96MB JSON file, the dataset has been partitioned into separate, smaller JSON files based on the form and delivery method of the medicine:

| File Link | File Name | Record Count | Percentage | Description / Included Types |
| :--- | :--- | :--- | :--- | :--- |
| [medicine-tablets.json](file:///Users/sivabharathy/Desktop/medicine-dataset/medicine-tablets.json) | `medicine-tablets.json` | 158,998 | 62.60% | Standard tablets, dispersible tablets (DT), mouth-dissolving (MD), vaginal tablets (VT), and release-type formulations (SR, ER, PR, CR, XL, MR, XR, DR, captabs). |
| [medicine-injections.json](file:///Users/sivabharathy/Desktop/medicine-dataset/medicine-injections.json) | `medicine-injections.json` | 32,832 | 12.93% | Injectables, IV infusions, pre-filled syringes, vials, and ampoules. |
| [medicine-syrups.json](file:///Users/sivabharathy/Desktop/medicine-dataset/medicine-syrups.json) | `medicine-syrups.json` | 28,064 | 11.05% | Syrups, oral suspensions, liquids, expectorants, oral solutions, elixirs, and mixtures. |
| [medicine-capsules.json](file:///Users/sivabharathy/Desktop/medicine-dataset/medicine-capsules.json) | `medicine-capsules.json` | 15,943 | 6.28% | Standard capsules, softgel gelatin capsules, and instacaps. |
| [medicine-creams-ointments-gels.json](file:///Users/sivabharathy/Desktop/medicine-dataset/medicine-creams-ointments-gels.json) | `medicine-creams-ointments-gels.json` | 8,439 | 3.32% | Topical creams, ointments, gels, pastes, and liniments. |
| [medicine-drops.json](file:///Users/sivabharathy/Desktop/medicine-dataset/medicine-drops.json) | `medicine-drops.json` | 5,215 | 2.05% | Eye drops, ear drops, and nasal drops. |
| [medicine-lotions-soaps.json](file:///Users/sivabharathy/Desktop/medicine-dataset/medicine-lotions-soaps.json) | `medicine-lotions-soaps.json` | 2,011 | 0.79% | Skin lotions, medicated shampoos, soaps, face washes, cleansers, and syndet bars. |
| [medicine-inhalers-sprays.json](file:///Users/sivabharathy/Desktop/medicine-dataset/medicine-inhalers-sprays.json) | `medicine-inhalers-sprays.json` | 838 | 0.33% | Inhalers, nasal/oral sprays, rotacaps, respules, transhalers, and aerosols. |
| [medicine-powders-granules.json](file:///Users/sivabharathy/Desktop/medicine-dataset/medicine-powders-granules.json) | `medicine-powders-granules.json` | 571 | 0.22% | Dusting powders, oral granules, and sachets. |
| [medicine-kits.json](file:///Users/sivabharathy/Desktop/medicine-dataset/medicine-kits.json) | `medicine-kits.json` | 237 | 0.09% | Treatment kits and combipacks. |
| [medicine-vaccines.json](file:///Users/sivabharathy/Desktop/medicine-dataset/medicine-vaccines.json) | `medicine-vaccines.json` | 176 | 0.07% | Vaccines (e.g., rabies, tetanus, pediatric vaccines). |
| [medicine-suppositories.json](file:///Users/sivabharathy/Desktop/medicine-dataset/medicine-suppositories.json) | `medicine-suppositories.json` | 124 | 0.05% | Suppositories and vaginal pessaries. |
| [medicine-lozenges.json](file:///Users/sivabharathy/Desktop/medicine-dataset/medicine-lozenges.json) | `medicine-lozenges.json` | 28 | 0.01% | Throat lozenges and pastilles. |
| [medicine-others.json](file:///Users/sivabharathy/Desktop/medicine-dataset/medicine-others.json) | `medicine-others.json` | 497 | 0.20% | Miscellaneous forms including mouth gargles, nail lacquers, oral jellies, nano shots, linctuses, and emulsions. |

---

## Schema & Data Fields

Each JSON file contains an array of objects representing individual medicines. All files share the same flat schema:

| Field Name | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `id` | String | Unique identifier for the medicine. | `"1"` |
| `name` | String | Brand name and strength/form description. | `"Augmentin 625 Duo Tablet"` |
| `price(₹)` | String | Price in Indian Rupees (₹). | `"223.42"` |
| `Is_discontinued` | String | Discontinuation status (`"TRUE"` or `"FALSE"`). | `"FALSE"` |
| `manufacturer_name` | String | Pharmaceutical company manufacturing the medicine. | `"Glaxo SmithKline Pharmaceuticals Ltd"` |
| `type` | String | System of medicine (e.g. `"allopathy"`). | `"allopathy"` |
| `pack_size_label` | String | Retail pack configuration (e.g., strip size, volume). | `"strip of 10 tablets"` |
| `short_composition1` | String | Primary active ingredient and strength. | `"Amoxycillin (500mg)"` |
| `short_composition2` | String | Secondary active ingredient and strength (if any). | `"Clavulanic Acid (125mg)"` |

### JSON Data Example

```json
[
    {
        "id": "1",
        "name": "Augmentin 625 Duo Tablet",
        "price(₹)": "223.42",
        "Is_discontinued": "FALSE",
        "manufacturer_name": "Glaxo SmithKline Pharmaceuticals Ltd",
        "type": "allopathy",
        "pack_size_label": "strip of 10 tablets",
        "short_composition1": "Amoxycillin  (500mg) ",
        "short_composition2": "  Clavulanic Acid (125mg)"
    }
]
```

---

## Usage and Contributions

This dataset is open for use by anyone interested in exploring Indian pharmaceutical products. If you wish to contribute:

1. **Missing Medicines**: If any medicine is missed, feel free to fork this repository and open a Pull Request against the appropriate type-specific JSON file.
2. **Data Correction**: If you feel any data is wrong, kindly create a PR to help maintain valid, updated data.
