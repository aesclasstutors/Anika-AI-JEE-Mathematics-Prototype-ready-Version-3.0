[README.md](https://github.com/user-attachments/files/35562261/README.md)
# Anika AI JEE Mathematics Problem Intelligence Engine

**Version:** 3.0  
**Project:** Anika E Solutions  
**Language:** Python  
**Interface:** Tkinter desktop application  
**Core mathematics:** SymPy

A Windows-friendly educational prototype that analyses selected JEE-style mathematics inputs, identifies likely topics, applies supported symbolic methods, displays worked steps, highlights common exam traps, estimates difficulty, and creates practice questions.

> **Project status:** Early-stage prototype. Although the product name includes “AI”, Version 3.0 uses local rule-based topic detection and symbolic mathematics. It does **not** connect to a generative AI model or require an API key.

## Features

- Type a mathematics question into the desktop interface.
- Load a question from a plain-text `.txt` file.
- Detect selected topics using rule-based keyword and expression patterns.
- Solve supported equations, including quadratic equations.
- Differentiate supported expressions.
- Integrate supported expressions.
- Evaluate selected limits.
- Simplify, factorise, or expand supported expressions.
- Display concept notes and common errors or exam traps.
- Estimate question difficulty heuristically.
- Generate a related practice question for selected problem types.
- Build a standalone Windows executable with PyInstaller.

## Current supported input examples

Enter expressions using `x` as the main variable. Use `*` for multiplication and `^` for powers.

```text
Solve: x^2 - 5*x + 6 = 0
Differentiate: x^2*sin(x)
Integrate: 2*x
Limit: sin(x)/x as x->0
```

Other recognised mathematical functions include `sqrt(x)`, `sin(x)`, `cos(x)`, `log(x)`, and `pi`, subject to the solver's supported patterns.

## Requirements

- Windows 10 or Windows 11
- Python 3.10 or later
- Internet connection for the initial installation of Python packages (not required for normal local use after installation)

Python packages are listed in [`requirements.txt`](requirements.txt).

## Run from source

1. Download or clone this repository.
2. Open Command Prompt or PowerShell in the project folder.
3. Install the dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Start the application:

   ```bash
   python anika_ai_jee_math_v3.py
   ```

## Build the Windows `.exe`

On Windows:

1. Ensure Python is installed and available from Command Prompt.
2. Double-click `build_exe.bat`, or run it from Command Prompt.
3. Wait for PyInstaller to finish.
4. Find the executable in the `dist` folder:

   ```text
   dist/Anika_AI_JEE_Math_Intelligence_v3.exe
   ```

The first build may take a few minutes. The build process needs internet access if the required packages are not already installed.

## How to use

1. Launch the application.
2. Type a supported JEE-style question, or use the text-file import option.
3. Select the solve/analyse action in the application.
4. Review the detected topic, concept notes, symbolic working, and result.
5. Read the common-error and difficulty guidance.
6. Try the generated practice question, where available.

For best results, enter a concise mathematical instruction followed by a clearly written expression. This version is not designed to interpret every sentence in a long word problem.

## Important limitations

Version 3.0 is a prototype, not a complete JEE preparation platform. In particular:

- It does not understand arbitrary natural-language word problems.
- It does not accept photographs, scanned PDFs, or handwritten questions; text-file import is for `.txt` files.
- Topic identification is heuristic and may misclassify questions.
- Only implemented problem patterns receive symbolic worked solutions.
- It does not yet provide multiple complete derivations for every problem.
- Difficulty estimates are heuristic, not official JEE classifications.
- It does not guarantee that every result or explanation is correct.

**Always verify solutions independently**, especially before using them for teaching, assessment, or examination preparation. Do not treat this prototype as an official answer key.

## Roadmap

Planned development directions (not promises of existing functionality):

- **3.1:** Expand topic coverage with trigonometry, matrices and determinants, coordinate geometry, vectors and 3D geometry, probability, and permutations and combinations.
- **3.2:** Add question-image OCR and PDF text extraction.
- **3.3:** Build a reviewed, topic-wise JEE question bank and practice tests.
- **4.0:** Consider optional generative-AI integration, with transparent model/provider settings and symbolic verification where possible.

## Project structure

```text
Anika_AI_JEE_Math_Intelligence_v3/
├── anika_ai_jee_math_v3.py
├── requirements.txt
├── build_exe.bat
└── README.md
```

## Contributing and feedback

Suggestions, bug reports, and test cases are welcome. When reporting an issue, include:

- The exact input question.
- The result you expected.
- The result the application produced.
- Your Windows version and Python version (if running from source).

Please do not include private student information in issue reports.

## License

No open-source licence has been specified for this repository yet. Unless a licence is added by the project owner, all rights remain with the copyright holder and reuse, redistribution, or modification should not be assumed to be permitted.

---

**Anika E Solutions**  
*Building practical learning and problem-solving tools.*
