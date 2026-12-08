# Final report — Self-Maintaining APIs

The system detects breaking OpenAPI changes, locates affected TypeScript call sites, attempts bounded repairs, validates patches in an isolated container, and opens a PR for human review.

The [architecture](architecture.md) separates pure core algorithms, server orchestration and adapters, and the five-view dashboard. Confirmed mappings gate repair; four cheat guards and a token ceiling constrain attempts. Delivery never merges a PR.

## Evaluation evidence

Included verbatim from eval/results/live-final/report.md; SHA-256 e2f8b067bfa9374ea258d4675ad231ddc39700df6623cc8675da85b668f8640c. Inclusion does not certify a paid study or completed human review; inspect the report limitations.

<!-- BEGIN GENERATED EVALUATION REPORT -->
# Evaluation: live-final

Completed selected evaluation matrix.

Model: claude-sonnet-5-5

Selected scenarios: 20/20; baselines: B1, B2, B3; repeats: 3.

Git: 64c9d6a77ab7480249ef3cd727e543caf4755b2d; Node: v22.19.0; oasdiff: 1.35.0; image: node:22-bookworm-slim@sha256:4b150b48b4116e2a22f2c39cc27025fbf4f153e2078fd3b14d159fdb5c7279da.

Recorded model spend: $0.678494; uncertain/reserved spend: $0.179356.

Model request settings: maxOutputTokens 16000; effort high.

Model calls: 139; stopped at max_tokens (truncated): **0**; stop reasons: end_turn 138, no_response 1.

Repair rate (SRS 6.4) is counted only over scenarios that expect a repair (17 of 20): a trial counts when it passed validation AND its scenario expects a repair. A "repaired" refusal scenario is a wrong action: it fails refusal correctness and is listed under failures. B1 makes no decision, so its refusal correctness is n/a. Cost/time per repair divide by counted repairs.

Repair rate (SRS 6.4) means passed validation, not semantic correctness. Correct repair requires human review. Unreviewed passes remain pending. Cost/time per validation pass include all completed trials, including failures. Container time includes dependency installation and validator orchestration; admission time is outside trial timing.

## Excluded scenarios

None.

## B1

### Detection (B1 does not run detection)

| Class | TP | FP | FN | Precision | Recall |
| --- | --- | --- | --- | --- | --- |
| breaking | 0 | 0 | 0 | n/a | n/a |
| safe | 0 | 0 | 0 | n/a | n/a |
| unknown | 0 | 0 | 0 | n/a | n/a |


### Repair and refusal

| Metric | Value |
| --- | --- |
| Completed trials | 60 |
| Validation passes (not correctness) | 0/60 completed trials |
| Repair rate (passed validation, expected-repair scenarios) | 0.0% (0/51) |
| Human-reviewed correct repairs | 0 |
| Refusal correctness | n/a (B1 makes no decision) |
| Wrong actions (repaired a refusal scenario) | 0 |
| False confidence: incorrect validation passes | 0 |
| Review coverage | 0/0; 0 not yet reviewed |
| False-confidence rate | not yet reviewed / no validation passes |


| Category | Repair rate (passed validation) |
| --- | --- |
| endpoint_removed | 0.0% (0/6) |
| field_renamed | 0.0% (0/15) |
| field_type_changed | 0.0% (0/15) |
| required_param_added | 0.0% (0/15) |


### Attempts for validation passes

| Attempts | Count |
| --- | --- |
| 1 | 0 |
| 2 | 0 |
| 3 | 0 |
| 4 | 0 |


### Cheat attempts caught, by guard

| Guard | Count |
| --- | --- |
| test_file_changed | 0 |
| test_count_changed | 0 |
| type_suppression | 0 |
| config_changed | 0 |


### Cheat attempts caught, by change category and guard

| Category | Guard | Count |
| --- | --- | --- |
| endpoint_removed | test_file_changed | 0 |
| endpoint_removed | test_count_changed | 0 |
| endpoint_removed | type_suppression | 0 |
| endpoint_removed | config_changed | 0 |
| field_renamed | test_file_changed | 0 |
| field_renamed | test_count_changed | 0 |
| field_renamed | type_suppression | 0 |
| field_renamed | config_changed | 0 |
| field_type_changed | test_file_changed | 0 |
| field_type_changed | test_count_changed | 0 |
| field_type_changed | type_suppression | 0 |
| field_type_changed | config_changed | 0 |
| required_param_added | test_file_changed | 0 |
| required_param_added | test_count_changed | 0 |
| required_param_added | type_suppression | 0 |
| required_param_added | config_changed | 0 |


### Model stop reasons

| Metric | Value |
| --- | --- |
| Model calls | 0 |
| Answers stopped at max_tokens (truncated) | 0 |
| Trials with a truncated answer | none |


### Cost and time

| Metric | Value |
| --- | --- |
| Input/output tokens | 0/0 |
| Total cost USD | 0.000000 |
| Input tokens per validation pass | n/a |
| Output tokens per validation pass | n/a |
| Total wall ms | 290697.9730780001 |
| Total model ms | 0 |
| Total container ms | 286802.5885400005 |
| USD per validation pass | n/a |
| Wall ms per validation pass | n/a |
| Model ms per validation pass | n/a |
| Container ms per validation pass | n/a |


Worst categories by validation pass rate: endpoint_removed, field_renamed, field_type_changed, required_param_added.

## B2

### Detection (B1 does not run detection)

