# CuPGeo: Point-by-Point Response to Reviewers

We sincerely thank the Area Chair and all reviewers for their valuable feedback and careful consideration of our work. Below, we provide detailed responses to their comments, together with additional experimental results and methodological clarifications.

## Reviewer 1: 8DE4

### Comment 1: Independent contribution of CP

**Response:** Independent disc and cup heads lack an architectural guarantee of containment. We compared them with CP over 120 epochs on the same REFUGE split (320 training and 80 validation images). Both designs used identical segmentation and auxiliary losses, with VRA and soft-vCDR disabled. We selected checkpoints by source-validation Mean Dice. This comparison uses the first-stage CP checkpoints. The CP-only row in Table 2 includes a second 120-epoch stage.

An image counts as a containment violation if at least one predicted cup pixel lies outside the predicted disc. At a shared threshold of 0.5, the macro containment violation rate across three seeds and four target domains was **20.25% with independent heads and 0% with CP**. CP produced zero violations in all 12 seed–domain evaluations. CP constructs the disc probability as $P_D=P_C+(1-P_C)P_R$, where $P_C$ is the cup probability and $P_R$ is the residual rim probability. Since $P_D\geq P_C$ at every pixel, each cup pixel that passes the shared threshold also passes the disc threshold.

For the 120-epoch CP arm, each cell gives the number of images with a containment violation out of the number evaluated at the shared threshold of 0.5.

| Target domain | Seed 0 | Seed 1 | Seed 2 |
| --- | ---: | ---: | ---: |
| BinRushed | 0/39 | 0/39 | 0/39 |
| Magrabia | 0/19 | 0/19 | 0/19 |
| RIM-ONE DL | 0/174 | 0/174 | 0/174 |
| PAPILA | 0/84 | 0/84 | 0/84 |

### Comment 2: Definition of fixed auxiliary losses

**Response:** The fixed terms in Eq. (4) are the scale-equivariance and anatomy-field losses. Section 3.4 explicitly states that all Table 2 variants share them. The table gives each term's final weight after the shared ramp.

| Fixed term | Computation | Weight |
| --- | --- | ---: |
| Mask equivariance | Soft Dice between the scaled-view prediction and the geometrically warped original prediction, with gradients stopped through the original prediction | 0.50 |
| Field supervision | Supervision against signed distances normalized by ground-truth disc height | 0.15 |
| Field equivariance | Agreement between the scaled-view field and the warped original-view field | 0.20 |
| Field–mask consistency | Agreement between field-derived mask probabilities and segmentation probabilities in each view | 0.10 |

All four coefficients follow the same 12-epoch linear ramp, $r(e)=\min(e/12,1)$, where $e$ is the zero-based epoch within each training stage.

### Comment 3: Reproducibility of PCSDG and RETFound-Seg

**Response:** Thank you for raising this concern. We conducted reproduction experiments for both PCSDG and RETFound-Seg across three random seeds under the same REFUGE-based experimental protocol.

**PCSDG.** We followed the released implementation of PCSDG, adapting only the data-loading interface to accommodate the REFUGE source dataset while retaining its original methodological design. The performance gap between PCSDG and CuPGeo was consistently observed across all three random seeds under our evaluation protocol.

**RETFound-Seg.** The Mean Dice scores across three seeds were 0.6653, 0.6476, and 0.0795, respectively. Further examination revealed that the low-performing run exhibited a training loss plateau and zero source-validation OC Dice throughout 240 epochs. All three runs were included in Table 1 without selective exclusion.

We agree that the comparison with DSU, which shares the same backbone and decoder as CuPGeo, provides more controlled evidence of our methodological contributions. Compared with DSU, CuPGeo improves Mean Dice from 0.7395 to 0.7962 (5.67 percentage points) and reduces hard-mask vCDR MAE from 0.1349 to 0.0949 (29.7%). Thus, the effectiveness of CuPGeo is supported by the matched-backbone comparison and does not depend on the relatively weak performance of these external baselines.

## Reviewer 2: BF9C

### Comment 1: Methodological novelty

**Response:** An anatomically nested cup can still have an inaccurate vertical cup-to-disc ratio (vCDR). Vertical region allocation (VRA) adjusts the cup prediction using five ordered vertical regions. Cup-preserving composition (CP) completes the disc while preserving the cup. Soft-vCDR supervises the cup's vertical extent relative to the disc.

In Table 2, each variant starts its second 120-epoch stage from the same seed's 120-epoch CP checkpoint. CP and the auxiliary losses are shared. Two comparisons isolate the contributions of VRA and ratio supervision.

