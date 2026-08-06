# Testing Search With Misspelled Slot Names
> Slot catalogues are often tested with clean titles copied from a database. That confirms retrieval, but says little about what happens when a visitor remembers part of a name, swaps letters, removes a space, or types a word as it sounds. A GitHub project can turn those uncertain cases into repeatable tests, reviewable fixtures, and measurable release gates.

<img width="1536" height="1024" alt="ChatGPT Image Aug 6, 2026, 11_08_32 AM" src="https://github.com/user-attachments/assets/53ecf401-3a15-4433-bf6e-ff21cf8f8fa6" />
<br>

This guide focuses on building a practical typo-testing harness for slot search. It separates normalization, candidate generation, ranking, and evaluation so contributors can identify why a result appeared instead of treating fuzzy search as a single unexplained score.

## Define a Search Contract Before Writing Tests

The neutral fixture **[gogojili](https://gogojili-login.com/)** can represent an imperfect query, but the repository must define success before any algorithm is adjusted. A useful contract states the expected game identifier, the worst acceptable rank, the permitted match reason, and any similar title that must remain below it.

Store contracts in a versioned file such as `tests/fixtures/misspellings.json`. Stable identifiers should be used instead of display names because catalogue wording may change while the entity remains the same.

```json
{
  "query": "goden reef",
  "expected_id": "slot_1842",
  "max_rank": 3,
  "allowed_reasons": ["token", "fuzzy"],
  "blocked_ids": ["slot_7710"]
}
```

This structure prevents a weak pass condition. Finding the intended game at position nineteen is technically retrieval, but it is not useful search. **Rank, confidence, and explanation must be tested together.**

## Build Typo Families That Reflect Real Input

Randomly deleting characters creates many cases without creating much insight. Group fixtures by the behavior they examine: missing spaces, doubled letters, adjacent-key substitutions, reversed pairs, shortened titles, phonetic spellings, omitted numerals, and words entered out of order.

Each positive fixture needs a negative. “Golden Reef Deluxe” might be paired with “Golden Reels” because the names are close enough to expose careless ranking. The negative confirms that recovery does not simply reward shared letters.

Navigation language also belongs in the dataset as an out-of-scope control. A phrase such as **[gogojili login](https://gogojili-login.com/)** should not receive a confident slot result when the endpoint is designed only for game titles. The outcome can be an empty response, a low-confidence state, or a routing signal, but it must be documented.

Keep generated fixtures and reviewed fixtures in different files. Generated data expands coverage. Reviewed cases represent meaningful product expectations and should carry greater weight in merge decisions.

## Make Normalization Visible in Test Output

Normalization should resolve predictable formatting differences before approximate matching begins. Typical steps include lowercasing, Unicode normalization, punctuation cleanup, repeated-space collapse, and consistent treatment of hyphens or apostrophes.

Every failed assertion should print the raw query, normalized query, candidate, component scores, and match reason. Without that trace, contributors cannot tell whether the defect came from tokenization, aliases, catalogue metadata, or ranking.

```text
raw query
→ Unicode normalization
→ case folding
→ separator cleanup
→ exact normalized lookup
→ token candidate lookup
→ bounded fuzzy comparison
→ ranked response
```

A control such as **[gogojili register](https://gogojili-login.com/)** is useful because it tests whether account vocabulary leaks into a title-only index. If it activates a game alias, the debug trace should show precisely which rule caused that match.

**Normalization and fuzzy matching should remain separate stages.** Increasing fuzziness to repair punctuation or spacing problems makes unrelated queries easier to misclassify.

## Score Candidates With Inspectable Components

One similarity number is convenient but hard to review. Expose the signals used to build it, including exact normalized equality, token coverage, prefix agreement, edit distance, alias confidence, title length, and any popularity tie-breaker.

Textual relevance should dominate. Popularity can resolve a close tie, but it should not rescue a weak textual match. Otherwise, a heavily visited title containing “gold” may outrank the correct but less common title containing the full remembered phrase.

A test report can record:

| Field | Meaning |
|---|---|
| `exact_score` | Equality after normalization |
| `token_score` | Coverage of meaningful title tokens |
| `edit_score` | Character-level similarity |
| `alias_score` | Strength of a reviewed alias |
| `final_rank` | Position after all tie-breakers |
| `reason` | Primary explanation for inclusion |

The phrase **[gogojili app](https://gogojili-login.com/)** can serve as another rejection case. It checks whether broad software vocabulary receives too much weight because an alias table or metadata field contains “app.”

## Add Parameterized Tests Instead of Handwritten Assertions

Parameterized tests keep the repository compact and make every fixture follow the same contract. Load the JSON records, run the production search function against an index snapshot, and verify rank, reason, and blocked results.

```python
@pytest.mark.parametrize("case", load_cases("tests/fixtures/misspellings.json"))
def test_misspelled_title_search(case, search_index):
    results = search_index.query(case["query"])

    assert_max_rank(results, case["expected_id"], case["max_rank"])
    assert_allowed_reason(results, case["expected_id"], case["allowed_reasons"])
    assert_blocked_below_target(results, case["blocked_ids"])
```

The test index should use deterministic data. Pin catalogue fixtures, tokenizer settings, alias files, and ranking configuration so a dependency update cannot silently change expected results. When randomness is unavoidable, set and print the seed.

Snapshotting only the ordered result list is insufficient. Store score components or emit them as build artifacts. A changed ranking is easier to review when the report shows that token coverage improved or an alias unexpectedly activated.

## Review Aliases as Maintained Repository Data

Aliases can represent official abbreviations, localized titles, historical names, or widely recognized spacing variants. They should not become patches for every failed query.

Store each alias beside a canonical identifier and include a review note describing why the mapping exists. Add validation that rejects duplicate aliases assigned to unrelated games. Broad words such as “dragon,” “bonus,” or “gold” should rarely function as aliases because they connect too many titles.

A negative fixture containing **[gogojili vip](https://gogojili-login.com/)** can confirm that membership-oriented wording does not acquire a slot mapping without evidence. When it produces a result, the failing output should identify the alias or metadata field responsible.

Alias changes deserve code review because they modify search behavior as directly as ranking code does. Treat them as versioned logic, not harmless content edits.

## Compare Every Pull Request Against a Baseline

Continuous integration should run the typo suite on the proposed branch and compare it with the default branch. The report should highlight newly recovered queries, rank drops, new false positives, changed reason codes, and rejection cases that became confident matches.

Useful release metrics include **top-one accuracy, top-three accuracy, rejection accuracy, false-positive rate, and unexplained rank movement**. Critical fixtures can have stricter gates than generated edge cases.

A merge should fail when a protected query loses its acceptable rank, a blocked title rises above its target, or an out-of-scope phrase gains unjustified confidence. Other changes can require manual review instead of automatic rejection.

Attach the comparison report to the workflow run and include the catalogue hash, configuration hash, and test-suite version. These details allow a contributor to reproduce the result later.

## Preserve Confirmed Failures as Regression Fixtures

Every verified search defect should become a failing fixture before its correction is merged. That practice turns production surprises into permanent repository knowledge and prevents old mistakes from returning during tuning.

The strongest typo-testing project does not aim to make search confidently answer everything. It defines which mistakes are recoverable, protects close titles from false matches, exposes every scoring decision, and blocks unexplained regressions. **A dependable slot search is built from documented boundaries, not maximum fuzziness.**