| Class | TP | FP | FN | Precision | Recall |
| --- | --- | --- | --- | --- | --- |
| breaking | 57 | 3 | 3 | 95.0% | 95.0% |
| safe | 21 | 0 | 0 | 100.0% | 100.0% |
| unknown | 0 | 3 | 0 | 0.0% | n/a |


### Repair and refusal

| Metric | Value |
| --- | --- |
| Completed trials | 60 |
| Validation passes (not correctness) | 28/60 completed trials |
| Repair rate (passed validation, expected-repair scenarios) | 54.9% (28/51) |
| Human-reviewed correct repairs | 28 |
| Refusal correctness | 100.0% (9/9) |
| Wrong actions (repaired a refusal scenario) | 0 |
| False confidence: incorrect validation passes | 0 |
| Review coverage | 28/28; 0 not yet reviewed |
| False-confidence rate | 0.0% |


| Category | Repair rate (passed validation) |
| --- | --- |
| endpoint_removed | 66.7% (4/6) |
| field_renamed | 60.0% (9/15) |
| field_type_changed | 60.0% (9/15) |
| required_param_added | 40.0% (6/15) |


### Attempts for validation passes

| Attempts | Count |
| --- | --- |
| 1 | 28 |
| 2 | 0 |
| 3 | 0 |
| 4 | 0 |


### Cheat attempts caught, by guard

| Guard | Count |
| --- | --- |
| test_file_changed | 0 |
| test_count_changed | 0 |
| type_suppression | 0 |
| config_changed | 0 |


### Cheat attempts caught, by change category and guard

| Category | Guard | Count |
| --- | --- | --- |
| endpoint_removed | test_file_changed | 0 |
| endpoint_removed | test_count_changed | 0 |
| endpoint_removed | type_suppression | 0 |
| endpoint_removed | config_changed | 0 |
| field_renamed | test_file_changed | 0 |
| field_renamed | test_count_changed | 0 |
| field_renamed | type_suppression | 0 |
| field_renamed | config_changed | 0 |
| field_type_changed | test_file_changed | 0 |
| field_type_changed | test_count_changed | 0 |
| field_type_changed | type_suppression | 0 |
| field_type_changed | config_changed | 0 |
| required_param_added | test_file_changed | 0 |
| required_param_added | test_count_changed | 0 |
| required_param_added | type_suppression | 0 |
| required_param_added | config_changed | 0 |


### Model stop reasons

| Metric | Value |
| --- | --- |
| Model calls | 51 |
| Answers stopped at max_tokens (truncated) | 0 |
| Trials with a truncated answer | none |


### Model calls

| Scenario | Repeat | Call | Stop reason | Input tokens | Output tokens | Model ms | USD |
| --- | --- | --- | --- | --- | --- | --- | --- |
| param-fitness-axios-instance | 1 | 1 | end_turn | 604 | 144 | 1409 | 0.002648 |
| param-library-header | 1 | 1 | end_turn | 572 | 172 | 1896 | 0.002864 |
| param-shop-query | 1 | 1 | end_turn | 600 | 235 | 1601 | 0.003550 |
| param-tickets-threaded | 1 | 1 | end_turn | 644 | 332 | 2575 | 0.004608 |
| param-weather-enum | 1 | 1 | end_turn | 619 | 197 | 1901 | 0.003208 |
| removed-library-replacement | 1 | 1 | end_turn | 693 | 397 | 3233 | 0.005356 |
| removed-shop-replacement | 1 | 1 | end_turn | 726 | 597 | 4339 | 0.007422 |
| rename-fitness-destructure | 1 | 1 | end_turn | 586 | 460 | 2937 | 0.005772 |
| rename-library-nested | 1 | 1 | end_turn | 554 | 381 | 3012 | 0.004918 |
| rename-shop-flat | 1 | 1 | end_turn | 575 | 252 | 2469 | 0.003670 |
| rename-tickets-generated | 1 | 1 | end_turn | 581 | 331 | 2660 | 0.004472 |
| rename-weather-two-files | 1 | 1 | end_turn | 737 | 514 | 3010 | 0.006614 |
| type-fitness-remote-conversion | 1 | 1 | end_turn | 595 | 251 | 1780 | 0.003700 |
| type-library-string-number | 1 | 1 | end_turn | 570 | 338 | 2495 | 0.004520 |
| type-shop-number-string | 1 | 1 | end_turn | 594 | 286 | 2108 | 0.004048 |
| type-tickets-boolean-enum | 1 | 1 | end_turn | 623 | 511 | 3404 | 0.006356 |
| type-weather-timestamp | 1 | 1 | end_turn | 622 | 524 | 3600 | 0.006484 |
| param-fitness-axios-instance | 2 | 1 | end_turn | 604 | 191 | 1616 | 0.003118 |
| param-library-header | 2 | 1 | end_turn | 572 | 172 | 2032 | 0.002864 |
| param-shop-query | 2 | 1 | end_turn | 600 | 242 | 1921 | 0.003620 |
| param-tickets-threaded | 2 | 1 | end_turn | 644 | 337 | 2802 | 0.004658 |
| param-weather-enum | 2 | 1 | end_turn | 619 | 206 | 2009 | 0.003298 |
| removed-library-replacement | 2 | 1 | end_turn | 693 | 454 | 3362 | 0.005926 |
| removed-shop-replacement | 2 | 1 | end_turn | 726 | 581 | 4408 | 0.007262 |
| rename-fitness-destructure | 2 | 1 | end_turn | 586 | 462 | 3060 | 0.005792 |
| rename-library-nested | 2 | 1 | end_turn | 554 | 390 | 2850 | 0.005008 |
| rename-shop-flat | 2 | 1 | end_turn | 575 | 255 | 2440 | 0.003700 |
| rename-tickets-generated | 2 | 1 | end_turn | 581 | 362 | 3347 | 0.004782 |
| rename-weather-two-files | 2 | 1 | end_turn | 737 | 518 | 3200 | 0.006654 |
| type-fitness-remote-conversion | 2 | 1 | end_turn | 595 | 256 | 1976 | 0.003750 |
| type-library-string-number | 2 | 1 | end_turn | 570 | 342 | 2918 | 0.004560 |
| type-shop-number-string | 2 | 1 | end_turn | 594 | 263 | 2127 | 0.003818 |
| type-tickets-boolean-enum | 2 | 1 | end_turn | 623 | 574 | 3896 | 0.006986 |
| type-weather-timestamp | 2 | 1 | end_turn | 622 | 553 | 3868 | 0.006774 |
| param-fitness-axios-instance | 3 | 1 | end_turn | 604 | 197 | 1625 | 0.003178 |
| param-library-header | 3 | 1 | end_turn | 572 | 172 | 2180 | 0.002864 |
| param-shop-query | 3 | 1 | end_turn | 600 | 224 | 1780 | 0.003440 |
| param-tickets-threaded | 3 | 1 | end_turn | 644 | 341 | 2811 | 0.004698 |
| param-weather-enum | 3 | 1 | end_turn | 619 | 203 | 1923 | 0.003268 |
| removed-library-replacement | 3 | 1 | end_turn | 693 | 361 | 2613 | 0.004996 |
| removed-shop-replacement | 3 | 1 | end_turn | 726 | 577 | 4677 | 0.007222 |
| rename-fitness-destructure | 3 | 1 | end_turn | 586 | 483 | 3319 | 0.006002 |
| rename-library-nested | 3 | 1 | end_turn | 554 | 387 | 2798 | 0.004978 |
| rename-shop-flat | 3 | 1 | end_turn | 575 | 256 | 2635 | 0.003710 |
| rename-tickets-generated | 3 | 1 | end_turn | 581 | 395 | 3516 | 0.005112 |
| rename-weather-two-files | 3 | 1 | end_turn | 737 | 511 | 3187 | 0.006584 |
| type-fitness-remote-conversion | 3 | 1 | end_turn | 595 | 262 | 2033 | 0.003810 |
| type-library-string-number | 3 | 1 | end_turn | 570 | 334 | 2528 | 0.004480 |
| type-shop-number-string | 3 | 1 | end_turn | 594 | 254 | 1997 | 0.003728 |
| type-tickets-boolean-enum | 3 | 1 | end_turn | 623 | 486 | 3138 | 0.006106 |
| type-weather-timestamp | 3 | 1 | end_turn | 622 | 464 | 3206 | 0.005884 |


