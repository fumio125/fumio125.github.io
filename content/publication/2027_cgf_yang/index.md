---
title: 'GaussianPlant: Structure-aligned Gaussian splatting for 3D reconstruction of plants'
draft: true  # 正式採録が確定するまで非表示

# Authors
# If you created a profile for a user (e.g. the default `admin` user), write the username (folder name) here
# and it will be replaced with their full name and linked to their profile.
authors:
  - Yang Yang
  - Risa Shinoda
  - Hiroaki Santo
  - admin

# Author notes (optional)
# author_notes:
#   - 'Equal contribution'
#   - 'Equal contribution'

date: '2027-05-10T00:00:00Z'
doi: ''

# Schedule page publish date (NOT publication's date).
publishDate: '2017-01-01T00:00:00Z'

# Publication type.
# Accepts a single type but formatted as a YAML list (for Hugo requirements).
# c.
publication_types: ['article-journal']

# Publication name and optional abbreviated publication name.
publication: "*Computer Graphics Forum* (Proc. Eurographics 2027)"
publication_short: 

abstract: "We present a method to jointly recover the appearance and internal structure of botanical plants from multi-view images using 3D Gaussian Splatting (3DGS). While 3DGS robustly reconstructs scene appearance for novel-view synthesis, it lacks the structural representations underlying the appearance (e.g., plant branching patterns), limiting its applicability to tasks such as plant phenotyping. To achieve both high-fidelity appearance and structural reconstruction, we introduce GaussianPlant, a hierarchical 3DGS representation, which disentangles structure and appearance. Specifically, we use structure primitives (StPs) to explicitly represent branch and leaf geometry, and appearance primitives (ApPs) to represent plant appearance using 3D Gaussians. StPs represent a simplified plant structure, i.e., modeling branches as cylinders and leaves as disks. To accurately distinguish the branches and leaves, StP's attributes (i.e., branches or leaves) are optimized in a self-organized manner. ApPs are bound to each StP to represent the appearance of branches or leaves as in conventional 3DGS. StPs and ApPs are jointly optimized using a re-rendering loss on the input multi-view images, as well as the gradient flow from ApP to StP using the binding correspondence information. We conduct experiments to quantitatively evaluate reconstruction accuracy for both appearance and structure, and real-world experiments to qualitatively validate practical performance. Experiments show that GaussianPlant achieves high-fidelity appearance reconstruction via ApPs and accurate structural reconstruction via StPs, enabling extraction of branch structure and leaf instances."

# Summary. An optional shortened abstract.
summary: We propose GaussianPlant, structure-aligned Gaussian splatting for 3D reconstruction of plants.

tags:
  - Eurographics 2027
  - Eurographics
  - Computer Graphics Forum
  - Computer vision
  - Computer graphics
  - Plant phenotyping

# Display this page in the Featured widget?
featured: true

# Custom links (uncomment lines below)
# links:
# - name: Custom Link
#   url: http://example.org

url_pdf: 'https://arxiv.org/abs/2512.14087'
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
  caption: '[**Yang+, Eurographics2027**]()'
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
