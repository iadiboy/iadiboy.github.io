# Govind Singh | Portfolio

Personal portfolio of Govind Singh, a desktop support and IT operations engineer in Noida, India.

**Live site:** https://iadiboy.github.io/

<!-- After the site is live, take a screenshot, save it as preview.png in this repo, and remove the comment marks from the next line. -->
<!-- ![Portfolio preview](preview.png) -->

## About me

Desktop support and IT operations engineer with 4+ years of experience supporting 500+ users on macOS, Windows and Linux. I handle L2 and L3 support, manage devices with Intune, Kandji and JumpCloud, and automate repetitive work with Ansible, Python and Shell. I also work with engineering teams on Docker, Kubernetes and monitoring (Prometheus, Grafana, Loki).

- Currently: Senior System Administrator at Ocrolus
- Certifications: RHCSA, AWS Certified CloudOps Engineer Associate, Oracle Cloud Infrastructure Foundations Associate, Microsoft Azure Fundamentals, Azure AI Fundamentals, CS50
- Education: MCA, Jagran Institute of Management, Kanpur

## What the site includes

- A dashboard-style home screen with my profile, a portrait with clickable highlights, and key numbers from my work
- Experience, skills, projects, certifications and contact details as plain, readable text
- A downloadable resume (PDF)
- Keyboard navigation, a skip link, visible focus states and reduced-motion support
- A layout that adapts from desktop to mobile

## Built with

- HTML and CSS in a single `index.html`, with no build step and no framework
- A small amount of vanilla JavaScript for the hotspots and the copy-email button
- Manrope from Google Fonts
- Hosted on GitHub Pages

## Project structure

```text
.
├── index.html                  # the whole site: markup, styles and scripts
├── image.png                   # portrait used in the profile and the center panel
├── Govind_Singh_Resume.pdf     # resume linked from the download buttons
└── README.md
```

## Run it locally

No install is needed. From the project folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000 in a browser.

## Customize

| What to change | Where |
|---|---|
| Text, experience and skills | the matching `<section>` in `index.html` |
| Colors | the `:root` variables at the top of the `<style>` block |
| Portrait crop | `object-position` in the `.portrait` and `.avatar img` rules |
| Highlight positions | the `.s1` to `.s5` rules (position in percent of the center panel) |
| Resume | replace `Govind_Singh_Resume.pdf` and keep the file name |

## Deploy

The site is published with GitHub Pages from the `master` branch (root folder). Each push to `master` redeploys it in about a minute.

If you fork this, rename the repo to `<your-username>.github.io` and enable Pages under Settings → Pages.

## Contact

- Email: govindsingh277@gmail.com
- LinkedIn: https://www.linkedin.com/in/iadiboy/
- GitHub: https://github.com/iadiboy

## License

The site content, resume text and photo are © Govind Singh, all rights reserved. Please don't reuse the photo or personal details. You are welcome to take inspiration from the layout.
