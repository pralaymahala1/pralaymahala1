# GitHub Profile Pro — installation guide

Target: https://github.com/pralaymahala1/pralaymahala1

## Before publishing

- Review the education, experience, project descriptions, achievement and certificate text.
- Keep a copy of the current README. Do not delete repositories or overwrite unrelated files.
- Confirm that the portfolio and LinkedIn URLs are yours; confirm the team's permission before adding its source code or private material.
- The banner is included locally. The technology icons, statistics, typing banner and footer depend on public third-party image services. Their availability is not guaranteed.
- The contribution animation uses the open-source Platane/snk action. Review third-party actions; for stronger supply-chain protection, replace major-version tags with reviewed full commit SHAs before enabling. No personal access token is required.
- The workflow gives its generator read-only contents access and grants write access only to the separate publish job. It only pushes the generated SVGs to a dedicated branch named profile-assets. It does not force-push. Review the branch name if it already exists or is used for anything else.

## Install safely (GitHub web interface)

1. Extract the ZIP. Open the existing profile repository.
2. First add the hidden folder's workflow file at the exact path `.github/workflows/contribution-animation.yml` on the default branch. Verify it is on the branch that contains your current README.
3. Open Actions → Contribution animation → Run workflow. Wait until both jobs succeed. Confirm the profile-assets branch contains two SVG files. Do not weaken organization-level protections if the run is blocked; check the specific error instead. GitHub Pages and personal-access tokens are not required.
4. Upload `assets/banner.png`, `README.bn.md`, and `README.hi.md` preserving their paths. Replace the root `README.md` only after checking the draft. If you are not using the animation, remove the Contribution animation section from each README.
5. Commit with a clear message, then open your public profile. Test all three languages, desktop and mobile layout, dark/light mode, and links.
6. Use the suggested bio below if you wish. Keep contact information minimal; do not publish passwords, keys, private contact information, raw personal logs or confidential lab data.

Suggested bio:
B.Tech CSE Student | Aspiring SOC Analyst | Blue Team & Defensive Security | Learning Python, Linux & Networking

Workflow uses GitHub-hosted runners for a public repository. Check current GitHub Actions limits and terms before enabling it. A scheduled run can be delayed or disabled by GitHub; run it manually if needed.

References:
- https://github.com/Platane/snk
- https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax
