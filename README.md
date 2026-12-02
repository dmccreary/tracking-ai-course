# Tracking AI Course

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
[![Built with MkDocs](https://img.shields.io/badge/Built%20with-MkDocs-blue)](https://www.mkdocs.org/)
[![Zensical](https://img.shields.io/badge/Also%20builds%20with-Zensical-1a1a2e)](https://zensical.org)
[![Deployed on GitHub Pages](https://img.shields.io/badge/Deployed%20on-GitHub%20Pages-green)](https://pages.github.com/)
[![Python](https://img.shields.io/badge/Python-3.7+-blue.svg)](https://www.python.org/)
[![GitHub stars](https://img.shields.io/github/stars/dmccreary/tracking-ai-course?style=social)](https://github.com/dmccreary/tracking-ai-course/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/dmccreary/tracking-ai-course?style=social)](https://github.com/dmccreary/tracking-ai-course/network/members)
[![Website Status](https://img.shields.io/website?url=https%3A%2F%2Fdmccreary.github.io%2Ftracking-ai-course%2F)](https://dmccreary.github.io/tracking-ai-course/)

> 🎯 **A comprehensive three-day course designed to help you understand the exponential growth of AI systems capabilities and their strategic implications for organizations.**

This course analyzes the limitations of LLMs, explores the need for world models, and examines the concept of Artificial General Intelligence (AGI) and its consequences for education, work, and human society.

## 🚀 Course Overview

This intensive course explores how artificial intelligence is transforming knowledge-based organizations and provides strategic insights for educational institutions and businesses. Participants will gain a comprehensive understanding of how generative AI is revolutionizing content creation, knowledge management, and organizational productivity.

### Learning Objectives

By completing this course, participants will be able to:

- **Remember** key AI terminology and concepts
- **Understand** the exponential growth patterns of AI capabilities and their strategic implications
- **Apply** AI assessment frameworks to identify transformation opportunities within their organizations
- **Analyze** the potential and limitations of current AI technologies and predict future capabilities
- **Evaluate** frameworks for establishing AI centers of excellence
- **Create** preliminary strategic plans for AI integration in their organizations

## 🎯 Target Audience

- Educational leaders and administrators
- Business executives and strategic planners
- Knowledge management professionals
- Innovation and digital transformation leaders
- Department heads responsible for organizational productivity

*No prerequisites required - just curiosity about AI and its organizational impact.*

## 📚 Course Structure

### Day 1: Understanding AI's Exponential Growth
- **Morning**: Foundations of AI Growth
  - AI capability trajectories and acceleration patterns
  - Key AI benchmarks (ImageNet, MMLU, HumanEval)
  - Understanding exponential growth in AI development
  - Case studies of breakthrough moments

- **Afternoon**: Content Generation Revolution
  - Text and image generation capabilities
  - Democratization of content creation tools
  - Hands-on workshop: Creating a graphic novel with AI

### Day 2: Organizational Impact Assessment
- **Morning**: Integrating Organizational Knowledge
  - Public vs. private knowledge definitions
  - Strategies for incorporating private knowledge
  - Privacy protection considerations (FERPA case study)

- **Afternoon**: Choose Your Focus
  - **Option 1**: Educational Institution Impacts
    - Hyperpersonalized learning plans
    - Assessment challenges in AI-assisted environments
    - Research integrity considerations
  - **Option 2**: Business Transformation
    - Knowledge worker productivity shifts
    - AI-driven business process analysis
    - Strategic competitive advantages

### Day 3: Strategic Response Planning
- **Morning**: Limitations and Realistic Expectations
  - Current LLM limitations and prediction timelines
  - Understanding the absence of world models
  - Ethical considerations and responsible AI deployment

- **Afternoon**: Building AI Centers of Excellence
  - Organizational structures for AI integration
  - Developing AI literacy across all levels
  - Creating governance frameworks
  - Implementation roadmapping

## 🌐 Live Website

**Visit the course website**: [https://dmccreary.github.io/tracking-ai-course/](https://dmccreary.github.io/tracking-ai-course/)

The website includes:
- Interactive MicroSims and visualizations
- Comprehensive chapter content
- Real-world case studies and stories
- Practical exercises and workshops
- Glossary and reference materials

## 🗂️ Repository Structure

```
tracking-ai-course/
├── docs/                    # Course content and documentation
│   ├── chapters/           # Individual course chapters
│   ├── sims/               # MicroSims
│   │   ├── shared/         #   ← git submodule → dmccreary/shared-microsims
│   │   ├── learning-graph/ #   this course's own learning-graph viewer (not shared)
│   │   └── index.md        #   MicroSim gallery
│   ├── stories/           # Case studies and narratives
│   ├── prompts/           # AI prompts and exercises
│   └── img/               # Images and graphics
├── data/                   # Course datasets
├── slides/                 # Presentation materials
├── src/                    # Source code utilities
└── plugins/               # Custom MkDocs plugins
```

Most MicroSims live in the **[shared-microsims](https://github.com/dmccreary/shared-microsims)**
repository and are mounted here as a git submodule at `docs/sims/shared/`, so they
can be reused by other textbooks without copy-paste drift. See
[Shared MicroSims](#-shared-microsims) below.

## 🔧 Technical Setup

This course website is built using:
- **MkDocs**: Static site generator (also builds with **Zensical**, the Rust-based successor to MkDocs from the same team)
- **Material Theme**: Modern, responsive design
- **GitHub Pages**: Hosting and deployment
- **Custom Plugins**: Enhanced functionality

### Local Development

```bash
# Clone the repository WITH its shared-microsims submodule
git clone --recurse-submodules https://github.com/dmccreary/tracking-ai-course.git
cd tracking-ai-course

# (If you cloned without --recurse-submodules, run this once:)
git submodule update --init docs/sims/shared

# Install dependencies
pip install mkdocs mkdocs-material
pip install zensical  # the new, Rust-based successor to MkDocs

# Serve locally
mkdocs serve
# or: zensical serve
```

> If `docs/sims/shared/` is empty, the shared MicroSims won't load — run the
> `git submodule update --init` line above.

## 🔌 Shared MicroSims

Most MicroSims in this course live in the central
**[shared-microsims](https://github.com/dmccreary/shared-microsims)** repository and
are pulled in as a git submodule mounted at `docs/sims/shared/` (so they appear at
`/tracking-ai-course/sims/shared/<sim-name>/`). This keeps a single source of truth
shared with other textbooks instead of duplicating files.

Course-specific MicroSims (the `learning-graph` viewer) stay as ordinary
directories under `docs/sims/`.

**To fix or improve a shared MicroSim**, edit it in the `shared-microsims` repo —
never inside `docs/sims/shared/` here (that leaves the submodule on a detached
HEAD). Then pull the update into this course:

```bash
cd docs/sims/shared && git checkout main && git pull   # get latest shared sims
cd ../../..
git add docs/sims/shared                               # record the new pinned commit
git commit -m "Update shared MicroSims"
git push                                                # triggers the Pages deploy workflow
```

The course stays pinned to a specific commit of `shared-microsims` until you run
those steps, so shared-sim changes never land in the published site unexpectedly.
The site is built and published automatically by a GitHub Actions workflow
(`.github/workflows/docs.yml`) on every push to `main` — there is no separate
manual deploy command to run.
Full maintainer guide: <https://github.com/dmccreary/shared-microsims#readme>.

## 📊 Course Features

- **Interactive Simulations**: 20+ MicroSims for hands-on learning
- **Real-world Case Studies**: Stories from AI development history
- **Practical Workshops**: Hands-on exercises with AI tools
- **Comprehensive Glossary**: Key terms and concepts
- **Strategic Frameworks**: Tools for organizational planning

## 🤝 Contributing

We welcome contributions to improve course content and materials! Here's how you can help:

### Getting Started
1. **Fork the repository** - Click the fork button in the top right
2. **Clone your fork** - `git clone https://github.com/your-username/tracking-ai-course.git`
3. **Create a feature branch** - `git checkout -b feature/your-feature-name`
4. **Make your changes** - Edit content, fix bugs, or add new features
5. **Test locally** - Run `mkdocs serve` to preview your changes
6. **Commit your changes** - Use clear, descriptive commit messages
7. **Push to your fork** - `git push origin feature/your-feature-name`
8. **Submit a pull request** - Describe your changes and why they're beneficial

### Ways to Contribute
- 📝 **Content improvements** - Fix typos, improve explanations, add examples
- 🎨 **New MicroSimulations** - Create interactive visualizations for AI concepts
- 📊 **Data updates** - Update datasets with latest AI benchmark results
- 🐛 **Bug fixes** - Fix issues with simulations or website functionality
- 📖 **Documentation** - Improve setup instructions or add tutorials
- 🎯 **Feature requests** - Suggest new educational tools or content areas

### Content Guidelines
- Maintain educational focus and accessibility for business/education leaders
- Ensure interactive elements are mobile-friendly
- Follow existing styling and formatting conventions
- Include proper attribution for data sources and inspirations
- Test all interactive simulations across different browsers

### Questions?
Open an issue for questions, suggestions, or to discuss major changes before implementing them.

## 📄 License

This work is licensed under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/).

### License Summary

- ✅ **Share**: Copy and redistribute the material
- ✅ **Adapt**: Remix, transform, and build upon the material
- ⚠️ **Attribution**: Must provide appropriate credit
- ⚠️ **NonCommercial**: Cannot use for commercial purposes
- ⚠️ **ShareAlike**: Must distribute contributions under the same license

For full license details, see [docs/license.md](docs/license.md).

## 🙏 Acknowledgements

This project is built upon the incredible work of many open source projects and communities:

### Core Technologies
- **[MkDocs](https://www.mkdocs.org/)** - Fast, simple static site generator geared towards building project documentation
- **[MkDocs Material](https://squidfunk.github.io/mkdocs-material/)** - Material Design theme for MkDocs providing beautiful, responsive documentation
- **[Zensical](https://zensical.org)** - the Rust-based successor to MkDocs, built by the Material for MkDocs team, which this project also builds with
- **[Python](https://www.python.org/)** - Programming language used for custom plugins and data processing
- **[GitHub Pages](https://pages.github.com/)** - Free hosting platform for the course website

### JavaScript Libraries & Frameworks
- **[p5.js](https://p5js.org/)** - Creative coding library used for interactive MicroSimulations and visualizations
- **[MathJax](https://www.mathjax.org/)** - Beautiful math notation rendering in web browsers
- **[Chart.js](https://www.chartjs.org/)** - Simple yet flexible JavaScript charting library (used in some timeline visualizations)

### Content Delivery Networks
- **[cdnjs](https://cdnjs.com/)** - Free and open source CDN service for web libraries
- **[unpkg](https://unpkg.com/)** - Fast, global CDN for npm packages

### Python Dependencies
- **[setuptools](https://setuptools.pypa.io/)** - Build system and package management for Python
- **[Markdown Extensions](https://python-markdown.github.io/extensions/)** - Extensions for Python-Markdown including admonitions, code highlighting, and LaTeX support

### Design & Styling
- **[Material Design](https://material.io/)** - Design system that guides the visual appearance and user experience
- **[Font Awesome](https://fontawesome.com/)** - Icon library used in custom interface elements

### Development Tools
- **[Git](https://git-scm.com/)** - Version control system
- **[GitHub](https://github.com/)** - Code hosting and collaboration platform
- **[VS Code](https://code.visualstudio.com/)** - Code editor used for development

### Educational Inspiration
- **[Our World in Data](https://ourworldindata.org/)** - Research and data visualization that inspired some of our AI progress tracking approaches
- **[OpenAI](https://openai.com/)** - Research organization whose tokenizer demo inspired our tokenizer simulation
- **[Systems Thinking](https://en.wikipedia.org/wiki/Systems_thinking)** - Methodology behind our causal loop diagrams and flywheel models

### Special Recognition
We extend our gratitude to:
- The **open source community** for creating and maintaining the tools that make this project possible
- **Educational technology pioneers** who have shown how interactive content enhances learning
- **AI researchers and practitioners** whose work we aim to make more accessible to organizational leaders
- **GitHub** for providing free hosting and collaboration tools for educational projects

---

## 📧 Contact

**Author**: Dan McCreary  
**Course Website**: [https://dmccreary.github.io/tracking-ai-course/](https://dmccreary.github.io/tracking-ai-course/)  
**Repository**: [https://github.com/dmccreary/tracking-ai-course](https://github.com/dmccreary/tracking-ai-course)

---

*Limited to 30 participants per cohort to ensure interactive learning and personalized strategic planning assistance.*