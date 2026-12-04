# Hi, I'm Karthik

**Cloud & Software Developer** · Montréal / Toronto · open to relocation across Canada
AWS Certified · M.Eng. Software Engineering, Concordia

I'm a Software Engineering graduate (M.Eng., Concordia University) who designs secure, scalable cloud solutions on AWS. I hold the AWS Certified Cloud Practitioner credential and I'm preparing for AWS Solutions Architect – Associate.

My background spans data science and software development, with strong Python and Java skills. Right now I'm building hands-on AWS projects with EC2, S3, RDS, IAM and serverless.

**Open to work:** new-grad, contract and full-time/part-time roles in software, cloud, AI automation and data.

🧍 **Featured: [Sloucher](https://github.com/naraianlegrand/sloucher_ai)**: a free, open-source posture coach that runs
its AI on the laptop's NPU at about 1% CPU. Two releases, a bilingual website and a write-up of everything that broke:
[sloucher.karthikeyanumesh.com](https://sloucher.karthikeyanumesh.com).

☁️ **Featured: [AWS 3-Tier Architecture with Terraform](https://github.com/naraianlegrand/aws-3tier-engops-portal)**: a request
tracker for engineering teams on a three-tier AWS stack (ALB, EC2 Auto Scaling, RDS, S3, least-privilege IAM) that one
`terraform apply` builds from zero. Crash-tested, destroyed and rebuilt; CI with GitHub Actions and OIDC, no stored AWS keys.

🕶️ **Side project: [HUKUM — Tiger's Timer](https://github.com/naraianlegrand/hukum-timer)**: a Pomodoro timer where the music
is the clock. A Web Audio engine plans each session backwards so the song's finale lands exactly on 00:00, even after pauses.
Built with AI pair programmers (Gemini Neon, then migrated to Claude Code with Claude Opus 5.5).
[Try it](https://naraianlegrand.github.io/hukum-timer/) · [how it works](https://naraianlegrand.github.io/hukum-timer/about/).

## Projects

| Project | What it is | Status |
|---|---|---|
| [Sloucher](https://github.com/naraianlegrand/sloucher_ai) | Always-on posture coach for Windows: INT8 YOLOv8n-pose on the AMD Ryzen AI NPU (96.5% of operators), about 1% CPU, and the video never leaves the laptop. Python, ONNX Runtime, AMD Quark, PyInstaller. Open source (AGPL-3.0). | Released · v0.2.0 · [website](https://sloucher.karthikeyanumesh.com) |
| [AWS 3-Tier Architecture with Terraform](https://github.com/naraianlegrand/aws-3tier-engops-portal) | A three-tier AWS stack in ca-central-1: VPC across 2 AZs, ALB → EC2 Auto Scaling Group (FastAPI in Docker) → RDS PostgreSQL + S3, chained security groups, least-privilege IAM, CloudWatch alarms. All Terraform; PRs run fmt, validate, tflint, Checkov and plan via OIDC. | Completed · deployed and tested, destroyed between demos |
| [Serverless AI Resume Tailor API](https://github.com/naraianlegrand/ai-resume-tailor-saas) | An AI-powered API that analyzes resumes against job descriptions and generates structured, ATS-focused tailoring recommendations. FastAPI, Pydantic, Gemini API via HTTPX. | Tested locally · Lambda deployment planned |
| [HUKUM — Tiger's Timer](https://github.com/naraianlegrand/hukum-timer) | Side project: a beat-synced Pomodoro timer. Measured the track (102 BPM, an exactly 60-bar loop), planned each session backwards from 00:00 and scheduled it on the Web Audio clock; audio fingerprinting syncs anyone's copy; Remix Mode shuffles songs and lands the last one on 00:00. ~28k simulated sessions + headless-Chrome tests. Built with AI pair programmers (Gemini Neon → Claude Code, Claude Opus 5.5). Bring-your-own audio, unofficial fan project. | Live · [try it](https://naraianlegrand.github.io/hukum-timer/) · [how it works](https://naraianlegrand.github.io/hukum-timer/about/) |
| Chronicle | Cross-platform fantasy identity and social discovery app (private repo) | In Development |
| [TubeLytics](https://github.com/Riyaguptacse/soen6441f24) | A real-time Java web application that integrates live YouTube data through REST APIs and WebSockets (private team repo) | Completed · SOEN 6441 |
| [AI-Based Academic Advisor](https://github.com/Riyaguptacse/soen6841f24) | An AI-powered academic planning concept; I was Project Lead for the team proposal | Completed · SOEN 6841 |
| [Cloud Tech](https://github.com/naraianlegrand/mk-cloud-journey) | A responsive cloud-learning website documenting my AWS learning journey | Completed |
| [Portfolio](https://github.com/naraianlegrand/portfolio) | This site: Vite + React, Tailwind CSS, GSAP, prerendered and deployed on Vercel | Live at [karthikeyanumesh.com](https://karthikeyanumesh.com) |

## Skills

- **Languages:** Python, Java, SQL, JavaScript, HTML/CSS
- **Backend & APIs:** FastAPI, Pydantic, HTTPX, asyncio, Flask, Play Framework, Akka, WebSockets, REST APIs, PostgreSQL
- **Cloud & DevOps:** AWS (EC2, S3, RDS, VPC, IAM, ALB, Auto Scaling, CloudWatch, Lambda), Terraform, S3 static hosting, Docker, Git, GitHub Actions (OIDC), CI/CD, Checkov, Linux/Unix
- **On-device AI:** AMD Ryzen AI NPU, ONNX Runtime, INT8 quantization (AMD Quark)
- **Frontend & audio:** React, Web Audio API, Tailwind CSS
- **Currently learning:** AWS Solutions Architect – Associate

## Certifications

- AWS Certified Cloud Practitioner (Dec 2024)
- AWS Certified Solutions Architect – Associate (in progress)
- Databricks Fundamentals, Databricks Academy accreditation (Nov 2026)

## Contact

[karthikeyanumesh.com](https://karthikeyanumesh.com) · [LinkedIn](https://linkedin.com/in/karthikeyanumesh) · karthikeyanumesh@gmail.com
