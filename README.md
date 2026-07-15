# AI-Use-Case-Design

**1. Business Problem**

Coaching institutes currently identify struggling students reactively — after
final exam marks are in, using the rule-based system built in Project 2. By
then, a full term of learning has already been lost. Teachers have no reliable
way to know, in Week 3 of a 12-week term, which students are drifting toward
failure or disengagement while there's still time to intervene.

Is this AI-solvable? Potentially — but only if the right data exists.
Project 6's feasibility assessment already proved that predicting final
Pass/Fail from final marks is not a real ML problem (it's a deterministic
rule). This use case is different: it targets early-term leading
indicators to predict an outcome that hasn't happened yet, which is a
genuinely predictive — not circular — problem, provided the right inputs are
collected.

**2. Proposed AI Solution**

Use case: A weekly "risk score" for each student during the term, flagging
those likely to fail or disengage, generated early enough for a teacher to act.

Selected AI approach: Supervised binary classification (at-risk / not
at-risk), staged by data maturity:

PhaseApproachTrigger to advancePhase 1 (now)Rule-based system (Project 2)Already in productionPhase 2Logistic Regression on leading indicatorsOnce 500+ student-terms of historical data exist (per Project 6's size floor)Phase 3Gradient-boosted trees (e.g. XGBoost) if Phase 2 shows real signal but leaves accuracy on the tableOnly if justified by a repeat of the Project 6-style feasibility check

Logistic Regression is the deliberate starting point over a more complex model
— it's interpretable, which matters when the output affects how a teacher
treats a real student.

Required data (leading indicators only — must exist before final
marks):


Weekly quiz/formative assessment scores
Assignment submission timeliness
Attendance trend over the term (not a single end-of-term number)
LMS/engagement activity (logins, video completion, forum participation)
Historical outcome labels (did this student ultimately pass/fail) from
prior terms, to train on


Explicitly excluded from features: final exam marks, and anything that is
just a restatement of the target — the exact trap Project 6 identified.

Success metric: Prioritize recall on true at-risk students over

**3. Risks & Ethical Concerns**

Bias and fairness
Features like class, section, or attendance may correlate with socioeconomic
or demographic factors rather than actual ability. A model trained without
fairness checks could systematically flag students from certain backgrounds
more often. Mitigation: run a fairness audit (false positive/negative
rates by subgroup) before deployment, not after.

Label circularity (recurring risk)
Same failure mode as Project 6: if the "leading indicators" turn out to just
be early data leakage from the target (e.g. quiz scores that are 90%
correlated with final marks by design), the model would once again be
learning nothing new. Mitigation: repeat the Project 6 circularity check
on Phase 2 data before trusting any result.

Self-fulfilling prophecy
If a teacher treats a "flagged" student differently — lower expectations,
less engagement — the flag itself can cause the outcome it predicted,
contaminating future training data. Mitigation: frame flags as "needs a
check-in," not a label attached to the student's record, and monitor whether
flagged students who received support actually improved.

Automation bias
Teachers may over-trust the score and stop applying their own judgment,
especially for borderline cases the model gets wrong. Mitigation: the
system should support a human decision, never make one — no automated
notifications to parents, no automatic academic consequences.

Privacy
Engagement/LMS logs are more invasive than a single term's marks. Students
and parents should know this data is being used this way and consent to it.
Mitigation: clear disclosure, data retention limits, and no third-party
sharing of behavioral data.
precision. A missed at-risk student costs a term of intervention time; a
false alarm costs a teacher 10 minutes reviewing a student who turns out to
be fine. The cost asymmetry should drive the metric choice, not accuracy.

**4. Recommendation**

Conditional GO. This use case is worth pursuing, but only once the
required leading-indicator data actually exists in sufficient volume — it is
not viable on the current dataset (same size and label constraints Project 6
already surfaced). Until then, the Project 2 rule-based system remains the
right tool: transparent, immediately deployable, and free of the bias and
privacy risks above.
