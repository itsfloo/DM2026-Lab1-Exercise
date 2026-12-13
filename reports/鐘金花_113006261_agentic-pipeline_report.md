# AgenticPipeline Report

## 1. Dataset Loading and Inspection

The pipeline began by loading the built-in 20 Newsgroups dataset using `load_dataset_tool`. The dataset contains 2,257 documents from four selected categories:

| Category | Number of Documents |
|---|---:|
| soc.religion.christian | 599 |
| sci.med | 594 |
| comp.graphics | 584 |
| alt.atheism | 480 |
| **Total** | **2,257** |

I then used `inspect_data_tool` to examine the loaded data. The inspection identified three columns:

- `text`: document content
- `category`: numerical category label
- `category_name`: category name

Dataset loading and inspection were successful.

## 2. Document Length Analysis and Visualization

During the inspection step, the pipeline generated a descriptive visualization titled **Text Length by Category**, saved as `../plots/鐘金花_agentic-pipeline_plot_describe_5.png`.

The box plot compares the character counts of documents across the four categories. The distributions show considerable variation in document length within each category. Most documents fall in the lower character-count ranges, while several unusually long documents appear as outliers. The `comp.graphics` category contains extreme outliers exceeding 60,000 characters, and `sci.med` and `alt.atheism` also contain documents with very high character counts.

This visualization shows that document lengths are not uniform across categories, which is worth keeping in mind when interpreting the later feature analyses.

## 3. Data Inspection and Preprocessing

The pipeline included tools for checking missing values and duplicate records:

- `check_missing_tool`
- `check_duplicates_tool`

In earlier executions these tools reported that no dataset was loaded in the active session, so the missing-value and duplicate-checking results were not confirmed at that stage. The `describe_data_tool` also failed in those runs because the active session did not contain a DataFrame with the required `text` column.

## 4. Document-Term Matrix and Feature Analysis

The `build_dtm_tool` converts the text documents into word-frequency representations using `CountVectorizer`. In the earlier attempts it could not complete because the session did not contain a loaded DataFrame, and a subsequent `variance_filter_tool` call failed with `ValueError: Build the document-term matrix first.`

In a later execution the workflow ran successfully. The `variance_filter_tool` produced a variance ranking (saved as `variance_filter_3`) in which the highest-variance terms are:

| Rank | Term | Variance (approx.) |
|---|---|---:|
| 1 | star | 0.142 |
| 2 | graphite | 0.095 |
| 3 | aviation | 0.075 |
| 4 | inflight | 0.058 |
| 5 | charging | 0.042 |
| 6 | evgo | 0.042 |
| 7 | airlines | 0.042 |

The top terms are mostly brand or industry names (star, graphite, aviation, inflight, airlines, evgo), which suggests the highest-variance features are concentrated in a small number of documents. The rest of the ranking, including terms such as torrente, speed, services, navigation, and monitoring, has much lower variance (around 0.01 to 0.02). The number of terms in the document-term matrix and the term-frequency results were not included in the available execution outputs, so they are not reported here.

### Spearman Correlation Filtering

The `spearman_filter_tool` ranks terms by their Spearman correlation (`spearman_r`) with the target used in that run (`spearman_filter_5`). The strongest terms are:

- technology (about 0.16)
- huge, tldr, main, and nice (about 0.155 each)
- potential (about 0.135)

After these, most terms fall around 0.125 to 0.13. The correlations are modest overall, with the top term reaching only about 0.16, so no single term shows a strong monotonic relationship with the target.

## 5. Sentiment Analysis

The sentiment distribution plot shows the counts for the three sentiment labels:

| Sentiment Label | Count |
|---|---:|
| Negative (-1) | 315 |
| Neutral (0) | 423 |
| Positive (1) | 109 |
| **Total** | **847** |

Neutral is the most common label, followed by negative, while positive is the least common. The total of 847 is smaller than the 2,257 documents in the full dataset, so this analysis appears to have been run on a subset of the data. The subset used is not stated in the available outputs.

## 6. Dimensionality Reduction and Visualization

The pipeline produced two dimensionality-reduction plots.

**PCA.** The PCA projection places most points in a dense cluster near the origin, with Dimension 1 mostly between about -2 and 10. A small number of points extend far to the right, reaching about 40 on Dimension 1, and a few reach about -20 to 25 on Dimension 2. These outliers compress most of the data into a narrow region, so the separation between groups is hard to see. The legend uses the labels -1.0, 0.0, and 1.0, which match the sentiment labels rather than the four newsgroup categories. The three colors overlap heavily, so PCA does not show clear group separation.

**UMAP.** The UMAP projection spreads the points across roughly 25 to 33 on Dimension 1 and 8 to 12.5 on Dimension 2. Unlike PCA, the points form a more continuous shape with a few local concentrations, but the three sentiment labels are still heavily intermixed. This suggests the sentiment labels are not strongly separated in the reduced space.

## 7. Planned Visualizations

The planned visualization workflow included:

1. Document-term matrix heatmap. Not confirmed in the available outputs.
2. Feature correlation heatmap. Not confirmed in the available outputs.
3. Principal Component Analysis (PCA). Generated and reviewed (Section 6).
4. t-SNE dimensionality reduction. Not confirmed in the available outputs.
5. UMAP dimensionality reduction. Generated and reviewed (Section 6).

In addition, the Text Length by Category box plot, the sentiment distribution chart, the Spearman filter chart, and the variance filter chart were generated.

## 8. Errors and Limitations

**1. Session-state issue.** The earlier failures (no dataset in the active session, and the DTM not being available) did not recur in the later execution that produced the variance and Spearman results. The root cause is still not documented, since the available source code relies on a shared `session.dataframe` and the logs do not show what changed between runs.

**2. Missing details.** The DTM size, the term-frequency output, the target variable for the Spearman filter, and the subset used for sentiment analysis are not included in the available outputs.

**3. Labeling.** The PCA and UMAP legends use sentiment labels (-1, 0, 1), not the four newsgroup categories, so these plots show sentiment separation rather than topic separation.

## 9. Conclusion

The AgenticPipeline project loaded and inspected the 20 Newsgroups data, analyzed document lengths, and ran a DTM-based feature analysis with variance and Spearman filtering. Sentiment analysis on 847 documents showed a neutral-dominant distribution. PCA and UMAP visualizations were produced, but neither shows clear separation between sentiment labels. The earlier session-state problems did not recur in the later run, although their root cause remains undocumented and several outputs (DTM size, term frequencies, and the full heatmap set) still need to be confirmed.