## Cursor Cloud specific instructions

This is a Python homework repository with 6 standalone arithmetic exercise scripts (`arithmetic_op01.py` through `arithmetic_op06.py`). There is no framework, no build step, and no database.

### Running scripts

Each script runs independently: `python3 arithmetic_opXX.py`

### Linting

`pycodestyle arithmetic_op*.py` — pre-existing style warnings exist in the student code and should not be fixed unless the assignment explicitly requires it.

### Testing

- `pytest` is the test framework (used by CI).
- **Test files are not included in this repo.** They live in a private repository (`Codeschool-Python-Test/arithmetic_operators_test`) and are only checked out during GitHub Actions CI via a secret token (`TEST_KEY`). Local `pytest` will report `0 items collected`.
- To verify scripts work locally, run each one and check the output.

### Important caveats

- The README instructs students not to remove comments from the exercise files.
- Python 3.9+ is required (CI uses 3.9; the VM has 3.12).
