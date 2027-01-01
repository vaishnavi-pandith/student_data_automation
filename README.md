# Student data tool

A command line tool that cleans, sorts and ranks student records from an Excel or CSV file, then saves the result. This was my first Python project.

## What it does

- Reads `.csv` and `.xlsx` files
- Tidies column names, trims spaces and removes empty rows
- Sorts by one or more columns, such as CGPA and then name
- Ranks the top N students, and gives tied students the same rank
- Saves the result to Excel, and to CSV if you want it

## Try it

```bash
git clone https://github.com/vaishnavi-pandith/student_data_automation.git
cd student_data_automation
pip install -r requirements.txt
python src/main.py
```

When it asks for a file, type `data/student_dataset_100.csv`. That is a made-up set of 100 students. The result goes into the `output` folder.

## Files

- `src/main.py`: the menu and the overall flow
- `src/loader.py`: reads the file
- `src/cleaner.py`: cleans the columns and values
- `src/sorter.py`: sorts
- `src/ranker.py`: ranks and picks the top N
- `src/exporter.py`: saves to Excel or CSV

Built with Python, pandas and openpyxl.

## Next

- Tests for each file in `src`
- A default that points to the sample data
