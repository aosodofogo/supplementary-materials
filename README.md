# Anonymous Supplementary Materials

This repository contains anonymous supplementary materials for a research submission.

---

# Contents

- Details of EBBA+ and NTE
- Additional ROC Curves
- Effect of Clean Data Size
- UAP Quantity Settings
- Threshold Sensitivity
- Analysis of CAM Methods
- Further Understanding of the Proposed Method
- Discussion on Limitations
- Supplementary PDF

---
# Preliminary Definitions

## Backdoor Attacks

Backdoor attacks are commonly implemented through data poisoning, where attackers inject predefined trigger patterns into a small portion of training samples and modify their labels to attacker-specified target classes.

The poisoned sample can be represented as:

$$
\tilde{x} = (1 - m) \odot x + m \odot t
$$

where \(m\) denotes the trigger mask and \(t\) denotes the trigger pattern.

After training on poisoned and clean samples simultaneously, the resulting model behaves normally on clean inputs while producing attacker-specified predictions for trigger-embedded inputs.

---

## Targeted Universal Adversarial Perturbations

Universal adversarial perturbations (UAPs) are image-independent perturbations capable of changing model predictions for most inputs.

The targeted UAP objective can be formulated as:

$$
f_\phi(x + \delta) = y_t,
\quad
\text{for most } x \sim \mathcal{X},
\quad
\text{s.t. }
\|\delta\|_p \leq \epsilon
$$

where \(y_t\) denotes the target class.

In this work, we optimize class-targeted UAPs and denote them as \( \text{UAP}_k \), which aims to drive samples toward class \(k\).

---
# Details of EBBA+ and NTE

The core idea of EBBA+ is that applying image corruption (e.g., noise or blur) to poisoned inputs can increase the model confidence toward their original clean labels.

For an input sample \(x\), a corrupted sample is generated as:

$$
x^{(c)} = \text{corruption}(x)
$$

The model outputs the corresponding probability distributions:

$$
S(x) = [s_1, s_2, \ldots, s_n]
$$

$$
S(x^{(c)}) = [s_1^{(c)}, s_2^{(c)}, \ldots, s_n^{(c)}]
$$

The Normalized Transfer Energy (NTE) is defined as:

$$
\text{NTE}_k^{(c)} =
\frac{e^{s_k^{(c)}}}{e^{s_k}} - 1
$$

The recovered clean label is obtained by:

$$
\hat{k} =
\arg\max_k \text{NTE}_k^{(c)}
$$

Although EBBA+ can provide effective backdoor correction, it requires a large number of corruption operations and repeated model inference.  
Specifically, EBBA+ employs up to 80 corruption configurations, leading to substantial computational overhead.

---

# Additional ROC Curves

We further provide ROC curves under representative attacks on CIFAR-10.

The proposed method consistently achieves curves closer to the upper-left corner compared with existing input-level defenses.

<table>
<tr>
<td align="center">
<img src="figures/auroc_badnet.png" width="250px"><br>
(a) BadNet Attack
</td>

<td align="center">
<img src="figures/auroc_blend.png" width="250px"><br>
(b) Blend Attack
</td>

<td align="center">
<img src="figures/auroc_trojan.png" width="250px"><br>
(c) Trojan Attack
</td>
</tr>
</table>

---

# Effect of Clean Data Size

We further analyze the influence of different clean data sizes.

The results show that the proposed method remains stable under limited clean data conditions.

| Data Size | Defense | BadNet |
|---|---|---|
| 200 | STRIP | 92.2 |
| 200 | SCALE-UP | 96.2 |
| 200 | Ours | 99.8 |
| 1000 | STRIP | 92.4 |
| 1000 | SCALE-UP | 96.2 |
| 1000 | Ours | 99.9 |
| 2000 | STRIP | 93.5 |
| 2000 | SCALE-UP | 96.2 |
| 2000 | Ours | 99.9 |

---

# UAP Quantity Settings

In our method, UAPs are generated for each class in the dataset by default. 
To study the impact of UAP quantity, we gradually reduce the number of UAPs used for detection.
Experiments are conducted on CIFAR-10 and GTSRB datasets under three representative backdoor attacks.
We initialize the number of UAPs to match the number of classes in the dataset and progressively reduce it. 
The detection performance is evaluated using AUROC and F1 score. The experimental results on the GTSRB dataset are presented below.
<table>
<tr>
<td align="center">
<img src="figures/gtrsb_badnet.png" width="250px"><br>
(a) BadNet Attack
</td>

<td align="center">
<img src="figures/gtrsb_blend.png" width="250px"><br>
(b) Blend Attack
</td>

<td align="center">
<img src="figures/gtrsb_trojan.png" width="250px"><br>
(c) Trojan Attack
</td>
</tr>
</table>

---

# Threshold Sensitivity

To evaluate the impact of threshold $T$, we conduct experiments on the CIFAR-10 dataset under three representative backdoor attacks.
The threshold $T$ is varied from 0.5 to 0.9. 
For each setting, we compute the F1 score to analyze the effect of threshold selection on detection performance.

