# Resume — 김민수 (Minsoo Kim)

LaTeX sources for my resume / CV. Korean and English versions are built from shared experience and project fragments.

## Two-page English application resumes

### Google Cloud — Forward Deployed Engineer, Generative AI (English, Korean)

[Download PDF](output/pdf/minsoo-kim-google-fde-resume.pdf) · [Edit LaTeX source](output/pdf/minsoo-kim-google-fde-resume.tex) · [Application Guide & Cover Letter](output/pdf/minsoo-kim-google-fde-application-guide.md)

A two-page resume prepared for the Google Cloud Forward Deployed Engineer (Generative AI) role in Seoul, highlighting Python, GCP/AWS/Kubernetes infrastructure, RAG/vector search (pgvector, FAISS, LangChain, LangGraph, Neo4j, PostgreSQL), and production AI/MLOps platform delivery.

### Apple — Senior Data Engineer & Scientist

[Download PDF](output/pdf/minsoo-kim-apple-resume.pdf) · [Edit LaTeX source](output/pdf/minsoo-kim-apple-resume.tex)

A two-page resume prepared for the Apple Senior Data Engineer & Scientist role, with contact information, full career history, education, and relevant data engineering and analytics experience.

## Layout

```
.
├── resume_korean.tex       # Korean version entry point
├── resume_english.tex      # English version entry point
├── resume_brief_korean.tex # 1-page brief (KR) — who I am, numbers only; body in src/korean/brief.tex
├── resume_brief_english.tex# 1-page brief (EN) — mirror; body in src/english/brief.tex
├── resume_brief_3page_korean.tex # 3-page A4 Korean summary; personal identifiers omitted except DOB
├── resume_brief_3page_english.tex # 3-page A4 English summary; personal identifiers omitted except DOB
├── custom-commands.tex     # Shared LaTeX macros (\resumeSubheading, etc.)
├── fonts/                  # Bundled NanumGothic fonts (so xelatex works without system install)
├── images/                 # Project screenshots referenced from .tex
├── output/pdf/             # Two-page English application resume (.tex and .pdf)
└── src/
    ├── korean/             # KR-specific sections: heading, core_skills, skills,
    │                       #   career_summary, experience, education, others, coverletter
    ├── english/            # EN-specific sections (mirror of korean/)
    ├── projects_korean.tex         # Brief project section dispatcher (KR)
    ├── projects_english.tex        # Brief project section dispatcher (EN)
    ├── projects_detail_korean.tex  # Detailed project section dispatcher (KR)
    ├── projects_detail_english.tex # Detailed project section dispatcher (EN)
    ├── projects/{korean,english}/         # Per-project brief fragments
    └── projects_detail/{korean,english}/  # Per-project detailed fragments
```

## Build

Requires a LaTeX distribution with `xelatex` (TeX Live, MacTeX, or MikTeX). Korean rendering needs the `kotex` package; bundled NanumGothic fonts are loaded from `fonts/`, so no system font install is needed.

```bash
# One-shot build
xelatex resume_korean.tex
xelatex resume_english.tex
xelatex resume_brief_3page_korean.tex
xelatex resume_brief_3page_english.tex

# Standalone two-page application resume
pdflatex -interaction=nonstopmode -halt-on-error -output-directory=output/pdf output/pdf/minsoo-kim-apple-resume.tex

# Or with latexmk (auto-handles multi-pass references)
latexmk -xelatex resume_korean.tex
latexmk -xelatex resume_english.tex

# Clean build artifacts
latexmk -C
```

Build intermediates are gitignored. Resume PDFs are tracked for sharing; regenerate them after changing their LaTeX sources.

## Adding a new experience

1. Append a new `\resumeSubheading {...}{...} ... \resumeItemListEnd` block at the **top** of `src/korean/experience.tex` and `src/english/experience.tex`.
2. (Optional) Create a detail fragment under `src/projects_detail/{korean,english}/N_<slug>.tex` and reference it from `src/projects_detail_{korean,english}.tex`.

## Editor

VS Code with the LaTeX Workshop extension works well — it auto-runs `latexmk` on save. Overleaf still works too: upload the repo as a zip.
