# Sensor Calibration Drift

Fit sensor error against elapsed time and report drift slope and residual error.

![Sample run from Sensor Calibration Drift](docs/demo.webp)

## Run

Install Node.js 22 or newer. Run these commands from the repository root.

```sh
node app.mjs sample.json
```

Replace `sample.json` with a JSON file following the same structure. The app prints a JSON report to standard output.

Each triple gives [elapsed hours, reference, reading]. Use two or more samples with at least two distinct times.

## Verify

Run `python check.py` with Python 3.11 or newer after the build step when applicable. The check verifies the bundled scenario and confirms that an invalid input returns an error.

## Report field `maxAbsoluteError`

Shows the largest absolute reading error against the reference before drift correction. Input files can use UTF-8 with or without a byte order mark.