---

# Analysis of CAM Methods

We further analyze the impact of different CAM-based localization methods on backdoor correction.

The experiments include CAM, GradCAM, GradCAM++, SmoothGradCAM++, XGradCAM, and LayerCAM.

The results show that most CAM variants achieve comparable correction performance, while the original CAM produces relatively weaker localization results.

| CAM Method | BadNet Attack | Dynamic Attack |
|---|---|---|
| CAM | 85.2 | 79.3 |
| GradCAM | 91.4 | 88.7 |
| GradCAM++ | 92.1 | 89.3 |
| SmoothGradCAM++ | 93.8 | 90.5 |
| XGradCAM | 90.7 | 87.2 |
| LayerCAM | 94.2 | 91.8 |

<!-- <img src="figures/Different_CAM.png" width="85%"> -->

We further compare the inference efficiency of different CAM methods.

<img src="figures/cam_inference_time.png" width="60%">

The results indicate that more advanced CAM variants introduce additional computational overhead, while GradCAM achieves a favorable balance between efficiency and correction performance.

---

# Further Understanding of the Proposed Method

## Visualization of UAP-based Detection

We apply t-SNE visualization to analyze feature distributions before and after applying UAP perturbations.

The results show that clean samples exhibit larger feature shifts after applying UAPs, while poisoned samples remain relatively stable.

<img src="figures/Tsne.png" width="70%">

---

## Effect of Different Image Corruption Methods

We further visualize the effects of different image corruption strategies.

These methods include noise, salt-and-pepper, speckle, blur, invert, low contrast, and clipping.

| Corruption Method | BadNet Attack | Dynamic Attack |
|---|---|---|
| Add Noise | 89.5 | 83.2 |
| Salt and Pepper | 91.7 | 86.4 |
| Speckle | 90.3 | 85.9 |
| Blur | 88.1 | 82.7 |
| Invert | 87.2 | 80.5 |
| Low Contrast | 85.9 | 78.8 |
| Clip | 86.7 | 79.4 |

<img src="figures/Different_Noise.png" width="85%">

The results show that localized corruption effectively weakens trigger features while preserving most semantic regions.

---

## Visualization of CAM-based Localization Methods

We compare different CAM-based localization methods under BadNet and Dynamic attacks.

<img src="figures/Different_CAM.png" width="85%">

Under the BadNet attack, all CAM variants consistently focus on trigger regions.

Under the Dynamic attack, CAM-based methods still highlight trigger-responsive regions, demonstrating robustness under different trigger types.

---

## Logits Distribution Analysis

We further analyze logits distributions after applying different corruption operations.

The results show that corruption suppresses the target-class logits while increasing the confidence of the original clean label.

---

### BadNet Attack

<table>
<tr>
<td align="center">
<img src="figures/badnet_original_logit.png" width="220px"><br>
(a) Original Logits
</td>

<td align="center">
<img src="figures/badnet_lowcontrast_logit.png" width="220px"><br>
(b) Low-Contrast Corruption
</td>
</tr>

<tr>
<td align="center">
<img src="figures/badnet_blur_logit.png" width="220px"><br>
(c) Blur Corruption
</td>

<td align="center">
<img src="figures/badnet_saltnoise_logit.png" width="220px"><br>
(d) Salt-and-Pepper Noise
</td>
</tr>
</table>

Under the BadNet attack, different corruption strategies consistently suppress the target-class confidence while increasing the logits corresponding to the original clean label.

---

### Dynamic Attack

<table>
<tr>
<td align="center">
<img src="figures/dynamic_original_logit.png" width="220px"><br>
(a) Original Logits
</td>

<td align="center">
<img src="figures/dynamic_lowcontrast_logit.png" width="220px"><br>
(b) Low-Contrast Corruption
</td>
</tr>

<tr>
<td align="center">
<img src="figures/dynamic_blur_logit.png" width="220px"><br>
(c) Blur Corruption
</td>

<td align="center">
<img src="figures/dynamic_saltnoise_logit.png" width="220px"><br>
(d) Salt-and-Pepper Noise
</td>
</tr>
</table>

Under the Dynamic attack, localized corruption still weakens trigger-dominated predictions and partially restores clean-label confidence.

---

# Discussion on Limitations

## Stealthy and Distributed Triggers

The proposed method mainly relies on observable response differences induced by trigger patterns.

For highly stealthy triggers, such as distributed or weakly coupled trigger patterns, the separability between clean and poisoned samples may degrade.

Future work may explore feature-space probing strategies to improve robustness under such scenarios.

---

## Dependence on Model Access

The proposed method relies on gradient information to construct universal adversarial perturbations and localization maps.

Extending the method to restricted black-box settings remains an important future direction.

---

## Scalability

The detection process requires applying multiple perturbations corresponding to different classes.

As the number of classes increases, the inference cost grows approximately linearly.

Improving scalability under large-scale classification settings remains future work.

---

# Supplementary PDF

A PDF version of the supplementary material is also available:

[supplementary.pdf](supplementary.pdf)