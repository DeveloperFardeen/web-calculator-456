# Minimal Calculator (Standard + Scientific)

## Overview
A minimal, single-file web calculator featuring both Standard and Scientific modes. It ships with a dark theme, displays Standard mode by default, and includes common scientific functions (sin, cos, tan, ln, log, sqrt, power, square, factorial, constants π and e, and reciprocal). Trigonometric functions support a DEG/RAD toggle.

Key features:
- Dark theme
- Standard mode by default
- Scientific mode toggle
- DEG/RAD angle mode for trigonometry
- Keyboard input support (0–9, +, -, *, /, %, ^, (, ), ., Enter, Backspace, Escape)
- No build step; fully self-contained HTML with inline CSS/JS

## Setup
- Download or clone the repository.
- Open index.html in any modern browser. No additional setup is required.

## Usage
- Standard mode (default):
  - Use the keypad to enter numbers and operations.
  - Press C to clear, ⌫ to backspace, and = (or Enter) to evaluate.
  - Supported operations: +, −, ×, ÷, %, parentheses, decimal.

- Scientific mode:
  - Click the Scientific tab in the header.
  - Use functions: sin, cos, tan, ln, log, √ (sqrt), x² (square), x^y (power), n! (factorial), π, e, 1/x (reciprocal).
  - Toggle angle units between DEG and RAD for trigonometric functions.

- Keyboard shortcuts:
  - Digits 0–9, operators + - * / % ^, parentheses ( )
  - . for decimal
  - Enter or = to calculate
  - Backspace to delete last character
  - Escape to clear

Notes:
- Percent (%) is treated as division by 100.
- Factorial supports non-negative integers up to 170.
- Errors (e.g., invalid expressions, division by zero) display as “Error”.

## License
MIT License

Copyright (c) 2025 Calculator App Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the “Software”), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.