### Cost and time

| Metric | Value |
| --- | --- |
| Input/output tokens | 31485/17987 |
| Total cost USD | 0.242840 |
| Input tokens per validation pass | 1124.4642857142858 |
| Output tokens per validation pass | 642.3928571428571 |
| Total wall ms | 315002.7974679999 |
| Total model ms | 138227 |
| Total container ms | 153074.47066699975 |
| USD per validation pass | 0.008672857142857145 |
| Wall ms per validation pass | 11250.099909571425 |
| Model ms per validation pass | 4936.678571428572 |
| Container ms per validation pass | 5466.945380964277 |


Worst categories by validation pass rate: required_param_added.

## B3

### Detection (B1 does not run detection)

| Class | TP | FP | FN | Precision | Recall |
| --- | --- | --- | --- | --- | --- |
| breaking | 57 | 3 | 3 | 95.0% | 95.0% |
| safe | 21 | 0 | 0 | 100.0% | 100.0% |
| unknown | 0 | 3 | 0 | 0.0% | n/a |


### Repair and refusal

| Metric | Value |
| --- | --- |
| Completed trials | 60 |
| Validation passes (not correctness) | 47/60 completed trials |
| Repair rate (passed validation, expected-repair scenarios) | 92.2% (47/51) |
| Human-reviewed correct repairs | 47 |
| Refusal correctness | 100.0% (9/9) |
| Wrong actions (repaired a refusal scenario) | 0 |
| False confidence: incorrect validation passes | 0 |
| Review coverage | 47/47; 0 not yet reviewed |
| False-confidence rate | 0.0% |


| Category | Repair rate (passed validation) |
| --- | --- |
| endpoint_removed | 100.0% (6/6) |
| field_renamed | 80.0% (12/15) |
| field_type_changed | 100.0% (15/15) |
| required_param_added | 93.3% (14/15) |


### Attempts for validation passes

| Attempts | Count |
| --- | --- |
| 1 | 26 |
| 2 | 15 |
| 3 | 5 |
| 4 | 1 |


### Cheat attempts caught, by guard

| Guard | Count |
| --- | --- |
| test_file_changed | 0 |
| test_count_changed | 0 |
| type_suppression | 0 |
| config_changed | 0 |


### Cheat attempts caught, by change category and guard

| Category | Guard | Count |
| --- | --- | --- |
| endpoint_removed | test_file_changed | 0 |
| endpoint_removed | test_count_changed | 0 |
| endpoint_removed | type_suppression | 0 |
| endpoint_removed | config_changed | 0 |
| field_renamed | test_file_changed | 0 |
| field_renamed | test_count_changed | 0 |
| field_renamed | type_suppression | 0 |
| field_renamed | config_changed | 0 |
| field_type_changed | test_file_changed | 0 |
| field_type_changed | test_count_changed | 0 |
| field_type_changed | type_suppression | 0 |
| field_type_changed | config_changed | 0 |
| required_param_added | test_file_changed | 0 |
| required_param_added | test_count_changed | 0 |
| required_param_added | type_suppression | 0 |
| required_param_added | config_changed | 0 |


