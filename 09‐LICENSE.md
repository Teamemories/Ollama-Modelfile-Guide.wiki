## LICENSE

> `LICENSE` specifies the legal terms under which the model is released or distributed.

```dockerfile
LICENSE """
<License Context>
"""
```

### License Types

#### Permissive Licenses

> Free licenses with relatively few restrictions; they typically allow for use, modification, and redistribution.

| License | Identifier | Description |
| :---: | :---: | :--- |
| MIT License | `MIT` | Permits use, modification, and distribution; requires the retention of the copyright notice and the license text. |
| Apache License 2.0 | `Apache-2.0` | Similar to MIT, with specific provisions regarding patents, attribution, and notices. |
| BSD 2-Clause | `BSD-2-Clause` | Permits use and distribution, provided the copyright notice and disclaimer are retained. |
| BSD 3-Clause | `BSD-3-Clause` | Similar to BSD 2-Clause, with an additional restriction against using the copyright holder's name to endorse products. |
| ISC License | `ISC` | A simple, permissive license, similar to MIT. |
| 0BSD | `0BSD` | A highly permissive license with minimal restrictions; does not require the retention of the copyright notice. |
| Boost Software License | `BSL-1.0` | A permissive license for the use and distribution of software. |
| Unlicense | `Unlicense` | An attempt to place the work into the public domain. |

#### Copyleft Licenses

> These licenses permit use and modification, but for the distribution of derivative versions, they impose requirements regarding the preservation of users' freedoms and release under specific terms.

| License | Identifier | Description |
| :---: | :---: | :--- |
| GNU GPL v2 | `GPL-2.0` | The second version of the GPL; the distribution of derivative works is subject to copyleft terms. |
| GNU GPL v3 | `GPL-3.0` | The third version of the GPL; includes additional provisions regarding patents and restrictions on DRM. |
| GNU LGPL v2.1 | `LGPL-2.1` | A more limited copyleft license, designed primarily for software libraries. |
| GNU LGPL v3 | `LGPL-3.0` | The third version of the LGPL, featuring additional terms compared to the GPLv3. |
| GNU AGPL v3 | `AGPL-3.0` | Similar to the GPLv3, but includes requirements to provide the source code for modified versions used over a network. |

#### Weak Copyleft Licenses

> These licenses typically limit copyleft to specific files or portions of the software.

| License | Identifier | Description |
| :---: | :---: | :--- |
| Mozilla Public License 2.0 | `MPL-2.0` | Modifications to files under the MPL must be released under the terms of the MPL. |
| Eclipse Public License 2.0 | `EPL-2.0` | A limited copyleft license with specific conditions for distribution and derivative works. |
| Common Development and Distribution License | `CDDL-1.0` | A limited copyleft license used in projects such as OpenSolaris. |

#### Creative Commons Licenses

> This family is primarily designed for creative content, documentation, images, and data.

| License | Identifier | Description |
| :---: | :---: | :--- |
| CC0 | `CC0-1.0` | Dedication of the work to the Public Domain to the fullest extent permitted by law. |
| CC BY | `CC-BY-4.0` | Free use and modification, with a requirement for attribution. |
| CC BY-SA | `CC-BY-SA-4.0` | Attribution required; derivative works must be shared under the same license. |
| CC BY-NC | `CC-BY-NC-4.0` | Non-commercial use, with a requirement for attribution. |
| CC BY-ND | `CC-BY-ND-4.0` | Distribution permitted with attribution, but modification (and distribution of modified versions) is not allowed. |
| CC BY-NC-SA | `CC-BY-NC-SA-4.0` | Non-commercial use, attribution, and ShareAlike. |
| CC BY-NC-ND | `CC-BY-NC-ND-4.0` | Non-commercial use, with a requirement for attribution; modification and distribution of modified versions are not allowed. |

> **Note:** Creative Commons is generally not recommended for software; for model weights, data, and documentation, the suitability of the license for the specific type of work should be evaluated.

### Model-Specific Licenses

> Some companies and developers of artificial intelligence models use their own proprietary licenses.

| License | Description |
| :--- | :--- |
| Llama Community License | A proprietary license for the Llama model family, with specific terms for use and distribution. |
| Gemma Terms of Use | Specific terms of use for Gemma models. |
| OpenRAIL-M | A license for AI models that includes specific restrictions on use and distribution. |
| BigScience RAIL | A family of "Responsible AI Licenses" (RAIL) that incorporate restrictions to ensure responsible use. |
| Custom / Proprietary License | A bespoke license defined by the developer or owner of the model. |

These licenses are not necessarily considered Open Source, and their specific terms must be examined.

---