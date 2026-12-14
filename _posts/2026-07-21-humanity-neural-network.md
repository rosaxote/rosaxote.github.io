---
layout: post
title: Humanity as a Neural Network
published: true
category: main
---

{{ page.title }}
================

<p class="meta">7.21.26 - Los Angeles</p>


It somewhat appears that humanity is a constantly growing neural network, constantly adding new layers and training against the premise "did we survive and thrive?"

Sometimes it even 'forgets' and destroys evidence of its past, in order to move forward.

I'll explore this in a couple ways: first, with a quantitative view of humanity and how it compares with AI models, and second, with a qualitative look at how civilizations have revitalized themselves throughout history (related to the concept of context rot).

### Humanity's Growth

![crowd of people](/images/crowd2.jpg)

There are about 8.3 billion people on Earth today, with about 117 billion estimated to ever have been born. 

Here's a table of some key points in humanity's development, and the cumulative born at each stage:<sup>1</sup>

<table style="border-collapse: collapse; width: 100%; margin-bottom: 40px;">
  <thead>
    <tr>
      <th style="border: 1px solid #ccc; padding: 8px; text-align: left; font-weight: bold; width: 20%;">Date</th>
      <th style="border: 1px solid #ccc; padding: 8px; text-align: left; font-weight: bold; width: 40%;">Development</th>
      <th style="border: 1px solid #ccc; padding: 8px; text-align: left; font-weight: bold;">Population</th>
      <th style="border: 1px solid #ccc; padding: 8px; text-align: left; font-weight: bold;">Cumulative born</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;">3000 BC</td>
      <td style="border: 1px solid #ccc; padding: 8px;">Writing</td>
      <td style="border: 1px solid #ccc; padding: 8px;">14 million</td>
      <td style="border: 1px solid #ccc; padding: 8px;">18 billion</td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;">1 AD</td>
      <td style="border: 1px solid #ccc; padding: 8px;">City-states</td>
      <td style="border: 1px solid #ccc; padding: 8px;">300 million</td>
      <td style="border: 1px solid #ccc; padding: 8px;">55 billion</td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;">1650 AD</td>
      <td style="border: 1px solid #ccc; padding: 8px;">Scientific revolution</td>
      <td style="border: 1px solid #ccc; padding: 8px;">500 million</td>
      <td style="border: 1px solid #ccc; padding: 8px;">94 billion</td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;">1950 AD</td>
      <td style="border: 1px solid #ccc; padding: 8px;">Modern age (transit, comms, medicine, agriculture)</td>
      <td style="border: 1px solid #ccc; padding: 8px;">2.5 billion</td>
      <td style="border: 1px solid #ccc; padding: 8px;">108 billion</td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;">1970 AD</td>
      <td style="border: 1px solid #ccc; padding: 8px;">Computing</td>
      <td style="border: 1px solid #ccc; padding: 8px;">3.7 billion</td>
      <td style="border: 1px solid #ccc; padding: 8px;">111 billion</td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;">2026 AD</td>
      <td style="border: 1px solid #ccc; padding: 8px;">Artificial intelligence</td>
      <td style="border: 1px solid #ccc; padding: 8px;">8.3 billion</td>
      <td style="border: 1px solid #ccc; padding: 8px;">117 billion</td>
    </tr>
  </tbody>
</table>

Humanity seems to approximate a neural network due to its ability to pass forward information (forward propagation). In the early days, we did this through language, drawings, and oral traditions. Later, we invented writing, and this allowed us to transmit more information, with more detail, than ever before. Eventually, we invented the printing press, photography, telegraph/radio, videography, computing, the Internet, etc. all of which enabled us to share and propagate copious amounts of information.

Now, obviously, only a fraction of humanity was literate at any time prior to the modern age. But nonetheless, a lot of us now have access to the knowledge of many past generations, with high fidelity. And we pass on our experiences and thoughts to those around us, our organizations and communities, and future generations. 

