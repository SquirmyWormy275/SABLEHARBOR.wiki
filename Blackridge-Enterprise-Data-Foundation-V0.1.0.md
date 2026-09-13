[Wiki home](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Home) · [Reading room](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Reading) · [Topic](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Blackridge-case-Reading-Room) · [Repository source](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/dff38f04131b8f10cd62b543becb71aec5a7080a/blackridge/README.md)

**Reading edition:** Full source text from the published repository snapshot. Original status, dates, historical limits and later supersession still apply.

# Blackridge Enterprise Data Foundation v0.1.0

This package deterministically builds the public Blackridge 2015 enterprise database and
SQL-derived master workbook. It preserves the public/private boundary: no private evaluator
control-plane data is stored in the public schema or generated workbook.

```bash
cd blackridge
python -m pip install -e '.[dev]'
python -m blackridge doctor
python -m blackridge generate --profile smoke --seed 20150112
python -m blackridge generate --profile m00 --seed 20150112
python -m blackridge generate --profile full_2015 --seed 20150112
python -m blackridge validate --profile full_2015
python -m blackridge export all --profile full_2015
pytest
```

The canonical source is SQLite. Excel is a generated human interface. Generated databases,
workbooks, reports, and manifests record hashes and validation state.
