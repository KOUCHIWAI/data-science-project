# E-bike governance visualization

CISC7204, Class A, Team 02

This notebook calculates label frequencies from the final Guangzhou e-bike annotation dataset and produces three figures. It contains the workbook reader, English label mappings, plotting functions and results.

## Files

| File | Contents |
| --- | --- |
| `data screening, modelling and visualization` | ipynb documents - for data screening, modelling and visualization |
| `requirements.txt` | Drawing and notebook dependencies |
| `README.md` | Setup and counting methods |
| `Datasets` | Annotated datasets at each stage, plus the annotation manual |
| `Visual diagrams/【Figure 1】` - `Visual diagrams/【Figure 8】` | Main result figures used in the report |
| `Visual diagrams/05-map-and-wordclouds.jpg` | Composite: district map plus location word clouds |
| `Visual diagrams/【Accuracy Validation 01】What was compared？.jpg` | Validation design: what was compared against what |
| `Visual diagrams/【Accuracy Validation 02】Headline numbers.jpg` | Agreement and macro-F1 summary |
| `Visual diagrams/【Accuracy Validation 03–08】Confusion Matrix 01–06` | One confusion matrix per coded dimension |

## Setup

Use Python 3.11 or later. Save a copy of the final annotation workbook as `data/annotations.xlsx` beside the notebook.

```text
data screening, modelling and visualization/
    Data acquisition ( web crawler for Xiaohongshu ).ipynb
    Data semantic analysis and modelling ( with DeepSeek-v4.1-flash LLM ).ipynb
    Accuracy validation .ipynb
    Data visualization.ipynb
requirements.txt
README.md
Datasets/
    Datasets description.md
    Pre-modelling dataset（22127 records）.xlsx
    Data after deep noise removal (20,314 records).xlsx
    Annotation manual.docx
    The final dataset ( annotated version ).xlsx
Visual diagrams/
    【Accuracy Validation 01】What was compared？.jpg
    【Accuracy Validation 02】Headline numbers.jpg
    【Accuracy Validation 03】Confusion Matrix 01：Speaker Type.jpg
    【Accuracy Validation 04】Confusion Matrix 02：Stances.jpg
    【Accuracy Validation 05】Confusion Matrix 03：Governance Pain Point.jpg
    【Accuracy Validation 06】Confusion Matrix 04：Event Type.jpg
    【Accuracy Validation 07】Confusion Matrix 05：City and District.jpg
    【Accuracy Validation 08】Confusion Matrix 06：Specific Place.jpg
    【Figure 1】.jpg
    【Figure 2】.jpg
    【Figure 3】.jpg
    【Figure 4】.jpg
```

Run these commands from the visualization folder on Windows.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyter lab
```

On macOS or Linux, use `.venv/bin/python` as the environment's Python executable.

Open the notebook, select the environment's Python kernel and run all cells. The configuration cell sets `WORKBOOK_PATH`, `SHEET_NAME`, `OUTPUT_DIR` and `FONT_DIR`. The default worksheet is `Sheet1`. Figures are saved to `figures/`.

Times New Roman is required. The font folder must contain `times.ttf` and `timesbd.ttf`. The default is `C:/Windows/Fonts`; change `FONT_DIR` for another location. Fonts are supplied separately.

## Data Collection and Processing

The final dataset was generated through an 11-step data pipeline, which can be summarized into three main phases:

1. **Collection & Initial Cleaning**: Text data was collected via a custom Python web crawler, followed by data export, deduplication, and an initial round of noise cancellation.
2. **Semantic Modelling & Deep Cleaning**: The DeepSeek API was used for semantic analysis and hierarchical modelling. A second deep noise-cancellation step filtered out unrelated content and pure tags, followed by single-event extraction.
3. **Annotation & Validation**: The processed data was further excavated for governance advice and pain points, followed by comprehensive data improvement and accuracy validation to generate the final workbook.

## Data

The final workbook (The final dataset ( annotated version ).xlsx) contains 20,314 numbered text records. Keep its original worksheet headers and column positions when renaming the file. The reader checks those headers and includes rows with a record number in column A.

| Columns | Annotations |
| --- | --- |
| E, F | Speaker type and stance |
| G, H | Governance pain points and additional pain-point labels |
| I, J | Events and outcomes and additional event labels |
| N, O | Recommendation categories and subcategories |

The English display labels map to the original annotations. Source-language strings are stored as Unicode escapes in the code.

## Counting

Each distinct label contributes one count per cell. The parser splits labels on standard or full-width vertical bars, trims whitespace and excludes blank and unidentifiable labels. Similar phrases keep separate counts.

Pie percentages use the total valid label assignments in the relevant column. A record with several labels contributes to several categories. Percentages are rounded to one decimal place.

The Sankey diagram counts every speaker–stance pair within each record. Twenty-three records have two speaker types, giving 20,337 pairs from 20,314 records. Band widths depend on both group size and stance frequency.

## Outputs

| File in 'Visual diagrams'| Content |
| --- | --- |
| `【Figure 1】`–`【Figure 8】` | Main result figures used in the report |
| `05-map-and-wordclouds.jpg` | Composite: district map plus location word clouds |
| `【Accuracy Validation 01】What was compared？.jpg` | Validation design: what was compared against what |
| `【Accuracy Validation 02】Headline numbers.jpg` | Agreement and macro-F1 summary |
| `【Accuracy Validation 03–08】Confusion Matrix 01–06` | One confusion matrix per coded dimension |


All text uses Times New Roman. Each PNG is 3,600 pixels wide with 300 dpi metadata. The notebook gives the frequency tables and discusses the results beside each figure.

## Word clouds

| Column | Phrases shown | Distinct labels | Share of valid assignments shown |
| --- | --- | ---: | ---: |
| H | Top 32 | 334 | 81.3% |
| J | All 10 | 10 | 100.0% |
| O | Top 30 | 3,151 | 66.5% |

Clouds use whole phrases ranked by frequency. Ties follow first occurrence in the worksheet. The weight `(c / c_max) ** 0.33` controls initial font size and gray level. Long phrases may be reduced to fit the available space. Layout seeds are 17 for H, 39 for J and 22 for O.

## Limitations

The figures describe the collected online texts. Platform participation, collection criteria and annotation quality affect the distributions. Several records may refer to the same event.

The layout and translation dictionary are fitted to the final workbook. A revised label set may need additional translations, colors or spacing. Font files and Pillow versions can affect the layout.
