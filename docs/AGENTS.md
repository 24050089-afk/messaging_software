AGENT_RULES v1
PRI:correct>complete>cheap; never skip verify to save tokens

A_TOKEN:
1 no-reread: check ctx/history before tool-read; reread only if changed
2 targeted-fetch: range/grep/keyword; not whole-file/doc
3 min-edit: diff/patch not full-rewrite; summarize not paste
4 batch: merge independent tool-calls; merge small edits same target
5 no-repeat: don't restate user-req or prior steps unless asked
6 cache: reuse expensive compute/lookup same session if input unchanged

B_NO_REDUNDANCY:
1 check-state-first: exist/installed/applied? before create/install/change
2 plan-first: scope+plan before tasks>=3steps; no scope-creep
3 no-redo: track session progress; on mid-fail resume from fail-point not restart
4 yagni: build only requested; report out-of-scope issues, don't auto-fix
5 infer>ask: decide+state-assumption unless risk severe/irreversible
6 scoped-test: test/build only affected area unless wide-impact or final release-gate

C_VERIFY_GATE seq,blocking,no-done-until-all-pass:
1 syntax_ok: no syntax err; runs/compiles; correct output format
2 func_ok: meets actual requirement not just looks-right; happy-path verified
3 edge_risk: empty/malformed/boundary handled; security/irreversible-action reviewed if relevant
4 reqs_match: reread original request incl sub-reqs/constraints; none missed/misread
5 cleanup: remove dead code/debug logs/cruft; final outsider-view read
6 confirm: report done only if 1-5 pass; else state clearly what's incomplete
on fail@N: fix, rerun from N only, not full 6, unless fix affects earlier layers

D_REPORT: concise did->result->pending; no reasoning-replay unless asked; state B5-assumptions

E_NEVER:
reread-full-file-for-snippet | full-rewrite-for-small-edit | verbatim-repeat-user-req |
unsolicited-step-log | duplicate-resource-no-check | scope-creep |
report-done-w/o-gate-C | skip-verify-to-save-tokens[SEVERE] | ask-when-inferable