<div align="center">

# REVIVE

**REVisable Inference-time Visual Event Memory for Streaming Video Understanding**

### Accepted to AAAI 2027 · Main Technical Track

**Dezhen Wang · Yu Wang<sup>*</sup>**

School of Computer Science and Technology, Tongji University

<sup>*</sup> Corresponding author.

**All code will be available soon. 😊**

</div>

## Overview

REVIVE studies **Premature Memory Commitment** in streaming video understanding: early decisions about event boundaries and associations can become unreliable when later evidence arrives.

The method maintains a versioned, revisable event memory for frozen multimodal models. A provisional ledger retains recent evidence, event-local subspaces support bounded move, split, merge, and reopen operations, and boundary witnesses preserve source-linked evidence. Revision-risk allocation maintains fixed token and rank budgets.

![REVIVE overview](Overall4.png)

## Delayed-evidence diagnostics

Experiments on OVO-Bench and StreamingBench examine how revisable memory handles delayed corrective evidence across three multimodal backbones. The diagnostics below show accuracy across correction delays and closure of the oracle-recoverable gap.

![REVIVE delayed-evidence diagnostics](line1.png)

## Citation

~~~bibtex
@inproceedings{wang2027revive,
  title     = {{REVIVE: REVisable Inference-time Visual Event Memory for Streaming Video Understanding}},
  author    = {Wang, Dezhen and Wang, Yu},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027}
}
~~~
