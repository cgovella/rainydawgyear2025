# Highlights

This git aggregates and analyze Rainydawg Radio DJ, Blawg Team, and volunteers top music picks of the year, from survey data to produce ranked year-end lists.

- **Data Cleaning**: Parses artist-title entries, normalizes text (lowercase, punctuation removal, UTF-8 transliteration), and handles edge cases for consistent matching across submissions.

- **Multiple Ranking Methodologies**: Supports Borda Count scoring (linear weighting where #1 = 12 points down to #12 = 1 point), Exponential Decay weighting (factor of 0.85), and simple inclusion/mention counts.

- **Excel Output Generation**: Exports ranked release lists to multiple Excel files including top releases by overall score, by #1 votes, by exponential decay, and by total mentions.

## Installation

You can use R and R-Studio to run this R-Markdown script.

### Required R Packages

```r
install.packages(c("readxl", "writexl", "tidyr", "dplyr", "stringr", "openxlsx"))
```

- **readxl** / **writexl**: Reading and writing Excel files for data import
- **tidyr**: Data reshaping (pivot_longer for wide-to-long transformation)
- **dplyr**: Data manipulation (select, filter, mutate, arrange, group_by, summarize)
- **stringr**: String processing (str_extract, str_replace_all, str_remove_all)
- **openxlsx**: Reading/writing Excel files with formatting support for presentation output

### Feedback

Feel free to hit the Discussions tab, if you have problems, or requests. Happy to talk on discord, or connect otherwise, to make this useful for the team.