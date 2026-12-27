# PatternIQ™ Core Specification

PatternIQ™ is a deterministic, explainable framework for recognizing, classifying and solving math problems by their structure. It is maintained by [MathCelebrity](https://www.mathcelebrity.com).

## Read the specification

- [Core Specification v1.0](https://mathcelebrity.github.io/patterniq/spec/v1.0/)
- [Certification Policy](https://mathcelebrity.github.io/patterniq/spec/v1.0/certification.html)
- [Governance and Contribution Policy](https://mathcelebrity.github.io/patterniq/spec/v1.0/governance.html)
- [Change log](spec/v1.0/CHANGELOG.md)
- [White paper](https://www.mathcelebrity.com/research/patterniq-white-paper.php)

## How it works

1. **Trigger identification:** find the words, symbols or structure that signal a pattern.
2. **Pattern recognition:** classify the problem into a defined pattern.
3. **Strategy execution:** apply the standard strategy for that pattern.

Example, from the specification:

| Field | Value |
|---|---|
| Pattern code | `NUM-ABS-01` |
| Pattern name | Absolute Difference |
| Trigger signals | Words such as "absolute" and "difference"; two numerical values |
| Standard strategy | Subtract the two values and take the absolute value of the result |

## Test results

MathCelebrity publishes its own automated tests of PatternIQ™ rules in [math-verification](https://github.com/mathcelebrity/math-verification).

## Use and citation

The specification text is public for reference and citation. Implementing it in software or curriculum may require licensing; see the [governance policy](https://mathcelebrity.github.io/patterniq/spec/v1.0/governance.html).

Cite as: PatternIQ™ Core Specification v1.0, MathCelebrity, Inc. (2025)

© MathCelebrity®. PatternIQ™ is a trademark of MathCelebrity®.
