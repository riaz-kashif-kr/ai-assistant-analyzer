# ai-assistant-analyzer
A short Python script analyzing synthetic chatbot response times (in seconds) to compare central tendency metrics and detect slow responses. Completed as part of Cisco Networking Academy's *Data Science Essentials with Python*.

## Dataset
```python
times = [1.2, 0.9, 8.5, 1.1, 1.0]
```

## Objectives
1. Calculate the mean (average) response time.
2. Sort the dataset and find the median.
3. Print all response times slower than 3 seconds.
4. Evaluate which metric better reflects a typical user's wait and whether the `8.5` value should be ignored.

## Output
Running `response_times.py` produces:

```text
Average: 2.54
[0.9, 1.0, 1.1, 1.2, 8.5]
Median: 1.1
8.5
```

## Findings
* **Typical Wait Time:** The **median (`1.1` seconds)** better represents a typical user's wait, as most responses fall around `1.05–1.1` seconds. The mean (`2.54` seconds) is skewed upward by the single `8.5`-second delay and does not reflect the normal experience.
* **Handling the `8.5` Value:** It should **not** be ignored. Although `8.5` is unusual compared to the rest of the data (`0.9–1.2`), it is an actual recorded value and signals an outlier worth investigating rather than discarding.

## Usage
```bash
python response_times.py
```