| Table 2 comparison | Held fixed | Result across four target domains |
| --- | --- | --- |
| Without VRA → full CuPGeo | Soft-vCDR loss weight of 2.00 | Cup Dice increased from **0.6898 to 0.7019** |
| Without soft-vCDR → full CuPGeo | VRA loss weight of 0.25 | Hard-mask vCDR mean absolute error (MAE) decreased from **0.1066 to 0.0949** |

Per-domain hard-mask vCDR MAE from Table 2 (mean ± sample SD over seeds 0–2).

| Target domain | Without soft-vCDR | Full CuPGeo |
| --- | ---: | ---: |
| BinRushed | 0.1359 ± 0.0106 | 0.1072 ± 0.0069 |
| Magrabia | 0.0809 ± 0.0115 | 0.0684 ± 0.0073 |
| RIM-ONE DL | 0.0868 ± 0.0030 | 0.0816 ± 0.0017 |
| PAPILA | 0.1230 ± 0.0052 | 0.1224 ± 0.0203 |

### Comment 2: Definition and implementation of auxiliary losses

**Response:** Equation (4) includes mask equivariance, field supervision, field equivariance, and field–mask consistency, weighted 0.50, 0.15, 0.20, and 0.10, respectively. All Table 2 variants share these terms and their 12-epoch linear ramp. [Definitions and implementation details in Reviewer 1, Comment 2](#comment-2-definition-of-fixed-auxiliary-losses)

### Comment 3: Reliability of evaluation on small target domains

**Response:** We used a paired image-level bootstrap to estimate 95% intervals for CuPGeo's Mean Dice gains over DSU. For each image, we averaged each method's Mean Dice across three seeds, then resampled the paired scores 50,000 times within each domain. The percentile intervals quantify test-image sampling uncertainty for the evaluated checkpoints.

| Target domain | Images | Mean Dice gain over DSU (percentage points) | 95% interval (percentage points) |
| --- | ---: | ---: | ---: |
| BinRushed | 39 | +4.54 | 2.83 to 6.67 |
| Magrabia | 19 | +1.43 | 0.73 to 2.28 |

The gain also appears when both small domains are excluded. Giving equal weight to RIM-ONE DL (174 images) and PAPILA (84 images), macro Mean Dice increased from **0.6600 with DSU to 0.7435 with CuPGeo**, and hard-mask vCDR MAE decreased from **0.1518 to 0.1020**.

### Comment 4: Validity of moment-based vCDR estimation for irregular shapes

**Response:** Section 2.3 uses the moment ratio as a differentiable training proxy for vCDR. At inference, we compute vCDR from the vertical spans of the thresholded cup and disc masks. To assess the proxy on irregular shapes, we measured how far the cup and disc in each of 316 reference mask pairs deviated from their moment-matched ellipses. We ranked the pairs within each domain by the larger deviation. The macro MAE between moment-based and span-based reference vCDR was **0.0078** for the 80 pairs in the highest within-domain quartile and **0.0049** for the remaining 236.

On those same 80 images, with CP and VRA fixed, adding soft-vCDR supervision reduced the model's **hard-mask vCDR MAE from 0.0969 to 0.0919**. Error decreased in three domains. In PAPILA it changed from 0.1355 to 0.1360.

<details>
<summary>Evaluated checkpoint identifiers for the comparisons above</summary>

Each entry gives the first 12 hexadecimal digits of the checkpoint SHA-256 recorded at evaluation.

| Model used in the comparison | Seed 0 | Seed 1 | Seed 2 |
| --- | --- | --- | --- |
| Independent heads, 120 epochs | `6231f582032a` | `296226210b6b` | `561ceb9858d3` |
| CP, 120 epochs | `adf71d42bb66` | `0ace6020702e` | `d4d92baddc1b` |
| Table 2 CP only, 120 + 120 epochs | `a904184a7e3c` | `54d9b34dc842` | `bb188deb72d9` |
| Table 2 without VRA | `127de4f8a945` | `ccc40e7d4810` | `f259a098923d` |
| Table 2 without soft-vCDR | `3eeda8951364` | `85054d64c3fa` | `e12fedd6b8a2` |
| Full CuPGeo | `52458eb2a923` | `d05b0c716e41` | `943a652e2f22` |
| DSU | `4dbf62257671` | `f033a448a772` | `4d01d2bbc4de` |
| PCSDG | `f3dd51911bdb` | `d03d326c145b` | `db0bf071cae5` |
| RETFound-Seg | `dcdc6d92b695` | `3885cab8a44c` | `af26fbb87fed` |

</details>
