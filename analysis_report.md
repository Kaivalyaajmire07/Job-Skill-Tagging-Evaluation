# Skill-tagging model review

## What I checked
I reviewed all 50 job descriptions against the supplied 54-skill list. I treated skills described as required, needed, used every day, or part of the core role as required. Skills introduced with “plus”, “bonus”, or “nice to have” were marked optional. An optional skill counts as a relevant prediction when the model includes it, but leaving it out is not counted as a missed required skill. General phrases such as “good communication matters” were not treated as skills unless a specific approved skill was named.

I normalized clear spelling and abbreviation variants: Node → Node.js, Postgres → PostgreSQL, Excel → Microsoft Excel, JS → JavaScript, ML → Machine Learning, and Financial Modeling → Financial Modelling. I did not treat broader terms such as “API” as equivalent to “REST APIs”. A tag also had to belong to the approved skill list and be supported by that particular description.

## Results
Across 50 descriptions, the model produced 200 tags. **171 were correct (85.5%) and 29 were wrong (14.5%).** The descriptions contained 177 required-skill instances; the model missed 26 (14.7%), giving **85.3% required-skill recall**. It captured every required skill in 30 of the 50 descriptions. Correct optional tags were accepted as relevant, but optional omissions were not counted as failures.

## Three failure patterns
1. **Generic soft-skill additions:** The model adds broad skills that are not actually requested. Examples: JD001 adds Teamwork, JD003 adds Leadership, and JD031 adds Communication.
2. **Unrelated or unsupported additions:** The model sometimes inserts a skill unrelated to the role or outside the approved vocabulary. Examples: JD004 adds SAP, JD007 adds Kubernetes, JD018 adds Blockchain, and JD023 adds “API”, which is not an approved tag and is not a precise substitute for REST APIs.
3. **Missing required skills:** The model leaves out skills clearly stated in the description. Examples: JD002 misses React; JD010 misses HR Operations and Interviewing; JD043 misses PostgreSQL and REST APIs.

## First fix I would make
I would add a controlled skill-extraction step that only permits tags from the approved list, maps known aliases to one canonical skill, and checks the description for every explicitly required skill before returning the final tags. Optional skills should be labelled separately from required skills.

I would test the change on the same 50 descriptions and a separate held-out set. Compare tag precision and required-skill recall with the current baseline (85.5% and 85.3%). Also inspect the false-positive and missed-skill counts by role. The fix is useful only if it reduces unsupported tags without lowering required-skill recall.

## Notes
These labels are a manual review based on the wording in the supplied synthetic descriptions. Some descriptions say “we need someone who knows” rather than using the word “required”; I treated those as required. This is a consistent review rule, but borderline wording can still involve judgement.
