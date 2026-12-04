# rENM Framework release runbook

How to cut a Framework release. Written immediately after v0.2.0, released
4 December 2026, from what that release actually took.

A Framework release is a tested combination of the seven package versions,
plus the manual, the reference manuals, an example run, and the Zenodo
deposits that make all of it citable. `FRAMEWORK-CHANGELOG.md` records which
package versions constitute which Framework version.

Work the steps in order. Each one depends on the one before it. Do not skip
the checks; the two defects that reached the end of the v0.2.0 release were
both mechanical, and both would have been caught by a check listed here.

---

## Before you start

**Know which branch everything is on.** The working checkouts normally sit on
a development branch at a development version. Releases are cut from `main`.
Confirm it before anything else, because a wrong answer here silently
contaminates every later step.

```bash
cd /Users/jschnase/rENM_Framework
for r in rENM rENM.core rENM.data rENM.model rENM.analysis rENM.ai rENM.reports; do
  printf "%-15s %-28s %s\n" "$r" \
    "$(cd $r && git rev-parse --abbrev-ref HEAD)" \
    "$(grep -m1 '^Version:' $r/DESCRIPTION | awk '{print $2}')"
done
```

**Settle the version numbers.** `DESCRIPTION` carries the release version with
no `v` prefix, for example `0.3.0`. The `v` prefix belongs to git tags only.
Development versions carry a fourth component, `0.3.0.9000`.

**Add `.zenodo.json` to each package repo before tagging.** Without it, Zenodo
invents its own title, version, license and creator list from the GitHub
release. With it, the deposit is correct on arrival and needs no hand editing.
This was not done for v0.2.0 and cost seven rounds of manual metadata repair.
Put the creator block in the file rather than retyping it.

```json
{
  "title": "rENM.core: core infrastructure for the rENM Framework",
  "version": "0.3.0",
  "license": "MIT",
  "upload_type": "software",
  "creators": [
    {"name": "Schnase, John L.", "affiliation": "NASA Goddard Space Flight Center",
     "orcid": "0000-0001-7473-3977"},
    {"name": "Carroll, Mark L.", "affiliation": "NASA Goddard Space Flight Center"},
    {"name": "Montesano, Paul M.", "affiliation": "NASA Goddard Space Flight Center",
     "orcid": "0000-0003-1695-2439"},
    {"name": "Seamster, Virginia A.", "affiliation": "New Mexico Department of Wildlife"}
  ]
}
```

That creator block is the canonical one. Send it as a literal. Never retype it.

---

## 1. Tag the seven packages

The tag commits must already be on `origin/main`. Pushing a tag publishes no
new code if that is true, and publishes a surprise if it is not.

```bash
cd /Users/jschnase/rENM_Framework/<package>
git log --oneline origin/main..HEAD
git tag -a v0.3.0 -m "<package> v0.3.0"
git push origin v0.3.0
```

**Check.** `git ls-remote --tags origin` lists the new tag in all seven.

---

## 2. Create seven GitHub Releases

Zenodo fires on a **Release**, not on a tag. Pushing tags alone deposits
nothing.

Create each Release from its tag. Keep the body short. The v0.1.0 bodies ran
30 to 67 words, which is the right length; a release body is a pointer to the
changelog, not a second copy of it.

**Check.** Each package gains a new Zenodo record within a minute or two.

---

## 3. Capture the DOIs

Never copy a DOI by hand, and never compute one. The rule that a concept DOI
is the version DOI minus one held for the original deposits and does not
survive later versions.

Resolve each package's concept DOI to whatever record it now points at, then
assert that the record is the version you just released.

```bash
python3 - <<'PY'
import json, re, subprocess
CONCEPT = {"rENM":20785159,"rENM.core":20787446,"rENM.data":20789476,
           "rENM.model":20797839,"rENM.analysis":20798279,"rENM.ai":20798612,
           "rENM.reports":20798787}
WANT = "0.3.0"
for pkg, con in CONCEPT.items():
    url = subprocess.run(["curl","-sL","-o","/dev/null","-w","%{url_effective}",
                          "https://doi.org/10.5281/zenodo.%d" % con],
                         capture_output=True, text=True).stdout
    rid = re.search(r"records/(\d+)", url).group(1)
    j = json.loads(subprocess.run(["curl","-s",
         "https://zenodo.org/api/records/%s" % rid], capture_output=True, text=True).stdout)
    m = j["metadata"]
    assert m.get("version") == WANT, "%s resolves to %s" % (pkg, m.get("version"))
    assert m["title"].startswith(pkg + ":"), "%s title is %r" % (pkg, m["title"])
    print("%-15s %s" % (pkg, j["doi"]))
PY
```

---

## 4. Deposit the example run

Produce one run with the released code, keep its report, and deposit both as a
**New version** of the Example Runs record, concept DOI 10.5281/zenodo.20762104.
Never a fresh upload, which forks the lineage and orphans the concept DOI.

Trim the archive before uploading. A raw run directory is around 800 MB, and
most of that is not original content. Two parts come out.

- `_vars/`, the staged environmental predictors, are crops of the published
  input datasets and are regenerable.
- `.asc` files duplicate rasters that are also written as GeoTIFF, which is
  what every consumer in the framework reads.

```bash
cd "<runs directory>"
zip -q -r "<scratch>/rENM-Framework-vX.Y.Z-example-run-CASP.zip" CASP \
  -x 'CASP/_vars/*' '*.asc' '*.DS_Store'
```

