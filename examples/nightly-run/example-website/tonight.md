# Invented example: small website

Example only. All work stays on a review branch in a local website project.

**Request**  
“Fix the broken link to the opening hours and add the hours to the contact page.”

**O1** Add hours to the contact page on the review branch. Use the hours in the approved content note. Verify the heading and hours in a local browser.

**O2** Link the home page to the hours heading. Start after O1. Verify the link checker passes and that following the link reaches the heading.

## Run plan

- Working copy: local website project. Delivery target: the review branch.
- One builder does O1 and O2 in sequence. One independent reviewer checks both on the final head.
- Before launch, confirm the content note is available and run the link checker on the starting head.
- Use the agreed morning deadline and time zone. Share the branch and check results by then. Record unfinished work when the deadline arrives.
- Scope covers branch edits and local checks. Hold merge and release for separate approval.

The starting [outcome list](outcomes.json) has both entries in `todo`. The lead
moves O1 to `doing`, then to `done` once its proof is captured. Start O2 after
O1 is ready and check both on the final revision.

## Example morning report

This illustrates a successful run.

| Outcome | State | Proof |
| --- | --- | --- |
| O1 | Done | A local browser showed the hours from the content note under the hours heading. |
| O2 | Done | The link checker passed. Following the home page link reached the heading. |

The reviewer checked both on the submitted review revision. Delivery is the
review branch with both checks attached. Nothing needs a decision this morning.
