# AI & Arts — Learning Portfolio

**Ting-Yu Tsai (蔡定宇) · Electrical Engineering and Computer Science**

A collection of my coursework exploring AI-generated art, neural style transfer, and how creative thinking can be applied to an engineering research problem. Rather than simply generating images, I experimented with how models respond to different inputs, evaluated their limitations, and questioned assumptions about what makes data useful.

## 1. Text-to-image experiments

I explored two original concepts using ChatGPT image generation. I also tested image-to-image character replacement using LoraAI / Grok Imagine.

### Ronin in a Western desert

Combining Japanese chanbara and Western cinema, I refined the prompt from a general description to more specific visual references, such as *sumi-e* and frontier art.

| Initial output | Style exploration | Refined composition |
| :---: | :---: | :---: |
| ![First ronin experiment](artwork/text-to-image/ronin-01.png) | ![Second ronin experiment](artwork/text-to-image/ronin-02.png) | ![Refined ronin experiment](artwork/text-to-image/ronin-03.png) |

### Rogue AI — psychological horror

The initial results were too humanoid. I iteratively prompted for less recognizable silhouettes and chaotic structures built from tangled wires and pipes. The final result was closer to the intended atmosphere, although some figure-like features remained.

| Initial output | Refined structure | Later iteration |
| :---: | :---: | :---: |
| ![Initial rogue AI](artwork/text-to-image/rogue-ai-01.png) | ![Second rogue AI](artwork/text-to-image/rogue-ai-02.png) | ![Later rogue AI](artwork/text-to-image/rogue-ai-03.png) |

**What I learned:** Effective prompting is not about using more words. It is about specifying the subject, scene, composition and artistic style, then revising based on what the model actually produces.

In my experiments, ChatGPT was useful for directing original scenes, while LoraAI / Grok Imagine was useful for image-to-image replacement but sometimes failed to preserve character-specific details. This is an observation from my own experiments, not a general benchmark of the tools.

[Read the text-to-image report](reports/text-to-image-experiments.pdf)

## 2. Neural style transfer (NST)

I used a PyTorch implementation of Johnson et al.'s fast feed-forward neural style transfer to explore how the same content changes under different pretrained style models.

| Candy | Mosaic |
| :---: | :---: |
| ![Candy style output](artwork/neural-style-transfer/candy.png) | ![Mosaic style output](artwork/neural-style-transfer/mosaic.png) |

| Custom style (edtaonisl_9e5_33k) | Starry v3 |
| :---: | :---: |
| <img src="artwork/neural-style-transfer/edtaonisl.png" alt="Custom style output" width="260"> | <img src="artwork/neural-style-transfer/starry-v3.png" alt="Starry v3 output" width="260"> |

**Workflow:** Content image → pretrained image transformation network → stylized output.

- Used Jupyter Notebook, PyTorch, pretrained style weights and the upstream stylization script.
- Compared artistic texture, color and preservation of the original composition.
- Observed that the model can preserve recognizable content while changing its visual style.
- Learned the limitation of the classic Johnson-style approach: each pretrained model generally represents one style.

