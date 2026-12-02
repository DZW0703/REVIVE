<div align="center">

# REVIVE

**REVisable Inference-time Visual Event Memory for Streaming Video Understanding**

### AAAI 2027 · Main Technical Track

**Dezhen Wang · Yu Wang**

School of Computer Science and Technology, Tongji University

[Overview](#overview) · [Code release](#code-release) · [Diagnostics](#delayed-evidence-diagnostics) · [Citation](#citation)

</div>

Official code repository for **REVIVE**, accepted to the **AAAI 2027 Main Technical Track**.

> **Full code will be released soon. 😊**
>
> This initial release provides the core memory controller as a source-code preview. The complete implementation, environment setup, and evaluation scripts will follow.

## Overview

![REVIVE overview](Overall4.png)

REVIVE is a training-free memory controller for streaming video understanding with frozen multimodal models. It preserves a versioned event belief state so later evidence can revise earlier event assignments under fixed visible-token and subspace-rank budgets.

- **Provisional Event Ledger** retains recent evidence while event boundaries remain uncertain.
- **Versioned Event Subspace Memory** supports bounded move, split, merge, and reopen operations.
- **Boundary witnesses** preserve source-linked evidence near uncertain event boundaries.
- **Revision-risk allocation** directs the fixed memory budget toward unstable events.

## Code release

The current preview contains [Models/REVIVE/controller.py](Models/REVIVE/controller.py), which coordinates online memory updates, event versions, boundary witnesses, budget allocation, and chronological memory assembly.

The full release will include the supporting modules, model integrations, environment setup, and evaluation scripts.

## Delayed-evidence diagnostics

![REVIVE delayed-evidence diagnostics](line1.png)

Later corrective evidence tests whether memory can revise an early event interpretation. The diagnostics examine accuracy across boundary-correction delays and closure of the gap to an oracle with bounded look-ahead.

## Citation

If you find REVIVE useful, please cite:

~~~bibtex
@inproceedings{wang2027revive,
  title     = {REVIVE: REVisable Inference-time Visual Event Memory for Streaming Video Understanding},
  author    = {Wang, Dezhen and Wang, Yu},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027}
}
~~~

## Contact

For questions, please open an issue or contact [Dezhen Wang](mailto:dezhenwang0703@163.com).

## License

This repository is released under the [MIT License](LICENSE).
