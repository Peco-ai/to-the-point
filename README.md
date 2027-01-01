<p align="center">
  <img src="assets/logo.png" alt="To the Point Logo" width="280">
</p>
# To the Point
**Don't just find research gaps. Find the ones that matter.**

To the Point is a bilingual (English/Turkish) Agent Skill for dialogue-guided academic research-gap discovery, evaluation and validation. It works with academic PDFs, abstracts, excerpts or literature tables in compatible AI-agent environments. It is a research aid, not a guarantee of originality or an automatic systematic review.

## Why To the Point?
The workflow separates evidence from inference, checks whether proposed gaps survive counterevidence, and links surviving gaps to meaningful scholarly contributions. Brief Socratic dialogue helps researchers define focus, question assumptions, clarify concepts, and consider alternatives without withholding useful answers.

## Seven-lens audit
- False Gap Detection
- Conceptual Equivalence
- Theoretical Blind Spots
- Contradiction Mapping
- Counterfactual Analysis
- Epistemic Audit
- Gap-to-Contribution Mapping

## Installation

**Latest beta:** [v1.2.0-beta releases page](https://github.com/Peco-ai/to-the-point/releases/tag/v1.2.0-beta).

Download the release source ZIP, unzip it, and locate `skills/to-the-point/`. Keep the entire folder together, including `SKILL.md` and `references/`. If the release page includes a standalone skill ZIP, you can use that instead. GitHub hosts the source files; it does not run the agent.

### Claude (web or desktop)

1. Download the standalone `to-the-point-skill-v1.2.0.zip` asset from the release page, if available. Alternatively, compress only the complete `skills/to-the-point/` directory into a ZIP whose top-level folder is `to-the-point/`.
2. Sign in to Claude, and enable code execution/file creation if your account requires it.
3. Open **Customize → Skills** (the menu may vary), select **+ → Create skill → Upload a skill**, and upload the ZIP.
4. Enable the skill, start a new chat, and upload your papers or enter a research question.
5. Ask Claude to use To the Point. If the skill upload feature is absent, check plan or workspace settings.

Official guide: [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### Claude Code

Copy the entire `to-the-point/` skill folder to `~/.claude/skills/` for personal use, or to `.claude/skills/` at the root of your research project. Start Claude Code in that project, then invoke the skill with `/to-the-point` or ask for it by name.

Official guide: [Extend Claude with skills](https://code.claude.com/docs/en/skills).

### OpenAI Codex

Copy the entire `to-the-point/` skill folder into `~/.agents/skills/` for use across your projects, or `.agents/skills/` in your project directory. Start a new Codex session in the relevant project and select or mention To the Point (e.g., `$to-the-point`). Attach or place your papers in the project's accessible files; ask Codex to use the skill to audit the proposed gap.

Official guide: [OpenAI CLI skill installation paths](https://developers.openai.com/api/reference/cli) (see the agent skill installation section).

### ChatGPT

If your account and workspace support custom Skills, select **Plugins → Skills → Add → Upload from your computer** and upload the standalone skill ZIP if supported, following the current on-screen instructions. If this feature is unavailable, extract the ZIP, upload `SKILL.md` and its reference Markdown files to a chat (or use the ZIP if the chat can extract it), and ask ChatGPT to read and follow the workflow. Verify it can access the referenced files. This fallback is a manual workflow, not an installed skill; availability varies by plan and workspace.

Official guide: [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).

## Example prompts

**1. Discover and validate gaps (English)**

> Use To the Point to analyze these papers on generative AI and epistemic agency. Start with Socratic questions if my focus is unclear. Build a synthesis matrix, examine conceptual equivalence, and identify and challenge potential research gaps. Cite evidence with source IDs and page or section locators. Search for counterevidence if online search is available and authorized.

**2. Challenge a proposed gap (English)**

> Audit my claim: "No longitudinal studies examine AI-assisted critical thinking in undergraduate translation education." Identify counterevidence and alternative terminology. State which evidence would invalidate my claim and whether the gap should be retained, narrowed, or rejected.

**3. Araştırma boşluğu analizi (Türkçe)**

> To the Point ile yüklediğim makaleleri analiz et. Araştırma odağım belirsizse kısa Sokratik sorularla netleştir. Sentez matrisi oluştur; aday araştırma boşluklarını yedi boyutta denetle. Kanıt yetersizse açıkça belirt ve karşı kanıtları göster.

**4. Corpus-only mode**

> Use only these uploaded PDFs. Do not conduct external searches. Compare their constructs, methods, findings, and limitations; report which candidate gaps are supported within this corpus only.

## Illustrative analysis report

This miniature example uses fictional studies for demonstration only. It is not a real literature review, independent performance test, or actual finding.

**Input claim:** "No longitudinal research examines AI-supported critical thinking among translation students."

| Source | Method and context | Finding / limitation | Locator (fictional fixture) |
| --- | --- | --- | --- |
| S01 | Cross-sectional survey of translation students | Self-reported confidence; no observed behavioral transfer | p. 4 |
| S02 | Twelve-week mixed-methods study of translation students | Longitudinal investigation reported; behavioral transfer not measured | p. 7 |

**Audit of candidate gap**

| Lens | Illustrative assessment |
| --- | --- |
| False Gap Detection | S02 directly challenges the absolute claim that no longitudinal study exists. |
| Conceptual Equivalence | Confidence and observed critical-thinking performance should not be treated as interchangeable. |
| Theoretical Blind Spots | Theories are not provided in the fixture; insufficient evidence to conclude that any theory fails. |
| Contradiction Mapping | Different constructs and designs prevent a direct contradiction claim. |
| Counterfactual Analysis | Without transfer evidence, it remains unclear whether reasoning strategies generalize beyond an AI-assisted task. |
| Epistemic Audit | The initial claim assumes that the small corpus represents the field; this is not established. |
| Gap-to-Contribution Mapping | Examine transfer to unaided tasks; proposed contribution: evidence about whether learning transfers beyond AI assistance. |

**Decision:** Reject the original broad claim. Retain a narrower, provisional corpus-bounded candidate: behavioral transfer following AI-assisted critical-thinking tasks was not measured in these two fictional studies. Broader novelty requires actual literature searches and full-text verification.

**Possible question:** How do students apply critical-thinking strategies developed during AI-assisted tasks to subsequent unaided tasks?

**Verification plan:** Search for alternative terms such as transfer, independent reasoning, epistemic agency, and reasoning performance; inspect relevant full-text studies. No real search was conducted for this demonstration.

## Outputs
Source ledger, synthesis matrix, supported/contradicted candidate gaps and counterevidence, seven-lens audit, verification plan, research-question-to-contribution mapping, and limitations.

## Quality assurance and limitations
The bundled `references/test-cases.md` contains synthetic acceptance fixtures, not real publications or proof of benchmark performance. The skill's structure and references have been checked; independent empirical validation, host-level performance, OpenAlex/Crossref integrations, and comparative benchmark results are not included. No fabricated citations, claims of exhaustive coverage, or automatic guarantees of publication. The researcher remains responsible for verification and scholarly decisions.

## Version
v1.2.0 — Socratic research dialogue, seven-lens validation, Turkish and English.

## License
MIT License — see [LICENSE](LICENSE).

## Citation
If using this project in academic work, cite its repository and release version. A formal author record/DOI can be added by the owner after publication.
### Claude Kurulum Rehberi (Türkçe)

To the Point'i Claude'un Türkçe arayüzünde kullanmak için:

1. [Beta sürümünün indirme sayfasına](https://github.com/Peco-ai/to-the-point/releases/tag/v1.2.0-beta) gidin.
2. Assets bölümünden `to-the-point-skill-v1.2.0.zip` dosyasını indirin.
3. Claude hesabınıza giriş yapın.
4. Sol menüden **Eklentiler (Plugins)** bölümüne girin.
5. **Ekle (Add) → Eklenti yükle (Upload plugin)** seçeneğine tıklayın.
6. İndirdiğiniz ZIP dosyasını açmadan yükleyin.
7. **Sohbette dene (Try in chat)** seçeneğine tıklayın.
8. Analiz etmek istediğiniz akademik makaleleri PDF formatında yükleyin.
9. Aşağıdaki komutu verin:

> Yüklediğim makaleleri To the Point kullanarak analiz et ve potansiyel araştırma boşluklarını değerlendir.

**Not:** To the Point'in kurulumu Claude'un ücretsiz hesabında başarıyla test edilmiştir. Kullanım limitleri, arayüz seçenekleri ve özelliklerin erişilebilirliği hesabınıza göre değişebilir. To the Point hem Türkçe hem İngilizce çalışabilir.
