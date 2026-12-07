# BodePlotter

A lightweight, browser-based tool for visualizing the frequency response of continuous-time linear systems.

## What it does

- Generates magnitude and phase Bode plots from transfer-function coefficients.
- Displays exact responses and straight-line approximations, poles, zeros and corner frequencies.
- Estimates gain and phase margins and lists detected crossover frequencies.
- Explains how to sketch the plots manually using slopes and phase transitions.
- Supports rad/s and Hz, custom frequency ranges, example systems, dark/light themes and PNG/CSV export.

## How it works

Enter the numerator and denominator coefficients in descending powers of `s`. BodePlotter factors the polynomials numerically and evaluates the response at logarithmically spaced frequencies along `s = jω`. Magnitude is expressed as `20 log10 |H(jω)|` and phase in degrees. The straight-line approximation follows the pole and zero locations. Crossover frequencies are estimated numerically within the displayed range.

Built with HTML, CSS, vanilla JavaScript and Canvas. All calculations run in the browser without a backend or API. Open `index.html` in a browser or host the repository on GitHub Pages.

Designed for educational use with real-coefficient transfer functions of degree up to six. Ill-conditioned polynomials, singularities and tangential crossovers may need independent verification. Stability margins assume unity negative feedback and do not by themselves establish closed-loop stability.
