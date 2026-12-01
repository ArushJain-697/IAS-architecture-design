# IAS Architecture

I built a small simulator of the IAS (von Neumann) computer in Python, to learn computer architecture. It's simplified.

- `assembler.py` turns `assembly.txt` into machine code in `binary.txt`.
- `ias.py` loads that and runs it with a fetch, decode, execute cycle.

## Run it

You need Python 3.

```bash
git clone https://github.com/ArushJain-697/IAS-architecture-design.git
cd IAS-architecture-design
python3 assembler.py
python3 ias.py
```

Keep all the files in the same folder.
