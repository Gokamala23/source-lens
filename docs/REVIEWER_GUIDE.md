# Reviewer guide

SourceLens presents text overlap as evidence for a person to review. It does not decide whether plagiarism occurred.

## Pairwise review

Enter the known source and candidate text in the web interface. Review the overall score and band as a triage hint, then inspect each highlighted evidence passage. Offsets are character positions in the submitted text and use half-open intervals: the start is included and the end is excluded.

Check the surrounding paragraphs and source context. A match can come from a quotation, citation, template, common phrase, or required terminology. The score is not a probability, and a low score does not guarantee that no problematic reuse exists.

## Corpus search and ingestion

Corpus search returns candidate passages to help locate likely sources. It is a retrieval step; compare each result with the candidate using the pairwise analyzer before drawing conclusions. The in-memory demonstration index is process-local and resets when the server restarts.

Authenticated workspace ingestion persists documents and job state in PostgreSQL. Reviewer feedback categories distinguish accepted matches, dismissed evidence, proper citations, and common phrases. Feedback records are workspace-scoped and should be treated as review data, not automatically trusted model labels.

## Fair use

Give writers an opportunity to explain context and citations. Apply the institution's own policy and qualified human judgment. Never use a score alone to assign misconduct, infer intent, or impose a penalty.
