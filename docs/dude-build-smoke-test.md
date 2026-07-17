# Dude Build Smoke Test

## Purpose

The Build Agent implements the smallest coherent repository change that satisfies an approved objective. It inspects the repository, follows existing conventions, and records verification results for review.

## Workflow

Work begins only after the objective and requirements are approved. The Build Agent makes the approved changes on a dedicated branch or local patch, then submits them in a draft pull request for review and later validation. It does not merge changes directly.
