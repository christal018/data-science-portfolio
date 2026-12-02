# Peer Feedback and Improvement

## Peer review checklist

A classmate reviewed the portfolio page and was asked to identify, from the
page alone:

1. The project's purpose / research question.
2. The main finding supported by the analysis and figures.
3. The stated limitation.

**Feedback received:** The showcase stated the research question and the main
finding, but the limitation of the analysis was only described in the project
repository README and was not visible on the portfolio page itself. The live
site URL in the portfolio README also still showed a placeholder instead of
the published address.

## Improvement made in response

- Added a visible **Limitation** section to the portfolio showcase, noting that
  the dataset comes from the 1990 U.S. census, may not reflect today's market,
  and lacks contextual features such as schools, crime, or neighbourhood
  amenities.
- Replaced the placeholder live-site URL in the portfolio README with the
  published GitHub Pages address.
- Verified that the showcase image and the project repository link open
  correctly, and that no passwords, API keys, personal data, or restricted
  datasets are exposed.

**Commit message:** `Add project limitation to showcase and fix live site URL`

## Responsible-sharing check

- Only the public California Housing dataset (BSD-3-Clause, bundled with
  scikit-learn) is used; no personal data or restricted dataset is uploaded.
- No passwords, API keys, or tokens are stored in the repository.
- The website, image, and project repository link were checked after deployment.