Deposit three files: the archive, the report on its own so it can be read
without downloading the archive, and a README recording what the run produced
and what the archive leaves out.

On the Zenodo form, **do not click Import files**. The draft starts empty and
offers to bring the previous version's files forward. You do not want them.

**Check.** Compare the md5 Zenodo reports against the local files.

---

## 5. Fill the DOIs

Fill the `[FILL AT RELEASE]` cells in `FRAMEWORK-CHANGELOG.md` and any in the
current manuscript, from the values step 3 produced.

**Check.** No `FILL AT RELEASE` marker survives anywhere.

```bash
grep -rn "FILL AT RELEASE" /Users/jschnase/rENM_Framework/rENM-documentation
```

---

## 6. Render the manual and the reference manuals

**Render all four manual formats from the same source, in one sitting.**

```bash
cd /Users/jschnase/rENM_Framework/rENM-documentation
for f in pdf docx html ipynb; do quarto render rENM-Framework-User-Manual.qmd --to $f; done
```

A format rendered earlier than the others is the single most likely defect in
this whole procedure. At v0.2.0 the HTML was 28 minutes older than the last
source commit and still carried a literal `[FILL AT RELEASE]` placeholder. It
was caught by accident. Check all four against the source, every time.

```bash
python3 - <<'PY'
import re, zipfile, html, json
F = "rENM-Framework-User-Manual"
def text(f):
    if f.endswith(".html"):
        return html.unescape(re.sub(r"<[^>]+>", " ",
               open(f, encoding="utf-8", errors="replace").read()))
    if f.endswith(".ipynb"):
        return json.dumps(json.load(open(f, encoding="utf-8")))
    if f.endswith(".docx"):
        return re.sub(r"<[^>]+>", " ",
               zipfile.ZipFile(f).read("word/document.xml").decode("utf-8", "replace"))
    from pypdf import PdfReader
    return "".join((p.extract_text() or "") for p in PdfReader(f).pages)
for ext in ("pdf", "docx", "html", "ipynb"):
    t = re.sub(r"\s+", " ", text("%s.%s" % (F, ext)))
    print("%-6s FILL marker: %-5s  version string present: %s"
          % (ext, "FILL AT RELEASE" in t, "0.3.0" in t))
PY
```

**Build the reference manuals from the release tags, never from the working
checkouts.** The checkouts sit on the development branch at the development
version, so building from them documents unreleased code under a release
filename.

```bash
S=$(mktemp -d)
for r in rENM rENM.core rENM.data rENM.model rENM.analysis rENM.ai rENM.reports; do
  mkdir -p "$S/$r"
  (cd /Users/jschnase/rENM_Framework/$r && git archive v0.3.0) | tar -x -C "$S/$r"
  R CMD Rd2pdf --no-preview --force --title="$r" \
    --output="/Users/jschnase/rENM_Framework/rENM-documentation/reference-manuals/${r}_0.3.0.pdf" \
    "$S/$r"
done
```

**Check.** Read the version back out of each PDF and confirm it is the release
version, not the development version.

---

## 7. Push and tag the documentation

The renders and the reference manuals live on `main` and are carried into the
tag with everything else.

```bash
cd /Users/jschnase/rENM_Framework/rENM-documentation
git add -A && git commit
git push origin main
git tag -a v0.3.0 -m "rENM Framework v0.3.0 documentation"
git push origin v0.3.0
```

This repository has **no Zenodo webhook**, so the tag deposits nothing. The
manual goes up by hand as a **New version** of concept DOI
10.5281/zenodo.20799330, one file, named in the form
`rENM Framework v0.3.0 User Manual.pdf`.

**Check.** The md5 of the uploaded PDF matches the file inside the tag.

The reference manuals are not deposited. They live in the tag, and the record
has always held the manual alone.

---

## 8. Update the org landing page

`profile/README.md` in `rENM-Framework/.github`. Pushing it publishes
immediately, so read it before you push.

Work through every version reference, every download link, and every claim
about publication status. At v0.2.0 the page carried three statements about a
journal submission that was no longer live, and a Start here link pointing at
the previous release's manual.

**Check.** Every link resolves. Verify a DOI by content negotiation rather
than by status code, because publishers block automated requests.

```bash
curl -s -L -H "Accept: application/vnd.citationstyles.csl+json" "https://doi.org/<doi>"
```

---

## The checks, collected

Run these at the end, as a block.

1. All seven remote tags exist, and seven GitHub Releases exist from them.
2. Every package's concept DOI resolves to a record whose version is this
   release and whose title names the package.
3. No `FILL AT RELEASE` marker survives in the changelog, the manual, or the
   manuscript.
4. All four manual formats were rendered after the last source commit and none
   contains a placeholder.
5. Every reference manual declares the release version, read back out of the
   PDF.
6. Deposited file md5s match their local originals.
7. Every Zenodo record carries the full four-creator block with no empty
   affiliation. This failed twice at v0.2.0 and was caught only by comparing
   field by field.
8. Every link on the landing page resolves.

---

## What is not covered

Whether the manual's prose correctly describes what the release *does*. Nobody
has executed the manual end to end against a release. The sections most likely
to drift are the ones describing behavior that changed, because they get
written from the `NEWS.md` files rather than from a run. If you want that
assurance, the only way to get it is to follow the manual against a clean
install and see what happens.
