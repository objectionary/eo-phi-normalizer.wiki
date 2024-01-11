
## 28.12.2023 [joint]

### Terms
1. `VTX` - "vertex" (see [grammar](https://github.com/objectionary/eo/blob/63cb73cf2ddb9685d3b654fe1df9d12fec062efc/eo-parser/src/main/antlr4/org/eolang/parser/Phi.g4#L133C1-L133C1))
  - rename `VTX` to `VERTEX` (https://github.com/objectionary/eo/pull/2768)
3. `n` - "normal form" (see [paper](https://github.com/yegor256/phi-paper/blob/fcbebe4a9e442170966c82dc0925130e9c90548c/main.pdf))
  ![image](https://github.com/objectionary/normalizer/assets/48378098/2e2e5df3-21b4-4661-be78-2ec4ddb32b22)

### Rules
- Yegor provides examples for rho, nu (v?) (https://github.com/yegor256/phi-paper/issues/1)
- Yegor adds dot notation in R8 (https://github.com/yegor256/phi-paper/issues/2)
- Improve pattern-matching in rules (https://github.com/yegor256/phi-paper/issues/2)

### Normalizer
- Add mode 1 - apply pre-defined rules (https://github.com/objectionary/normalizer/issues/12)
- Add mode 2 - apply user-defined rules (https://github.com/objectionary/normalizer/issues/12)
  - Develop a language for rules (https://github.com/objectionary/normalizer/issues/11)
  - Develop a format for rules description (YAML?) (https://github.com/objectionary/normalizer/issues/11)

### GH Actions
- Yegor provides a repro of suggested integration tests workflow (https://github.com/objectionary/normalizer/issues/3)
