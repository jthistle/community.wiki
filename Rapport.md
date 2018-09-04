# Rapport

Rapport is a measure of how many interactions a [[person]] has had with another, and how well these interactions went. Bad interactions reduce rapport, positive interactions increase it. Rapport is **not** a measure of how well someone gets on with another, rather a measure of how well someone knows someone else.

Rapport is stored by each person for every other person they've ever interacted with, and is a decimal between -1 and 1. Given people A and B, A will have rapport with B, and B will have rapport with A, but the values may be different.

Rapport also influences how likely someone is to interact with someone else, so if someone has had a lot of arguments with someone else, they will be less inclined to talk to them again.

Rapport decays by a value set in the [[config]] file every season. It is also used to decide who someone is 'friends' with. The 'friends' display in the inspector doesn't include [[family]], but a person can still have rapport with family members, and often does.