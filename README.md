
# Exp-11 - IMPLEMENTATION OF HUFFMAN CODING
--- 

### Designed By : RITHIKA K 
### Register No : 212225040343
## Aim
To implement Huffman coding to compress data using Python.

## Software Required
- Anaconda (Python 3.7 or later)
- Jupyter Notebook (optional, for running `HUFFMAN CODING.ipynb`)
---
## Algorithm
1. **Count Character Frequencies:** Scan the input string and calculate the frequency of occurrence for each character.
2. **Create Leaf Nodes:** Create a tree node for every unique character along with its frequency, and sort the nodes in ascending order of frequency.
3. **Build the Huffman Tree:** Repeatedly extract the two nodes with the lowest frequencies, combine them into a new internal node whose frequency is the sum of the two children, and insert the new node back into the sorted list until only one root node remains.
4. **Assign Binary Codes:** Traverse the Huffman tree from the root to the leaves, assigning `0` for left branches and `1` for right branches to build each character's prefix-free binary code.
5. **Encode & Display Output:** Print each character and its corresponding Huffman code, and encode the input string using the generated codes.

---

## Program

```python
## Designed By: RITHIKA K
## Register No: 21225040343
# Step 1: Get the input string
input_string = "Rithika K"  # Example input string
# Step 2: Calculate frequency of each character in the input string
frequency = {}
for char in input_string:
    if char in frequency:
        frequency[char] += 1
    else:
        frequency[char] = 1
# Step 3: Create tree nodes
nodes = [[char, freq] for char, freq in frequency.items()]
# Step 4: Main function to implement Huffman coding
while len(nodes) > 1:
    # Sort nodes based on frequency
    nodes = sorted(nodes, key=lambda x: x[1])

    # Pick two smallest nodes
    left = nodes.pop(0)
    right = nodes.pop(0)

    # Create a new node with combined frequency
    new_node = [[left, right], left[1] + right[1]]
    nodes.append(new_node)

# The final node is the Huffman tree
huffman_tree = nodes[0]
# Step 5: Generate Huffman codes
huffman_codes = {}

def generate_codes(tree, code=""):
    if isinstance(tree[0], str):  # If it's a leaf node
        huffman_codes[tree[0]] = code
    else:  # If it's an internal node, recurse
        generate_codes(tree[0][0], code + "0")
        generate_codes(tree[0][1], code + "1")

generate_codes(huffman_tree)
# Step 6: Print the characters and their Huffman codes
print("Character | Huffman Code")
print("-------------------------")
for char, code in huffman_codes.items():
    print(f"    {char}    |    {code}")

```

---

## OUTPUT

<img width="187" height="143" alt="image" src="https://github.com/user-attachments/assets/e212253c-a96f-4190-9a56-11f6a475c159" />


## RESULT
Thus the huffman coding was implemented to compress the data using python programming.
