---
title: 'S2D-NeRF: Screen and space decoupling for distractor-free novel view synthesis'

# Authors
# If you created a profile for a user (e.g. the default `admin` user), write the username (folder name) here
# and it will be replaced with their full name and linked to their profile.
authors:
  - Tongyu Yang
  - Siwei Zhou
  - Heng Guo
  - Xinpeng Liu
  - Hiroaki Santo
  - admin
  - Yasuyuki Matsushita
  - Xin Fan

# Author notes (optional)
# author_notes:
#   - 'Equal contribution'
#   - 'Equal contribution'

date: '2027-04-26T00:00:00Z'
doi: ''

# Schedule page publish date (NOT publication's date).
publishDate: '2017-01-01T00:00:00Z'

# Publication type.
# Accepts a single type but formatted as a YAML list (for Hugo requirements).
# Enter a publication type from the CSL standard.
publication_types: ['paper-conference']

# Publication name and optional abbreviated publication name.
publication: In *International Conference on Learning Representations (ICLR 2027)*
publication_short: In *ICLR 2027*

abstract: "Neural Radiance Fields (NeRFs) achieve photorealistic novel view synthesis, but assume that the scene is consistently observed across all views. In real-world captures, transient objects and the shadows they cast violate this assumption and lead to floaters and ghosting artifacts. Existing methods often identify distractors using semantic priors or heuristic rules, making the separation sensitive to segmentation quality or hand-designed assignment criteria. Instead, we find that cross-view consistency itself provides a strong cue for separating distractors, and our representation is designed to turn this cue into an effective inductive bias. We therefore propose S2D-NeRF, which models the static scene with a shared 3D field and distractors with per-image 2D fields directly defined in pixel coordinates. This asymmetric representation drives their separation during joint optimization from the first iteration. Experiments on the NeRF On-the-go, RobustNeRF, and Photo Tourism datasets show competitive or superior rendering quality without semantic priors or heuristic rules. Our code will be publicly available."


# Summary. An optional shortened abstract.
summary: We propose S2D-NeRF, screen and space decoupling for distractor-free novel view synthesis.

tags:
  - ICLR 2027
  - ICLR
  - Computer vision
  - Novel view synthesis

# Display this page in the Featured widget?
featured: true

# Custom links (uncomment lines below)
# links:
# - name: Custom Link
#   url: http://example.org

url_pdf: ''
url_code: ''
url_dataset: ''
url_poster: ''
url_project: ''
url_slides: ''
url_source: ''
url_video: ''

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
image:
  caption: '[**Yang+, ICLR2027**]()'
  focal_point: ''
  preview_only: false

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
