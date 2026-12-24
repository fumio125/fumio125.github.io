---
title: 'Soft triangle splatting for 2D image representation'

# Authors
# If you created a profile for a user (e.g. the default `admin` user), write the username (folder name) here
# and it will be replaced with their full name and linked to their profile.
authors:
  - Eita Yoshioka
  - Mikiya Horita
  - Ryohei Goto
  - admin
  - Shunsuke Saruwatari
  - Takuya Fujihashi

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

abstract: "Overfitting-based image representations represent a single image as optimized parameters, enabling compact storage and fast rendering. Recent 2D Gaussian-based representations efficiently model smooth regions but tend to blur high-frequency structures such as object boundaries, text, and thin lines, especially at low representation rates. Triangle primitives can represent sharp boundaries more directly, whereas hard triangle edges often introduce polygonal artifacts in smooth regions. We propose Soft Triangle Splatting, a compact 2D image representation based on triangle primitives with learnable soft boundaries. By parameterizing each boundary width relative to the triangle inradius, the proposed primitive preserves sharp transitions near high-frequency structures while enabling smooth reconstruction in low-frequency regions. We evaluate representation efficiency on the Kodak, Image-GS 2K, and DIV2K datasets. Our method achieves better rate-distortion performance than Gaussian-based and implicit neural representations and the Vanilla Triangle baseline while retaining real-time rendering speed. Code is available at: https://github.com/Yoshi-Anpan/Soft-Triangle-Splatting"


# Summary. An optional shortened abstract.
summary: We propose Soft Triangle Splatting for 2D image representation.

tags:
  - WACV 2027
  - WACV
  - Computer vision
  - Image representation

# Display this page in the Featured widget?
featured: false

# Custom links (uncomment lines below)
# links:
# - name: Custom Link
#   url: http://example.org

url_pdf: 'https://openaccess.thecvf.com/content/WACV2027/html/Yoshioka_Soft_Triangle_Splatting_for_2D_Image_Representation_WACV_2027_paper.html'
url_code: 'https://github.com/Yoshi-Anpan/Soft-Triangle-Splatting'
url_dataset: ''
url_poster: ''
url_project: ''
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