The feed-forward models and implementation came from the [upstream PyTorch repository](https://github.com/gordicaleksa/pytorch-neural-style-transfer-johnson); I used them to conduct experiments, rather than training the style networks myself.

[Read the neural style transfer report](reports/neural-style-transfer.pdf)

## 3. Final project — Turning “unusable” nail images into a condition signal

### From creative thinking to biomedical image processing

In my undergraduate research on smartphone nail-image anemia prediction, images containing polish, obstruction or pathology were often excluded. I asked a different question: **could some of these discarded images contain useful information?**

Inspired by combinational and exploratory creativity, I proposed a condition-aware model that could recognize visual interference alongside medical prediction. The available obstruction and pathology samples were too limited, so I narrowed the implementation to nail polish detection as a first proof of concept.

### Implementation

1. Inspect and organize usable and excluded nail images.
2. Use polygon annotations from AnyLabeling to generate nail-only crops.
3. Construct polish/no-polish labels and split by original-image group to reduce leakage.
4. Fine-tune a pretrained ResNet18 (later convolutional block and final classification layer).
5. Evaluate class-specific recall and the confusion matrix, not just accuracy.

| Dataset and model | Details |
| --- | --- |
| Nail-only crops | 3,910 (3,508 no-polish; 402 polish) |
| Training / validation / test | 2,722 / 593 / 595 crops (full-distribution experiment) |
| Model | Pretrained ResNet18, binary classifier |
| Tools | Python, PyTorch, AnyLabeling |

### Results

| Metric | Balanced test (presentation) | Full-distribution test (final report) |
| --- | ---: | ---: |
| Test crops | 122 | 595 |
| Accuracy | 90.2% | 98.7% |
| No-polish recall | 0.98 | 1.00 (rounded) |
| Polish recall | 0.82 | 0.90 |
| Macro F1 | 0.90 | 0.96 |

<img src="figures/full-distribution-training.png" alt="Training and validation accuracy of the full-distribution nail polish classifier" width="630">

Full-distribution test confusion matrix (rows: actual; columns: predicted):

| Actual class | Predicted no-polish | Predicted polish |
| --- | ---: | ---: |
| No-polish | 531 | 2 |
| Polish | 6 | 56 |

The two evaluations are reported separately because their class distributions differ. The high full-distribution accuracy should not be interpreted as proof of strong performance for every condition.

**What I learned:** Data cleaning is not always just about removing difficult samples. Understanding why an image is unreliable can help inform a future model's design.

This is a polish/no-polish classifier, not a completed anemia predictor or a clinically validated system. Future work would investigate a multi-task model and test whether condition awareness actually improves anemia prediction robustness.

[Project proposal](reports/final-project-proposal.pdf) · [Final report](reports/final-project-report.pdf) · [Presentation](reports/final-project-presentation.pdf) · [Balanced-test figure](figures/balanced-test-results.png)

## 4. What I learned from AI & Arts

The course changed how I think about creativity, not just how I use AI tools.

| Concept or example | My takeaway |
| --- | --- |
| Margaret Boden's creativity framework | Combining familiar ideas, exploring a possibility space and changing its rules are different ways to be creative. |
| AlphaGo — Move 37 | An unexpected result should not automatically be dismissed; it may reveal a possibility we have overlooked. |
| *Searching for Sugar Man* | Creative value also depends on reception, context and discovery. |
| Tracing ideas to their origins | Understand how an idea developed and what problem it addresses, rather than only accepting its final form. |

These ideas also relate to my engineering work: creativity can mean questioning a standard assumption, exploring an overlooked part of a dataset, and refining an idea through evidence.

[Read my course reflection](reports/course-reflection.pdf)

## Repository notes

- The artwork above consists of outputs from my coursework, not newly generated portfolio images.
- The reports are public-facing copies of my original coursework. Student ID, private research links, research photographs and dataset screenshots, and third-party character images have been omitted where applicable. One course-only illustration page was also omitted.
- This is a documentation and results portfolio. The original notebooks, training code, model weights and underlying research dataset were not supplied and are not included.
- Artwork, pretrained models, source images and third-party materials may be subject to separate rights; inclusion in this portfolio does not grant reuse rights.

## References

- Johnson, Alahi & Fei-Fei (2016). *Perceptual Losses for Real-Time Style Transfer and Super-Resolution.*
- Gatys, Ecker & Bethge (2016). *Image Style Transfer Using Convolutional Neural Networks.*
- He et al. (2016). [Deep Residual Learning for Image Recognition](https://doi.org/10.1109/CVPR.2016.90).
- Mannino et al. (2018). [Smartphone app for non-invasive detection of anemia using only patient-sourced photos](https://doi.org/10.1038/s41467-018-07262-2).
- Additional references appear in the individual reports.