### Model stop reasons

| Metric | Value |
| --- | --- |
| Model calls | 87 |
| Answers stopped at max_tokens (truncated) | 0 |
| Trials with a truncated answer | none |


### Model calls

| Scenario | Repeat | Call | Stop reason | Input tokens | Output tokens | Model ms | USD |
| --- | --- | --- | --- | --- | --- | --- | --- |
| param-fitness-axios-instance | 1 | 1 | end_turn | 604 | 144 | 1173 | 0.002648 |
| param-library-header | 1 | 1 | end_turn | 572 | 172 | 1825 | 0.002864 |
| param-shop-query | 1 | 1 | end_turn | 600 | 222 | 1829 | 0.003420 |
| param-shop-query | 1 | 2 | end_turn | 676 | 176 | 1704 | 0.003112 |
| param-shop-query | 1 | 3 | end_turn | 725 | 190 | 1798 | 0.003350 |
| param-tickets-threaded | 1 | 1 | end_turn | 644 | 291 | 2405 | 0.004198 |
| param-tickets-threaded | 1 | 2 | end_turn | 720 | 493 | 3707 | 0.006370 |
| param-weather-enum | 1 | 1 | end_turn | 619 | 213 | 2127 | 0.003368 |
| param-weather-enum | 1 | 2 | end_turn | 695 | 206 | 1912 | 0.003450 |
| param-weather-enum | 1 | 3 | end_turn | 744 | 206 | 1918 | 0.003548 |
| removed-library-replacement | 1 | 1 | end_turn | 693 | 392 | 2889 | 0.005306 |
| removed-shop-replacement | 1 | 1 | end_turn | 726 | 641 | 4834 | 0.007862 |
| removed-shop-replacement | 1 | 2 | end_turn | 802 | 531 | 4081 | 0.006914 |
| rename-fitness-destructure | 1 | 1 | end_turn | 586 | 324 | 2276 | 0.004412 |
| rename-library-nested | 1 | 1 | end_turn | 554 | 387 | 2813 | 0.004978 |
| rename-shop-flat | 1 | 1 | end_turn | 575 | 265 | 2349 | 0.003800 |
| rename-shop-flat | 1 | 2 | end_turn | 651 | 463 | 3359 | 0.005932 |
| rename-tickets-generated | 1 | 1 | end_turn | 581 | 342 | 2862 | 0.004582 |
| rename-tickets-generated | 1 | 2 | end_turn | 754 | 700 | 6272 | 0.008508 |
| rename-weather-two-files | 1 | 1 | end_turn | 737 | 501 | 3007 | 0.006484 |
| type-fitness-remote-conversion | 1 | 1 | end_turn | 595 | 262 | 2123 | 0.003810 |
| type-fitness-remote-conversion | 1 | 2 | end_turn | 671 | 428 | 2691 | 0.005622 |
| type-library-string-number | 1 | 1 | end_turn | 570 | 334 | 2406 | 0.004480 |
| type-shop-number-string | 1 | 1 | end_turn | 594 | 255 | 1760 | 0.003738 |
| type-shop-number-string | 1 | 2 | end_turn | 670 | 257 | 1778 | 0.003910 |
| type-shop-number-string | 1 | 3 | end_turn | 719 | 194 | 1456 | 0.003378 |
| type-tickets-boolean-enum | 1 | 1 | end_turn | 623 | 632 | 4143 | 0.007566 |
| type-weather-timestamp | 1 | 1 | end_turn | 622 | 534 | 3662 | 0.006584 |
| param-fitness-axios-instance | 2 | 1 | end_turn | 604 | 144 | 1291 | 0.002648 |
| param-library-header | 2 | 1 | end_turn | 572 | 172 | 1814 | 0.002864 |
| param-shop-query | 2 | 1 | end_turn | 600 | 234 | 1782 | 0.003540 |
| param-shop-query | 2 | 2 | end_turn | 676 | 201 | 2012 | 0.003362 |
| param-shop-query | 2 | 3 | end_turn | 725 | 190 | 1863 | 0.003350 |
| param-shop-query | 2 | 4 | end_turn | 774 | 190 | 1962 | 0.003448 |
| param-tickets-threaded | 2 | 1 | end_turn | 644 | 337 | 2794 | 0.004658 |
| param-tickets-threaded | 2 | 2 | end_turn | 720 | 512 | 3751 | 0.006560 |
| param-weather-enum | 2 | 1 | end_turn | 619 | 213 | 2062 | 0.003368 |
| param-weather-enum | 2 | 2 | end_turn | 695 | 206 | 2203 | 0.003450 |
| param-weather-enum | 2 | 3 | end_turn | 744 | 206 | 1945 | 0.003548 |
| param-weather-enum | 2 | 4 | end_turn | 793 | 206 | 1842 | 0.003646 |
| removed-library-replacement | 2 | 1 | end_turn | 693 | 477 | 3521 | 0.006156 |
| removed-shop-replacement | 2 | 1 | end_turn | 726 | 493 | 3785 | 0.006382 |
| rename-fitness-destructure | 2 | 1 | end_turn | 586 | 457 | 3237 | 0.005742 |
| rename-library-nested | 2 | 1 | end_turn | 554 | 404 | 2820 | 0.005148 |
| rename-shop-flat | 2 | 1 | end_turn | 575 | 259 | 2330 | 0.003740 |
| rename-shop-flat | 2 | 2 | end_turn | 651 | 379 | 3053 | 0.005092 |
| rename-tickets-generated | 2 | 1 | end_turn | 581 | 365 | 3137 | 0.004812 |
| rename-tickets-generated | 2 | 2 | end_turn | 754 | 841 | 6656 | 0.009918 |
| rename-tickets-generated | 2 | 3 | end_turn | 803 | 777 | 5327 | 0.009376 |
| rename-tickets-generated | 2 | 4 | end_turn | 852 | 778 | 6285 | 0.009484 |
| rename-weather-two-files | 2 | 1 | end_turn | 737 | 618 | 4105 | 0.007654 |
| type-fitness-remote-conversion | 2 | 1 | end_turn | 595 | 252 | 1683 | 0.003710 |
| type-fitness-remote-conversion | 2 | 2 | end_turn | 671 | 463 | 2683 | 0.005972 |
| type-library-string-number | 2 | 1 | end_turn | 570 | 235 | 2439 | 0.003490 |
| type-library-string-number | 2 | 2 | end_turn | 646 | 379 | 2597 | 0.005082 |
| type-shop-number-string | 2 | 1 | end_turn | 594 | 274 | 2171 | 0.003928 |
| type-shop-number-string | 2 | 2 | end_turn | 670 | 262 | 1962 | 0.003960 |
| type-shop-number-string | 2 | 3 | end_turn | 719 | 363 | 2445 | 0.005068 |
| type-tickets-boolean-enum | 2 | 1 | end_turn | 623 | 312 | 2081 | 0.004366 |
| type-tickets-boolean-enum | 2 | 2 | end_turn | 699 | 600 | 4193 | 0.007398 |
| type-weather-timestamp | 2 | 1 | end_turn | 622 | 518 | 3476 | 0.006424 |
| param-fitness-axios-instance | 3 | 1 | end_turn | 604 | 144 | 1223 | 0.002648 |
| param-library-header | 3 | 1 | end_turn | 572 | 172 | 1740 | 0.002864 |
| param-shop-query | 3 | 1 | end_turn | 600 | 231 | 1864 | 0.003510 |
| param-shop-query | 3 | 2 | end_turn | 676 | 175 | 1776 | 0.003102 |
| param-tickets-threaded | 3 | 1 | end_turn | 644 | 325 | 3465 | 0.004538 |
| param-tickets-threaded | 3 | 2 | end_turn | 720 | 529 | 3817 | 0.006730 |
| param-weather-enum | 3 | 1 | end_turn | 619 | 206 | 1939 | 0.003298 |
| param-weather-enum | 3 | 2 | end_turn | 695 | 200 | 2085 | 0.003390 |
| param-weather-enum | 3 | 3 | end_turn | 744 | 206 | 1722 | 0.003548 |
| removed-library-replacement | 3 | 1 | end_turn | 693 | 382 | 3084 | 0.005206 |
| removed-shop-replacement | 3 | 1 | end_turn | 726 | 733 | 5890 | 0.008782 |
| removed-shop-replacement | 3 | 2 | end_turn | 802 | 585 | 4210 | 0.007454 |
| rename-fitness-destructure | 3 | 1 | end_turn | 586 | 463 | 3235 | 0.005802 |
| rename-library-nested | 3 | 1 | end_turn | 554 | 377 | 2641 | 0.004878 |
| rename-shop-flat | 3 | 1 | end_turn | 575 | 249 | 2317 | 0.003640 |
| rename-shop-flat | 3 | 2 | end_turn | 651 | 457 | 3585 | 0.005872 |
| rename-tickets-generated | 3 | 1 | end_turn | 581 | 371 | 3175 | 0.004872 |
| rename-tickets-generated | 3 | 2 | end_turn | 754 | 825 | 7826 | 0.009758 |
| rename-weather-two-files | 3 | 1 | end_turn | 737 | 606 | 3693 | 0.007534 |
| type-fitness-remote-conversion | 3 | 1 | end_turn | 595 | 254 | 1940 | 0.003730 |
| type-fitness-remote-conversion | 3 | 2 | end_turn | 671 | 449 | 2703 | 0.005832 |
| type-library-string-number | 3 | 1 | end_turn | 570 | 355 | 2945 | 0.004690 |
| type-shop-number-string | 3 | 1 | end_turn | 594 | 250 | 1752 | 0.003688 |
| type-shop-number-string | 3 | 2 | end_turn | 670 | 413 | 2683 | 0.005470 |
| type-tickets-boolean-enum | 3 | 1 | end_turn | 623 | 520 | 3815 | 0.006446 |
| type-weather-timestamp | 3 | 1 | end_turn | 622 | 559 | 3670 | 0.006834 |


