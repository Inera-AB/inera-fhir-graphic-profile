# inera-fhir-graphic-profile

The IG Publisher template for Inera's FHIR Implementation Guides: a fork of HL7's base template [`fhir2.base.template`](https://github.com/HL7/ig-template-base2) with Inera's colours, fonts and logo added.

It is a fork, not a template on top of HL7's, so that IGs build the same way until Inera decides otherwise. A template on top of `fhir2.base.template` gets HL7's latest build (`#current`) on every IG build, because HL7 publishes no versions of it, and a change there once numbered every h2 heading `["9"]` without warning. Here, changes from HL7 reach the IGs only when they are merged into this repo and released; see [Take in changes from HL7](#take-in-changes-from-hl7).

## How it works

- New IGs created from [IneraFHIRTemplate](https://github.com/Inera-AB/IneraFHIRTemplate) get the Inera styling from this repo automatically.
- To change the template for all IGs: change this repo, tag `v1.x.y` and move `v1`. Every IG picks it up on its next build, locally and in CI.
- Versions already published keep their look. They are never rebuilt.

## Use it in an IG

An IG points to this repo in `ig.ini`:

```ini
[IG]
ig = fsh-generated/resources/ImplementationGuide-<id>.json
template = https://github.com/Inera-AB/inera-fhir-graphic-profile/tree/v1
```

IG Publisher downloads the template from GitHub on every build. IGs created from IneraFHIRTemplate already have this line.

An IG created before this repo existed has its own copies of the Inera files. To switch it over:

1. In `ig.ini`, set `template = https://github.com/Inera-AB/inera-fhir-graphic-profile/tree/v1`.
2. Delete `input/includes/fragment-css.html`, `input/includes/fragment-header.html` and `input/images/inera*`.
3. If a page links to a logo, change the link to `assets/images/<file>`, for example `assets/images/inera-logo.svg`.
4. Build and check that the header logo and colours are there.

An IG must not have its own `input/includes/fragment-css.html` or `fragment-header.html`. They replace this template's files, and the Inera styling disappears. The IG's `input/includes/menu.xml` is its own and is unaffected.

## Change the styling

1. Make the change on a branch here, in `content/assets/css/inera.css` or another file under [Contents](#contents). The branch name must not contain `/`, because IG Publisher splits the URL on slashes.
2. Test it from an IG: on a branch of the IG, set `template = https://github.com/Inera-AB/inera-fhir-graphic-profile/tree/<your-branch>` in `ig.ini` and build. For a local build you can also use a clone: `template = ../inera-fhir-graphic-profile`. Don't merge that `ig.ini` change in the IG.
3. Raise `version` in `package/package.json`, for example from `1.1.0` to `1.1.1`, and merge the branch to `main`.
4. Tag the release and move `v1` to it:

   ```
   git fetch origin
   git tag -a v1.1.1 -m "v1.1.1" origin/main
   git tag -f v1 origin/main
   git push origin v1.1.1
   git push -f origin v1
   ```

Every IG on `tree/v1` uses the change from its next build.

A change that needs the IGs to change too, such as renamed or moved files, is released as `v2` instead: tag `v2.0.0` and `v2`, and move each IG to `tree/v2` when it is ready.

## Take in changes from HL7

HL7 changes `fhir2.base.template` often, sometimes together with a new IG Publisher release that needs the change. Take in HL7's changes when you raise the IG Publisher version in [fhir-ig-workflows](https://github.com/Inera-AB/fhir-ig-workflows), or when an IG needs something new from the template.

1. Merge HL7's `main`, or a chosen commit, on a branch:

   ```
   git remote add upstream https://github.com/HL7/ig-template-base2   # once
   git fetch upstream main
   git checkout -b hl7-<date> origin/main
   git merge upstream/main
   ```

   Resolve conflicts by keeping Inera's version of the files listed under [Inera's changes](#ineras-changes-to-hl7s-files), and check whether HL7's change to them should be carried over.
2. Open a pull request. Its diff shows what HL7 changed.
3. Test it from an IG (see [Change the styling](#change-the-styling)), or compare the pages with *Test: jämför IG-versioner* in [fhir-portal-test](https://github.com/Inera-AB/fhir-portal-test).
4. Raise `version` in `package/package.json`, merge, tag and move `v1`.

### Inera's changes to HL7's files

Keep these few, so that merges from HL7 stay easy.

| File | Change |
|---|---|
| `README.md` | This file, instead of HL7's |
| `package/package.json` | Template id `inera.fhir.template` and Inera's version. No `base`, since the HL7 files are in this repo |
| `includes/fragment-css.html` | Loads `inera.css` and the favicon. HL7's file is an empty placeholder for this |
| `includes/fragment-header.html` | The Inera logo above the IG's menu. HL7's file is an empty placeholder for this |
| `includes/fragment-pagebegin.html` | `{{label \| join: '' \| escape}}` in the h2 heading prefix, where HL7 has `{{label \| escape}}` and prints `["9"]` (since HL7 commit 2d36135). Take HL7's version once they have fixed it |
| `.gitignore` | Also ignores the index files IG Publisher writes when the template is loaded from a local folder |

Inera's own files are `content/assets/css/inera.css` and the `inera-*` images in `content/assets/images/`.

## Contents

| Path | What it is |
|---|---|
| `package/package.json` | Template id `inera.fhir.template` and its version |
| `includes/`, `layouts/`, `liquid/`, `content/`, `scripts/`, `translations/`, `config.json` | HL7's base template, with the changes listed above |
| `includes/fragment-css.html` | Loads `inera.css` and the favicon |
| `includes/fragment-header.html` | The Inera logo above the IG's menu |
| `includes/fragment-pagebegin.html` | A copy of the base template's file with one fix: h2 headings were numbered `["9"]` instead of `9`. Delete it once `fhir2.base.template` is fixed |
| `content/assets/css/inera.css` | Colours, fonts and layout |
| `content/assets/images/` | Logos and favicon. The header uses `inera-logo-header.svg`. IG pages can use the others as `assets/images/<file>`: `inera-logo.svg`, `inera-logo-official.svg`, `inera-logo-negative.svg` and `inera-logo.png` |

## Scripts and trust

HL7's base template runs scripts (`scripts/ant.xml` and XSLT) during the build, so this template does too. IG Publisher only runs a template's scripts without asking if the template is on HL7's list of trusted templates, and this one isn't. IG Publisher 3.0.4, which the IGs build with, only checks this on HL7's own auto-build. Newer IG Publisher versions also check it in other builds and stop unless they are run with `-trust-template <template>`, where `<template>` is the `template` line in `ig.ini`, or `-trust-template all`. Add that to [fhir-ig-workflows](https://github.com/Inera-AB/fhir-ig-workflows) when its IG Publisher version is raised past 3.0.4, if the build asks for it.

Inera's own additions are CSS, HTML fragments and images only. Keep it that way: changes to scripts come from HL7.
