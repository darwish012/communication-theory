# Digital Communication Chain Simulation (MATLAB)

A MATLAB script that simulates the source-coding part of a digital communication system for a sampled sine wave: sampling, 16-level uniform quantization, fixed-length encoding and decoding, and Huffman encoding and decoding, followed by a comparison of the two coding schemes.

## What is implemented

1. Input signal: `x = sin(0.2*pi*t)` for `t = 0:0.1:15`.
2. Sampling: every second sample of `x` is kept.
3. Quantization: a user-defined function `Quantizer(signal, levels)` maps each sample to the nearest of 16 uniformly spaced levels (placed symmetrically around zero, with spacing `(round(max) - round(min)) / levels`). It also returns the SQNR, which the function sets to the formula value `3 * levels^2`.
4. Fixed-length coding: each quantized value is replaced by its level index (0 to 15, 4 bits) and decoded back; the script prints whether the decoded signal equals the quantized signal.
5. Huffman coding: symbol probabilities are estimated from the quantized signal, then `huffmandict`, `huffmanenco` and `huffmandeco` are used; the script prints whether the decoded signal equals the quantized signal.
6. Metrics: SQNR, source entropy, average Huffman code length, coding efficiency (`entropy / average length`) and compression ratio (`4 / average length`) are computed and displayed.
7. Plot: the input signal and the fixed-length decoded output on the same axes.

## Files

| File | Description |
| --- | --- |
| `code` | The MATLAB script, including the `Quantizer` function at the end (no file extension). |

## How to run

- Requires MATLAB with the Communications Toolbox (for `huffmandict`, `huffmanenco`, `huffmandeco`). Local functions inside a script file need MATLAB R2016b or later.
- Copy the contents of `code` into a file such as `comm_chain.m`. Do not name the file `Quantizer.m`, because the script defines a function with that name.
- Run the script. The two `isequal` checks, the SQNR, the efficiency and the compression ratio are printed in the Command Window, and the figure opens automatically.

## Author

Abdelrahman Darwish (GitHub: [@darwish012](https://github.com/darwish012))