The net effect of this is our present network size is effectively approximately 100 billion (as that's when we started our documentation ~3000 BC). Crucially, this network mostly passes on only the best, most helpful, most enlightening information over time. Some things do get forgotten -- whether intentionally or not -- and sometimes resurface as needed. And with each size increase, new capabilities seem to emerge.

How does this compare with neural networks?

### Size of Models

![neural network](/images/neuralnetwork1.png)

The size of AI models is often described by number of parameters -- e.g. the number of internal variables generated during training (also called model weights). Let's look at the size of key models over time and their capabilities.<sup>2</sup>

<table style="border-collapse: collapse; width: 100%; margin-bottom: 40px;">
  <thead>
    <tr>
      <th style="border: 1px solid #ccc; padding: 8px; text-align: left; font-weight: bold; width: 20%;">Model</th>
      <th style="border: 1px solid #ccc; padding: 8px; text-align: left; font-weight: bold; width: 15%;">Year</th>
      <th style="border: 1px solid #ccc; padding: 8px; text-align: left; font-weight: bold;">Development</th>
      <th style="border: 1px solid #ccc; padding: 8px; text-align: left; font-weight: bold;">Parameters (approx.)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;">LeNet-5</td>
      <td style="border: 1px solid #ccc; padding: 8px;">1998</td>
      <td style="border: 1px solid #ccc; padding: 8px;">Can read digits</td>
      <td style="border: 1px solid #ccc; padding: 8px;">60,000</td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;">AlexNet</td>
      <td style="border: 1px solid #ccc; padding: 8px;">2012</td>
      <td style="border: 1px solid #ccc; padding: 8px;">Can differentiate images (won ImageNet)</td>
      <td style="border: 1px solid #ccc; padding: 8px;">60 million</td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;">ResNet</td>
      <td style="border: 1px solid #ccc; padding: 8px;">2015</td>
      <td style="border: 1px solid #ccc; padding: 8px;">Better than humans on ImageNet</td>
      <td style="border: 1px solid #ccc; padding: 8px;">25-60 million</td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;">Bert</td>
      <td style="border: 1px solid #ccc; padding: 8px;">2018</td>
      <td style="border: 1px solid #ccc; padding: 8px;">Gains reading comprehension</td>
      <td style="border: 1px solid #ccc; padding: 8px;">110-340 million</td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;">GPT-2</td>
      <td style="border: 1px solid #ccc; padding: 8px;">2019</td>
      <td style="border: 1px solid #ccc; padding: 8px;">Better than before but unwieldy to set up</td>
      <td style="border: 1px solid #ccc; padding: 8px;">1.5 billion</td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;">GPT-3</td>
      <td style="border: 1px solid #ccc; padding: 8px;">2020</td>
      <td style="border: 1px solid #ccc; padding: 8px;">Breakthrough chat performance - handles human prompts with ease</td>
      <td style="border: 1px solid #ccc; padding: 8px;">175 billion</td>
    </tr>
    <tr>
      <td style="border: 1px solid #ccc; padding: 8px;">GPT-4</td>
      <td style="border: 1px solid #ccc; padding: 8px;">2023</td>
      <td style="border: 1px solid #ccc; padding: 8px;">Multi-step logical reasoning, multi-modality</td>
      <td style="border: 1px solid #ccc; padding: 8px;">undisclosed but est. 1.8 trillion</td>
    </tr>
  </tbody>
</table>

Now, of course, size isn't everything, and models like Meta's Llama and DeepSeek show you can retain high performance with fewer parameters (via more/better training data, better architecture, etc.). But, on the whole (and perhaps up to a point), increasing size does unlock more capabilities. 

### 100 billion

If individual humans are a proxy for parameters -- with their distillation and weighting of information -- you could say that roughly, ~100 billion is the threshold for achieving breakthrough performance. That is, at this point you are able to achieve far more than you could at even 50 billion.

This seems like an inflection point for hockey stick growth, and a phase change in terms of capability.<sup>3</sup>

*Related topic: [context-rot](https://rosaxote.github.io/main/2026/08/04/context-rot.html).*


<hr>

<sup>1</sup><small> These numbers are derived from Population Reference Bureau's (PRB) methodology, which accounts for high prehistoric infant mortality rates and improved survival and longevity in modern times. </small>

<sup>2</sup><small> There were many key models besides these and of course various model architecture improvements besides parameter number, but using parameters to illustrate the scale factor. </small>

<sup>3</sup><small> Other things that number roughly 100 billion: number of neurons in our brains (~86 billion); number of stars in the Milky Way (100-400 billion). </small>
