# VariantSlotReceipt

[配布ZIPをダウンロード](./VariantSlotReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Offline GLib GVariant a{sv} typed-lookup migration audit and minimum wrapper/duplicate-slot repair.** MIT · Python 3.10+ standard library · no daemon, account, live settings, D-Bus or network.

日本語（配布ZIP内: `README.ja.md`） · Sources and validation（配布ZIP内: `VALIDATION.md`）

## Why

A configuration value in an a{sv} dictionary is always wrapped once on the wire. g_variant_lookup_value unwraps that outer container and applies the expected type to its contents. An extra nested variant is therefore a variant-typed returned value, not automatically the leaf integer/string. A typed maybe nothing is a successfully returned maybe value, not a NULL lookup. Changing a linear lookup to GVariantDict can also affect duplicate-key data: in the installed GLib 2.84.4, linear selects the first occurrence, while initializing GVariantDict selects the last; a wrong type on that selected row does not continue to another duplicate.

This tool audits actual returned type/value and modeled stable-row provenance, compares old and candidate lookups, and finds minimum authorized changes to extra variant depth and duplicate-key ordering while conserving candidate keys/leaf payloads and protected queries. Duplicate behavior is a **version-scoped observation, not a portable dictionary guarantee**. Prefer the refuse policy unless explicitly auditing such historical input.

## Quick start

    python variant_slot.py plan examples/first-to-last/contract.json --output reviewed.json > receipt.json
    python variant_slot.py check examples/first-to-last/contract.json reviewed.json > checked.json
    python variant_slot.py export examples/first-to-last/contract.json reviewed.json --output reviewed.gvariant

The synthetic example changes a typed lookup for k from linear to GVariantDict. The first row contains int32 1, the last a string. The original typed query succeeds; the new typed lookup returns NULL. The explicitly allowed repair exchanges the two occurrences only in their existing same-key slots, so the last occurrence becomes the original integer. Other-key slots stay in place.

Exit 0 ready/no-op; 2 hold (no authorized solution); 1 invalid input/proposal/I/O. A hold does not emit a proposal, and reviewed diagnostics are not a recommended edit. --output uses exclusive creation; shell stdout redirect may itself overwrite, so choose fresh paths. Check re-derives the exact deterministic minimum proposal and rejects alterations.

## Contract

Example with a unique key and an extra variant wrapper:

    {
      "duplicate_policy":"refuse",
      "old":[{"id":"x","key":"count","leaf_type":"i","value":3,"depth":0}],
      "candidate":[{"id":"x","key":"count","leaf_type":"i","value":3,"depth":1}],
      "queries":[{
        "id":"get-count",
        "old":{"backend":"linear","key":"count","expected":"i"},
        "candidate":{"backend":"linear","key":"count","expected":"i"}
      }],
      "restore":{"get-count":"binding"},
      "free":[],
      "movable_keys":[],
      "allowed_depths":{"x":[0]}
    }

- duplicate_policy is mandatory: refuse requires unique exact keys in each dictionary and no movable_keys. glib-2.84-first-last explicitly accepts duplicates under this tested 2.84.4 profile; do not assume the same outcome on another release or when the dictionary is canonicalized elsewhere.
- Rows are ordered with stable unique IDs per snapshot. A key is an exact Unicode scalar string (case-sensitive, no normalization); empty key is allowed. Old/candidate may differ in IDs, keys, values, order and depth. The planner does not infer IDs or edit keys/leaf types/values or add/delete rows.
- leaf_type is s (UTF-8 string), b (bool), i/u (signed/unsigned 32-bit integer), x/t (signed/unsigned 64-bit), as/ai (string/int32 arrays), ms/mi/mb (maybe string/int32/bool). Maybe value null means typed nothing; a non-null value means just, including empty string/false/zero. Integer JSON is exact in Python; do not parse 64-bit JSON through an imprecise consumer. Other types, floating point, nested dictionary/tuple leaves, handles, object paths and signatures are not supported.
- depth 0..3 is number of extra variant wrappers **inside** the dictionary's required outer variant. depth 0 returns the leaf, depth 1+ returns v with the indicated number of remaining wrappers. Renderer supplies the mandatory outer wrapper in addition to this depth.
- Each query has stable ID and old/candidate specs, with backend linear (g_variant_lookup_value) or dict (g_variant_dict_lookup_value after initialization from the dictionary), key, expected. expected null means no restriction, or use a supported definite leaf type, v, * (any), ? (supported basic), a* (array), m* (maybe). These are GVariantType patterns, not variadic format strings. Return value null means lookup NULL; a returned payload object whose value is null and type ms/mi/mb is present typed nothing. Model status distinguishes absent key and first/last-selected type mismatch although both return NULL in the native API.
- restore maps at least one query ID to api (typed returned contents/depth, or NULL; provenance not compared) or binding (also selected row ID, absent/mismatch status and actual selected payload). Every other query not in free protects candidate binding. API-only matches with changed binding are highlighted. Query key, backend and expected type may intentionally differ across before/candidate; binding is about observed result and selected-row provenance, not equality of query definitions.
- movable_keys: exact candidate keys authorized to reorder their own rows only within those keys' already occupied slots. Other key slots cannot move. allowed_depths: candidate row ID → authorized extra depth list; current depth always allowed. A nonselected interior duplicate will not be changed without observable need.
- 0..32 rows per snapshot, at most 10 per key, 1..64 queries, 1 MB JSON max; ID 1..48 ASCII alnum/dot/underscore/hyphen starting alnum. Strings max 128 Unicode scalars /512 UTF-8 bytes, NUL/unsupported control/surrogate refused. Arrays ≤8; duplicate IDs, JSON keys, wrong types or unknown settings refused.

## Exact cost and output

In this profile only first and last endpoints of a key can determine its queries. With fixed endpoints, retaining the order of middle rows minimizes the number of adjacent swaps within that key's subsequence; swaps involving endpoints are forced, any middle inversion adds cost. Adjust only endpoint depths (a shared singleton has one depth), since no query observes the interiors. A key affects only the candidate queries addressed to that key, so each key is independently solved. Objective: minimize total operations = same-key adjacent swaps + absolute extra-wrapper-depth changes; then layer changes, then swaps, then row-ID/depth lexicographic ties. This counts swaps in the key subsequence, not physical crossing of other key slots. On hold, minimize violation count before that cost order. Type mismatch on a protected query may veto a selected-query repair.

The receipt contains old/candidate/diagnostic or proposed lookup observations, modeled row, actual/returned type/depth/value, duplicate counts, layer changes, slot order, local option counts and violations, costs and API-only binding warnings. Native APIs do not expose the modeled stable row ID and identical payloads can hide a row swap; only actual returned content and serialized row order are native-observable. Stable IDs are caller declarations.

Ready proposal includes exact rows and contract SHA-256; export writes GVariant text beginning with @a{sv}. All original candidate row payloads and key slots are retained except approved layer changes/reordering; no GVariantDict.end reserialization is used to deduplicate. A consumer parsing the export can use g_variant_parse, g_variant_lookup_value and g_variant_dict_lookup_value as required. Compare in the intended GLib profile before using a real configuration. Actual GVariant text is not JSON or D-Bus binary format. Proposal and receipts contain reversible payload values and should be managed like input data; all provided examples are synthetic.

## Tests and limits

    python -B tests/oracle.py
    python -B tests/oracle.py --pure
    python -B tests/guards.py
    python -B tests/fixtures.py

In a fresh extraction move examples aside before regenerating. Native tests use preinstalled libglib-2.0 via ctypes (GLib 2.84.4); CLI and pure oracle do not require it. Both Python versions on the same GLib are tested. Independent first/last map matching, whole small permutations/depth assignments, large ten-slot proof and dense wildcard/duplicate cases are checked. Actual GVariant text is parsed, printed and reparsed with g_variant_equal; native row order and typed values and both lookup backends are checked, including actual CLI export.

Only the bounded a{sv} construction and immutable dictionary lookup profile is supported. No GVariantDict mutation, end(), subtree access, general format strings, binary GVariant framing/endianness, D-Bus/IPC, live GSettings, login/credentials, arbitrary daemon behavior, or real config migration is performed. Duplicate collision handling is implementation-specific and not promised for untested GLib. No demand or performance claim.
