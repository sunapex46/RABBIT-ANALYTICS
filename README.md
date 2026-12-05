# RABBIT ANALYTICS v2.0
GitHub Pages: upload all files and folders at repository root. Do not upload real workbooks or passwords. Libraries load from CDN; browser decryption is not verified with real encrypted workbooks.
Sales: annual file names containing year, monthly sheets named 1월 etc.; A date B transaction C product D quantity E payment F total. Missing dates are not zero. Multiple amounts per transaction excluded for review. Compare original totals before interpreting.
External CSV: date,type,value,note,url. No automatic collection. Regression is exploratory OLS with calendar and available numeric variables; no causal inference. Change points use exact penalized segmentation, not pruned PELT. DFT and simple weekly decomposition, not FFT or STL. Customer snapshot only.
Run tests: node tests/analysis.test.cjs.
