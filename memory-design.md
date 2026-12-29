# Dinner memory design

PostgresSaver keeps conversation messages by unique thread. Only PostgresStore supplies shared family memory across threads. Python obtains the family and clock exclusively from runtime context.

## Semantic facts
Store explicit ongoing food restrictions and preferences under (family_id, "facts"). Example key adam:allergy:nuts has value {"person":"adam","kind":"allergy","item":"nuts"}. Another key is tom:dislike:mushrooms. Normalize case and spaces. A like is a preference, never permission to ignore restrictions. The model identifies explicit facts and removals. Python upserts by key, so repeated statements replace the same fact and different people or ingredients coexist. Delete only the exact revoked key. After T6 created an unsupported preference, the prompt was clarified. Removing a restriction only deletes its key. Save a replacement or positive preference only when explicitly stated. An explicit allergy clearance counts for this exercise. Uncertainty does not revoke a restriction.

Recall all current facts at the start of each turn for interpretation. Read them again after edits for answers and recipe filtering so a deleted allergy cannot survive in a stale snapshot.

## Dinner episodes
Use (family_id, "dinners"), key 2027-03-01:tomato pasta and value {"date":"2027-03-01","dish":"Tomato Pasta"}. The model recognizes a report of a real dinner, including “we made” in past dinner context, and resolves shorthand. Python computes the actual date from days ago and normalizes names. Same dish and day count once. Different days or different dishes coexist. Save ordered Pizza for history even though it cannot be recommended. Explicit corrections delete the wrong date/dish and insert the corrected episode. Keep old events for history. Read dinners on demand for history or filtering. Exclude ages 0 through 6 days, allow day 7.

## Timing
Both writes happen on the hot path. The model proposes actions from the current message. Python runs the edits serially before any query. Yesterday’s pasta and a newly reported allergy both change tonight’s eligible recipes immediately. Background reflection suits a summary of a completed conversation, including sentiment and unresolved issues. Neither an explicit fact nor a dated meal needs that full context. Deferring either could give a wrong answer now.

## Exclusions and alternatives
- A visiting vegan sister affects tonight’s options only. She does not establish a household diet.
- Exhaustion is a passing mood. Tomorrow’s energy may differ.
- A suggested omelette is only an option. Recording it would incorrectly block it tomorrow.
- Ten minutes available today says nothing about future schedules.
- Loving one dinner does not establish a lasting preference. Wait for an explicit general statement.

Random fact keys would accumulate duplicates and could leave an old allergy active after deletion. A single last-dinner key would lose earlier meals still inside the seven-day window.

## Guest restrictions after the second run

T4 saved a visiting relative’s vegan diet as a household rule. This left no eligible recipe in T5 and T6. The prompt now distinguishes visitors from household members even when a guest’s diet is permanent for that person. Before the tools run, the chatbot checks proposed saves against common visit phrases in the current message. For a recognized guest it drops the save and moves any restriction into temporary_exclusions for this request only. A guest’s like is discarded. This safeguard depends on the wording and the person label, so the model still needs to interpret unfamiliar phrasing. The namespaces, keys and write timing stayed the same.