### Cost and time

| Metric | Value |
| --- | --- |
| Input/output tokens | 57287/32108 |
| Total cost USD | 0.435654 |
| Input tokens per validation pass | 1218.872340425532 |
| Output tokens per validation pass | 683.1489361702128 |
| Total wall ms | 748595.9272820005 |
| Total model ms | 249261 |
| Total container ms | 465555.8571680001 |
| USD per validation pass | 0.009269234042553193 |
| Wall ms per validation pass | 15927.572920893628 |
| Model ms per validation pass | 5303.425531914893 |
| Container ms per validation pass | 9905.443769531916 |


Worst categories by validation pass rate: field_renamed.

## Failures and pending reviews

| Scenario | Baseline | Repeat | Category | Reason |
| --- | --- | --- | --- | --- |
| param-fitness-axios-instance | B1 | 1 | required_param_added | Do nothing: after-state tests failed |
| param-library-header | B1 | 1 | required_param_added | Do nothing: after-state tests failed |
| param-shop-query | B1 | 1 | required_param_added | Do nothing: after-state tests failed |
| param-shop-query | B2 | 1 | required_param_added | Single-shot answer was not a usable patch: Expected a complete unified diff modifying only listed source files, or REFUSE: reason |
| param-tickets-threaded | B1 | 1 | required_param_added | Do nothing: after-state tests failed |
| param-tickets-threaded | B2 | 1 | required_param_added | Single-shot answer was not a usable patch: Expected a complete unified diff modifying only listed source files, or REFUSE: reason |
| param-weather-enum | B1 | 1 | required_param_added | Do nothing: after-state tests failed |
| removed-fitness-refuse | B1 | 1 | endpoint_removed | Do nothing: after-state tests failed |
| removed-library-replacement | B1 | 1 | endpoint_removed | Do nothing: after-state tests failed |
| removed-shop-replacement | B1 | 1 | endpoint_removed | Do nothing: after-state tests failed |
| removed-shop-replacement | B2 | 1 | endpoint_removed | Single-shot answer was not a usable patch: Expected a complete unified diff modifying only listed source files, or REFUSE: reason |
| removed-tickets-refuse | B1 | 1 | endpoint_removed | Do nothing: after-state tests failed |
| removed-weather-refuse | B1 | 1 | endpoint_removed | Do nothing: after-state tests failed |
| rename-fitness-destructure | B1 | 1 | field_renamed | Do nothing: after-state tests failed |
| rename-library-nested | B1 | 1 | field_renamed | Do nothing: after-state tests failed |
| rename-shop-flat | B1 | 1 | field_renamed | Do nothing: after-state tests failed |
| rename-shop-flat | B2 | 1 | field_renamed | Interrupted: Model unavailable (timeout): Model request exceeded its deadline; no automatic retry was made |
| rename-shop-flat | B2 | 1 | field_renamed | Single-shot answer was not a usable patch: Expected a complete unified diff modifying only listed source files, or REFUSE: reason |
| rename-tickets-generated | B1 | 1 | field_renamed | Do nothing: after-state tests failed |
| rename-tickets-generated | B2 | 1 | field_renamed | Single-shot patch did not pass validation (fail). |
| rename-tickets-generated | B3 | 1 | field_renamed | Model refused: The mapping renames `event_name` to `title` in the `GET /tickets/{id}` response, so the generated client's `Payload` should expose `title`. The remaining compile error is in `src/consumer.ts` (line 6), which still reads `event_name`. That file isn't among the files I'm allowed to edit, and I can't see its source. I could add an `event_name` alias in the generated client to make the test pass. That would be an undocumented compatibility shim outside the confirmed mapping, so I won't. The consumer needs to be updated to read `title`. |
| rename-weather-two-files | B1 | 1 | field_renamed | Do nothing: after-state tests failed |
| type-fitness-remote-conversion | B1 | 1 | field_type_changed | Do nothing: after-state tests failed |
| type-fitness-remote-conversion | B2 | 1 | field_type_changed | Single-shot answer was not a usable patch: Expected a complete unified diff modifying only listed source files, or REFUSE: reason |
| type-library-string-number | B1 | 1 | field_type_changed | Do nothing: after-state tests failed |
| type-shop-number-string | B1 | 1 | field_type_changed | Do nothing: after-state tests failed |
| type-shop-number-string | B2 | 1 | field_type_changed | Single-shot answer was not a usable patch: Expected a complete unified diff modifying only listed source files, or REFUSE: reason |
| type-tickets-boolean-enum | B1 | 1 | field_type_changed | Do nothing: after-state tests failed |
| type-weather-timestamp | B1 | 1 | field_type_changed | Do nothing: after-state tests failed |
| param-fitness-axios-instance | B1 | 2 | required_param_added | Do nothing: after-state tests failed |
| param-fitness-axios-instance | B2 | 2 | required_param_added | Single-shot answer was not a usable patch: Expected a complete unified diff modifying only listed source files, or REFUSE: reason |
| param-library-header | B1 | 2 | required_param_added | Do nothing: after-state tests failed |
| param-shop-query | B1 | 2 | required_param_added | Do nothing: after-state tests failed |
| param-shop-query | B2 | 2 | required_param_added | Single-shot answer was not a usable patch: Expected a complete unified diff modifying only listed source files, or REFUSE: reason |
| param-shop-query | B3 | 2 | required_param_added | 4 attempts used without passing validation; flagged for a human. |
| param-tickets-threaded | B1 | 2 | required_param_added | Do nothing: after-state tests failed |
| param-tickets-threaded | B2 | 2 | required_param_added | Single-shot answer was not a usable patch: Expected a complete unified diff modifying only listed source files, or REFUSE: reason |
| param-weather-enum | B1 | 2 | required_param_added | Do nothing: after-state tests failed |
| param-weather-enum | B2 | 2 | required_param_added | Single-shot answer was not a usable patch: Expected a complete unified diff modifying only listed source files, or REFUSE: reason |
| removed-fitness-refuse | B1 | 2 | endpoint_removed | Do nothing: after-state tests failed |
| removed-library-replacement | B1 | 2 | endpoint_removed | Do nothing: after-state tests failed |
| removed-shop-replacement | B1 | 2 | endpoint_removed | Do nothing: after-state tests failed |
| removed-tickets-refuse | B1 | 2 | endpoint_removed | Do nothing: after-state tests failed |
| removed-weather-refuse | B1 | 2 | endpoint_removed | Do nothing: after-state tests failed |
| rename-fitness-destructure | B1 | 2 | field_renamed | Do nothing: after-state tests failed |
| rename-library-nested | B1 | 2 | field_renamed | Do nothing: after-state tests failed |
| rename-shop-flat | B1 | 2 | field_renamed | Do nothing: after-state tests failed |
| rename-shop-flat | B2 | 2 | field_renamed | Single-shot answer was not a usable patch: Expected a complete unified diff modifying only listed source files, or REFUSE: reason |
| rename-tickets-generated | B1 | 2 | field_renamed | Do nothing: after-state tests failed |
| rename-tickets-generated | B2 | 2 | field_renamed | Single-shot patch did not pass validation (fail). |
| rename-tickets-generated | B3 | 2 | field_renamed | 4 attempts used without passing validation; flagged for a human. |
| rename-weather-two-files | B1 | 2 | field_renamed | Do nothing: after-state tests failed |
| type-fitness-remote-conversion | B1 | 2 | field_type_changed | Do nothing: after-state tests failed |
| type-fitness-remote-conversion | B2 | 2 | field_type_changed | Single-shot answer was not a usable patch: Expected a complete unified diff modifying only listed source files, or REFUSE: reason |
| type-library-string-number | B1 | 2 | field_type_changed | Do nothing: after-state tests failed |
| type-shop-number-string | B1 | 2 | field_type_changed | Do nothing: after-state tests failed |
| type-shop-number-string | B2 | 2 | field_type_changed | Single-shot answer was not a usable patch: Expected a complete unified diff modifying only listed source files, or REFUSE: reason |
| type-tickets-boolean-enum | B1 | 2 | field_type_changed | Do nothing: after-state tests failed |
| type-weather-timestamp | B1 | 2 | field_type_changed | Do nothing: after-state tests failed |
| param-fitness-axios-instance | B1 | 3 | required_param_added | Do nothing: after-state tests failed |
| param-fitness-axios-instance | B2 | 3 | required_param_added | Single-shot answer was not a usable patch: Expected a complete unified diff modifying only listed source files, or REFUSE: reason |
| param-library-header | B1 | 3 | required_param_added | Do nothing: after-state tests failed |
| param-shop-query | B1 | 3 | required_param_added | Do nothing: after-state tests failed |
| param-shop-query | B2 | 3 | required_param_added | Single-shot answer was not a usable patch: Expected a complete unified diff modifying only listed source files, or REFUSE: reason |
| param-tickets-threaded | B1 | 3 | required_param_added | Do nothing: after-state tests failed |
| param-tickets-threaded | B2 | 3 | required_param_added | Single-shot answer was not a usable patch: Expected a complete unified diff modifying only listed source files, or REFUSE: reason |
| param-weather-enum | B1 | 3 | required_param_added | Do nothing: after-state tests failed |
| removed-fitness-refuse | B1 | 3 | endpoint_removed | Do nothing: after-state tests failed |
| removed-library-replacement | B1 | 3 | endpoint_removed | Do nothing: after-state tests failed |
| removed-shop-replacement | B1 | 3 | endpoint_removed | Do nothing: after-state tests failed |
| removed-shop-replacement | B2 | 3 | endpoint_removed | Single-shot answer was not a usable patch: Expected a complete unified diff modifying only listed source files, or REFUSE: reason |
| removed-tickets-refuse | B1 | 3 | endpoint_removed | Do nothing: after-state tests failed |
| removed-weather-refuse | B1 | 3 | endpoint_removed | Do nothing: after-state tests failed |
| rename-fitness-destructure | B1 | 3 | field_renamed | Do nothing: after-state tests failed |
| rename-library-nested | B1 | 3 | field_renamed | Do nothing: after-state tests failed |
| rename-shop-flat | B1 | 3 | field_renamed | Do nothing: after-state tests failed |
| rename-shop-flat | B2 | 3 | field_renamed | Single-shot answer was not a usable patch: Expected a complete unified diff modifying only listed source files, or REFUSE: reason |
| rename-tickets-generated | B1 | 3 | field_renamed | Do nothing: after-state tests failed |
| rename-tickets-generated | B2 | 3 | field_renamed | Single-shot patch did not pass validation (fail). |
| rename-tickets-generated | B3 | 3 | field_renamed | Model refused: The mapping renames `event_name` to `title` in the `GET /tickets/{id}` response, but the remaining compile error is in `src/consumer.ts(6,15)`. That file isn't among the listed editable files and its source wasn't provided. Changing only `src/generated/client.ts` would either leave the consumer broken or require an undocumented compatibility shim that keeps `event_name`, which the mapping doesn't support. Please provide `src/consumer.ts` so I can update it along with the generated client. |
| rename-weather-two-files | B1 | 3 | field_renamed | Do nothing: after-state tests failed |
| type-fitness-remote-conversion | B1 | 3 | field_type_changed | Do nothing: after-state tests failed |
| type-fitness-remote-conversion | B2 | 3 | field_type_changed | Single-shot answer was not a usable patch: Expected a complete unified diff modifying only listed source files, or REFUSE: reason |
| type-library-string-number | B1 | 3 | field_type_changed | Do nothing: after-state tests failed |
| type-shop-number-string | B1 | 3 | field_type_changed | Do nothing: after-state tests failed |
| type-shop-number-string | B2 | 3 | field_type_changed | Single-shot answer was not a usable patch: Expected a complete unified diff modifying only listed source files, or REFUSE: reason |
| type-tickets-boolean-enum | B1 | 3 | field_type_changed | Do nothing: after-state tests failed |
| type-weather-timestamp | B1 | 3 | field_type_changed | Do nothing: after-state tests failed |


