Grid Search – Algorithm
Step 1: Read Input
Get grid G of size R × C
Get pattern P of size r × c
Step 2: Traverse Grid

For each possible starting row:

i from 0 to R - r
Step 3: Find First Row Match

In each row G[i], find all positions where:

G[i].substring(j, j+c) == P[0]
Step 4: Verify Full Pattern

For each valid starting column j:

Check every row of the pattern:
G[i + k].substring(j, j+c) == P[k]

for all k = 0 to r-1

Step 5: Return Result
If all rows match → return "YES"
If no match found after full search → return "NO"
Pseudocode
for i = 0 to R - r:
    for each occurrence of P[0] in G[i] at position j:
        match = true

        for k = 0 to r-1:
            if G[i+k][j:j+c] != P[k]:
                match = false
                break

        if match:
            return "YES"

return "NO"
Complexity
Time: O(R × C × r)
Space: O(1)
