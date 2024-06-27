We also provide a [LINK] bdm.ipynb notebook that:
1. Read data outputed by [LBA enumeration program](https://github.com/LexLoki/pybdm-lba/wiki/Linear-Bounded-Automata-enumeration-program)
2. Compute symmetries of generated strings
3. Read data from original BDM binary 1 dimension Turing Machine model
4. Compare both models complexities distributions
5. Serialize LBA distribution data in the format required for the [Block Decomposition Method](https://github.com/LexLoki/pybdm-lba/wiki/Documentation%E2%80%90Wiki#block-decomposition-method-complexity-with-linear-bounded-automata)

## On symmetry
In our simulation model (see [reference](https://mountain-eocursor-eb5.notion.site/Estimating-BDM-with-LBA-5bc261c301a648afab8839cd013c7734?pvs=97#19b730f240b74236bf80e4696ae78964)) we fill the tape with '1's and we start in the first position to the left. To account for reflection and inversion symmetry, each of our produced strings ocurrence should actually represent 4 ocurrences: original, inverted (flipping bits), reflected (transposing right to left), inverted AND reflected.

As an example, an ocurrence of `1011` should represent:
 - One ocurrence of `1011`
 - One ocurrence of `0100` (inverted)
 - One ocurrence of `1101` (reflected)
 - One ocurrence of `0010` (inverted AND reflected)