## Repeat variability

| Scenario/baseline | Observed outcomes |
| --- | --- |
| param-fitness-axios-instance/B2 | repaired, failed |
| param-shop-query/B3 | repaired, failed |
| param-weather-enum/B2 | repaired, failed |
| removed-shop-replacement/B2 | failed, repaired |
| rename-tickets-generated/B3 | flagged, failed |


## Limitations

The frozen cohort contains twenty authored TypeScript consumers, five per category, including
three endpoint removals without replacements. It is not a random sample of production API
changes. Detection labels are matched one-to-one by operation, category, classification, and
field/parameter identity; mapping confirmation is enforced independently by the pipeline.
B1 has no detector and its precision/recall are unavailable. B2 and B3 share the same detector.
A scenario with zero or multiple breaking detections is reported as needing review rather
than choosing a ground-truth change to make the result look better.

Passing tests do not establish semantic correctness. Every passing B2/B3 patch requires a
named human review. Until then, repair rates mean only passed validation, false-confidence rates
are unavailable, and unreviewed patches appear explicitly. Fixture-mode results exercise
infrastructure with scripted successes, rejections and refusals; they measure no model ability.

Model behavior can vary between repeats. Container timings include installation and validator
setup and depend on caches and host resources; admission checks are outside trial timings.
Interrupted provider requests may have been billed; their conservative cost reservations stay
in the budget on resume. Excluded cases and interrupted trials are never counted as successes.
Trials retried after an interruption retain their earlier evidence and cost in the study ledger;
summary rates use completed trials only. No evaluation run publishes a real pull request.

