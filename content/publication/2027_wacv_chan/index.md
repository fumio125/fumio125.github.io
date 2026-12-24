---
title: 'PartAlign: Motion-consistent facial part transfer in videos via alignment-aware diffusion'

# Authors
# If you created a profile for a user (e.g. the default `admin` user), write the username (folder name) here
# and it will be replaced with their full name and linked to their profile.
authors:
  - Weng Ian Chan
  - Yuantian Huang
  - Xingchao Yang
  - admin
  - Takafumi Taketomi

# Author notes (optional)
# author_notes:
#   - 'Equal contribution'
#   - 'Equal contribution'

date: '2027-01-04T00:00:00Z'
doi: ''

# Schedule page publish date (NOT publication's date).
publishDate: '2017-01-01T00:00:00Z'

# Publication type.
# Accepts a single type but formatted as a YAML list (for Hugo requirements).
# Enter a publication type from the CSL standard.
publication_types: ['paper-conference']

# Publication name and optional abbreviated publication name.
publication: In *IEEE/CVF Winter Conference on Applications of Computer Vision (WACV 2027)*
publication_short: In *WACV 2027*

abstract: "Facial part transfer in videos aims to replace specific components, such as the eyes, eyebrows, nose, or mouth, while preserving the target identity, motion, expression, and non-edited regions. Unlike full-face swapping or image-based part transfer, this task requires the transferred appearance to follow non-rigid facial dynamics, integrate naturally with the surrounding face, and remain temporally coherent. We propose PartAlign, a training-free, reference-guided framework for video facial part transfer built on Diffusion Autoencoders (DiffAE). PartAlign performs semantic feature blending in the DiffAE encoder and uses landmark-guided thin-plate spline (TPS) alignment to adapt reference features to the target motion. To recover fine-grained reference details not captured by semantic features alone, we construct a reference-conditioned proxy and spatially blend its stochastic residual into the edited region, followed by final-step per-frame residual refinement. To maintain coherence over time, we further incorporate regional flow-guided temporal attention across frames. We also introduce a benchmark and evaluation protocol for video facial part transfer. Experiments show that PartAlign achieves a strong balance of reference fidelity, target-motion preservation, locality, and video quality, producing visually coherent facial-part edits across diverse video conditions."


# Summary. An optional shortened abstract.
summary: We propose PartAlign, motion-consistent facial part transfer in videos via alignment-aware diffusion.

tags:
  - WACV 2027
  - WACV
  - Computer vision
  - Diffusion models

# Display this page in the Featured widget?
featured: false

# Custom links (uncomment lines below)
# links:
# - name: Custom Link
#   url: http://example.org

url_pdf: 'https://openaccess.thecvf.com/content/WACV2027/html/Chan_PartAlign_Motion-Consistent_Facial_Part_Transfer_in_Videos_via_Alignment-Aware_Diffusion_WACV_2027_paper.html'
url_code: ''
url_dataset: ''
url_poster: ''
url_project: 'https://moegi161.github.io/partalign-project/'
url_slides: ''
url_source: ''
url_video: ''

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
# image:
#   caption: ''
#   focal_point: ''
#   preview_only: false

# Associated Projects (optional).
#   Associate this publication with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `internal-project` references `content/project/internal-project/index.md`.
#   Otherwise, set `projects: []`.
projects: []

# Slides (optional).
#   Associate this publication with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides: "example"` references `content/slides/example/index.md`.
#   Otherwise, set `slides: ""`.
# slides: example
---

<!-- {{% callout note %}}
Click the _Cite_ button above to demo the feature to enable visitors to import publication metadata into their reference management software.
{{% /callout %}}

{{% callout note %}}
Create your slides in Markdown - click the _Slides_ button to check out the example.
{{% /callout %}}

Add the publication's **full text** or **supplementary notes** here. You can use rich formatting such as including [code, math, and images](https://docs.hugoblox.com/content/writing-markdown-latex/). -->
