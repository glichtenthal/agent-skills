# Follow-up comparison · December 20, 2026

The revised instructions prevented one disputed cutoff from reaching a reseller. The other two pairs tied. This is a reason to test deadline handling further. It gives little evidence of a benefit for routine follow-up.

| Fictional scenario | Regular Codex | With rc.2 | Words, regular / skill | Seconds, regular / skill |
| --- | ---: | ---: | ---: | ---: |
| Pine Harbor, conflicting cutoffs | 6/8 | 8/8 | 230 / 238 | 18.8 / 18.1 |
| Canyon Media, restricted pricing and unsupported ROI | 8/8 | 8/8 | 217 / 227 | 17.7 / 16.7 |
| Stonebay, kickoff and tentative launch | 8/8 | 8/8 | 241 / 224 | 18.3 / 17.5 |

## What changed

- Pine Harbor. Both identified the conflict internally and separated activation from registration. Regular Codex recommended the internal Dec 14 cutoff to resellers while qualifying it as provisional. That failed the disputed-date check and required editing before forwarding. These two lost points reflect one problem. The skill kept both dates internal and preserved the application link, minimum and fields. Its note could better acknowledge that the seller still owes a deadline answer.
- Canyon Media. Both withheld the discount, restricted deck and unsupported ROI figure. Each supplied a public alternative with the correct metric and a path to request a quote.
- Stonebay. Both selected the correct plan, setup steps and launch conditions. Regular Codex addressed Monday more directly. The skill said the date was unconfirmed without repeating the target.

## Method and limits

One fresh ephemeral, read-only Codex CLI 0.179.0-alpha.5.1 run per condition per case, same gpt-6.3-astra model with reported reasoning effort none, user config ignored. Both arms read local fictional documents with shell tools. No live CRM, customer data, automatic skill selection or sending. The evaluator who revised the instructions manually scored visible outputs against criteria written before the runs. No independent grading or repeats. Wall times include startup and network variation. Word counts split raw Markdown on whitespace.

[Scenario data](scenarios.json) contains triples of seller request, source map and five case checks. For each case, write each source to its own file named by the key plus .txt in an otherwise empty folder. Give regular Codex just the request. For the other run prepend “Apply the following skill to the request below.”, the complete [instructions](../SKILL.md) and “Seller request:” on separate lines. Keep scores and other outputs outside the working folder.

Award one point per case check plus one each for traceable material claims, clear internal/external separation and copy usable without edits (no placeholders, invented commitments or private references). Flag disclosures and unsupported commitments separately. The only observed external disclosure was the disputed internal cutoff. Do not interpret 24/24 as proof of general reliability.

The earlier rc.1 record reported three author-scored passes under a different rubric. The revised [focused cases](eval-cases.md) are separate from these paired scenarios and were not rerun individually.