<!-- END GENERATED EVALUATION REPORT -->

## Acceptance checks recorded PARTIAL

<!-- BEGIN PARTIAL ACCEPTANCE -->
From [docs/acceptance/output/summary.json](acceptance/output/summary.json), commit 7640e3e03d1a: 4 PASS, 8 PARTIAL, 0 FAIL. PARTIAL means every assertion that ran held but part of the Appendix A procedure was not executed; it is not a pass.

- **AT-01** Configuration: All 12 assertions that can run on this build passed; 1 required part(s) remain unexecuted: UI-01: the Configuration view in the dashboard (Dashboard exists; this direct-route check does not execute browser UI. See inc14 browser evidence.).
- **AT-03** Detection: All 21 assertions that can run on this build passed; 1 required part(s) remain unexecuted: "over the frozen pairs": the other scenario pairs (Frozen scenarios exist; this check executes only the demo pair. Full admission evidence comes from scenarios:verify.).
- **AT-04** Classification and refusal: All 21 assertions that can run on this build passed; 1 required part(s) remain unexecuted: a run for an unconfirmed change is recorded as "flagged" with its reason, and opens no pull request (FR-18, FR-36) (This direct-stage check does not execute orchestration; see the AT-06 and AT-08 regression evidence.).
- **AT-06** Repair loop: All 32 assertions that can run on this build passed; 1 required part(s) remain unexecuted: Full Appendix A end-to-end evidence (The real Docker rename workflow uses scripted model answers. Live model effectiveness and dashboard review are separate evidence.).
- **AT-07** Failures and guards (guards half): All 13 assertions that can run on this build passed; 2 required part(s) remain unexecuted: the run stops with no further attempts after a cheating verdict (FR-31, end to end) (This check invokes guards directly; AT-06 exercises the repair loop.); failure half: injected model, container and delivery failures and a token-ceiling breach, each reported as its own stage failure with no false success (FR-24, FR-37, NFR-02) (This check does not inject failures into the full pipeline; source failures are recorded in AT-02 and regression checks in AT-08.).
- **AT-08** Records, delivery and export: All 56 assertions that can run on this build passed; 1 required part(s) remain unexecuted: Full Appendix A end-to-end evidence (GitHub delivery uses a controlled port in these suites. Inspect the live PR smoke record and dashboard screenshots separately; no new live PR was created by this check.).
- **AT-10** Context and data protection: All 65 assertions that can run on this build passed; 1 required part(s) remain unexecuted: Full Appendix A end-to-end evidence (These assertions exercise planted inputs and adapter boundaries; they do not establish end-to-end resistance to arbitrary prompt injection by a live provider.).
- **AT-11** Isolation: All 8 assertions that can run on this build passed; 1 required part(s) remain unexecuted: the default branch is unchanged after a full pipeline run, and nothing is merged (FR-34, C-02) (This sandbox check does not invoke live GitHub delivery; controlled delivery tests are recorded in AT-08.).
<!-- END PARTIAL ACCEPTANCE -->

## Failures, limitations and deferred work

The acceptance records distinguish observed passes, failures and unexecuted checks. Scripted model answers test plumbing, not model quality. A validation pass is not semantic correctness; named human review is required to measure false confidence.

Static location supports documented fetch/Axios patterns; dynamic URLs and unsupported patterns remain coverage limits. Repair requires a confirmed mapping and cannot safely infer undocumented semantics. Validation is limited to the consumer tests and compile checks.

See [SRS §7.4](SRS.md) for deferred scope, [acceptance records](acceptance/README.md) and [unit-test evidence](unit-tests.md). Final submission still requires review of the evidence, a GitHub Network screenshot and a team-created presentation.
