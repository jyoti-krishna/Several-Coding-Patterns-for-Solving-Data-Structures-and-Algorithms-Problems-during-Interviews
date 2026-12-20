```markdown
# Additional Coding Patterns (18–21)

---

## Pattern 18: Trie (Prefix Tree)

### Overview
A **Trie** is a tree-like data structure used to store a dynamic set of strings, where keys are usually strings. Each node represents a single character, and paths from the root to a node represent prefixes. It enables $O(L)$ insert, search, and prefix-matching operations (where $L$ is the length of the word), independent of the total number of words stored.

### How to Identify This Pattern
- You need to perform fast **prefix searches** (e.g., autocomplete, spell checker, dictionary lookup).
- Searching for multiple words inside a grid or string simultaneously.
- Problems involving bitwise operations on maximum XOR pairs (bitwise Trie).

### General Template (C++)
    struct TrieNode {
        TrieNode* children[26];
        bool isEndOfWord;

        TrieNode() {
            isEndOfWord = false;
            for (int i = 0; i < 26; i++) children[i] = nullptr;
        }
    };

    class Trie {
        TrieNode* root;
    public:
        Trie() { root = new TrieNode(); }

        void insert(const string& word) {
            TrieNode* curr = root;
            for (char c : word) {
                int idx = c - 'a';
                if (!curr->children[idx]) {
                    curr->children[idx] = new TrieNode();
                }
                curr = curr->children[idx];
            }
            curr->isEndOfWord = true;
        }

        bool search(const string& word) {
            TrieNode* curr = root;
            for (char c : word) {
                int idx = c - 'a';
                if (!curr->children[idx]) return false;
                curr = curr->children[idx];
            }
            return curr->isEndOfWord;
        }

        bool startsWith(const string& prefix) {
            TrieNode* curr = root;
            for (char c : prefix) {
                int idx = c - 'a';
                if (!curr->children[idx]) return false;
                curr = curr->children[idx];
            }
            return true;
        }
    };

### Key LeetCode Problems
1. **[Implement Trie (Prefix Tree) (LeetCode 208)](https://leetcode.com/problems/implement-trie-prefix-tree/)** – Medium
2. **[Design Add and Search Words Data Structure (LeetCode 211)](https://leetcode.com/problems/design-add-and-search-words-data-structure/)** – Medium
3. **[Word Search II (LeetCode 212)](https://leetcode.com/problems/word-search-ii/)** – Hard
4. **[Maximum XOR of Two Numbers in an Array (LeetCode 421)](https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/)** – Medium

### Time & Space Complexity
- **Time Complexity:** $O(L)$ per `insert`, `search`, and `startsWith`, where $L$ is the word/prefix length.
- **Space Complexity:** $O(N \cdot L \cdot \Sigma)$ in the worst case, where $N$ is the number of words, $L$ is the average length, and $\Sigma$ is the alphabet size (26).

---

## Pattern 19: Union Find (Disjoint Set Union)

### Overview
**Union Find** tracks a set of elements partitioned into disjoint (non-overlapping) subsets. With **path compression** and **union by rank/size**, it supports near-constant time operations to connect two elements (`union`) and check if two elements belong to the same connected component (`find`).

### How to Identify This Pattern
- Dynamic connectivity queries ("Are X and Y connected?", "Count connected components").
- Detecting cycles in an **undirected** graph.
- Merging overlapping groups, accounts, or intervals, or building Minimum Spanning Trees (Kruskal's algorithm).

### General Template (C++)
    class UnionFind {
        vector<int> parent, rank;
    public:
        UnionFind(int n) : parent(n), rank(n, 0) {
            iota(parent.begin(), parent.end(), 0);
        }

        int find(int x) {
            if (parent[x] != x) {
                parent[x] = find(parent[x]); // Path compression
            }
            return parent[x];
        }

        bool unite(int x, int y) {
            int px = find(x), py = find(y);
            if (px == py) return false; // Already connected (cycle)

            // Union by rank
            if (rank[px] < rank[py]) swap(px, py);
            parent[py] = px;
            if (rank[px] == rank[py]) rank[px]++;
            return true;
        }
    };

### Key LeetCode Problems
1. **[Redundant Connection (LeetCode 684)](https://leetcode.com/problems/redundant-connection/)** – Medium
2. **[Number of Islands (LeetCode 200)](https://leetcode.com/problems/number-of-islands/)** – Medium
3. **[Accounts Merge (LeetCode 721)](https://leetcode.com/problems/accounts-merge/)** – Medium
4. **[Number of Provinces (LeetCode 547)](https://leetcode.com/problems/number-of-provinces/)** – Medium
5. **[Graph Valid Tree (LeetCode 261)](https://leetcode.com/problems/graph-valid-tree/)** – Medium

### Time & Space Complexity
- **Time Complexity:** $O(\alpha(N))$ amortized per operation (inverse Ackermann function, practically $O(1)$).
- **Space Complexity:** $O(N)$ for the `parent` and `rank` arrays.

---

## Pattern 20: Prefix Sum

### Overview
The **Prefix Sum** pattern precomputes cumulative sums of an array so that any contiguous subarray sum can be calculated in $O(1)$ time using `prefix[r + 1] - prefix[l]`. Combined with a Hash Map, it handles negative numbers and exact-sum subarray queries that Sliding Window cannot.

### How to Identify This Pattern
- Finding the number of contiguous subarrays or longest subarray whose sum equals a target `k` (especially when **negative numbers** are present).
- Multiple range sum queries on an immutable array or 2D matrix.
- Equilibrium index or splitting an array into equal-sum parts.

### General Template (C++)
    int subarraySum(vector<int>& nums, int k) {
        unordered_map<int, int> prefixCount;
        prefixCount[0] = 1; // Base case for subarrays starting at index 0

        int currSum = 0, count = 0;
        for (int num : nums) {
            currSum += num;
            if (prefixCount.count(currSum - k)) {
                count += prefixCount[currSum - k];
            }
            prefixCount[currSum]++;
        }
        return count;
    }

### Key LeetCode Problems
1. **[Subarray Sum Equals K (LeetCode 560)](https://leetcode.com/problems/subarray-sum-equals-k/)** – Medium
2. **[Product of Array Except Self (LeetCode 238)](https://leetcode.com/problems/product-of-array-except-self/)** – Medium
3. **[Contiguous Array (LeetCode 525)](https://leetcode.com/problems/contiguous-array/)** – Medium
4. **[Subarray Sums Divisible by K (LeetCode 974)](https://leetcode.com/problems/subarray-sums-divisible-by-k/)** – Medium
5. **[Range Sum Query - Immutable (LeetCode 303)](https://leetcode.com/problems/range-sum-query-immutable/)** – Easy

### Time & Space Complexity
- **Time Complexity:** $O(N)$ single pass.
- **Space Complexity:** $O(N)$ for the prefix array or hash map.

---

## Pattern 21: Monotonic Stack & Queue

### Overview
A **Monotonic Stack** maintains elements in strictly increasing or decreasing order by popping elements that violate the order whenever a new element arrives. It efficiently solves "next greater/smaller element" and boundary-finding problems in $O(N)$ instead of $O(N^2)$. A **Monotonic Deque** extends this idea to maintain the min/max of a sliding window in $O(1)$ per step.

### How to Identify This Pattern
- You need to find the **next greater**, **next smaller**, **previous greater**, or **previous smaller** element for every item in an array.
- Computing spans, areas, or trapped water bounded by taller/shorter bars.
- Tracking the maximum or minimum element inside a fixed-size sliding window.

### General Template (C++ — Next Greater Element)
    vector<int> nextGreaterElements(vector<int>& nums) {
        int n = nums.size();
        vector<int> res(n, -1);
        stack<int> st; // Stores indices in decreasing order of values

        for (int i = 0; i < n; i++) {
            while (!st.empty() && nums[i] > nums[st.top()]) {
                res[st.top()] = nums[i];
                st.pop();
            }
            st.push(i);
        }
        return res;
    }

### Key LeetCode Problems
1. **[Next Greater Element I (LeetCode 496)](https://leetcode.com/problems/next-greater-element-i/)** – Easy
2. **[Daily Temperatures (LeetCode 739)](https://leetcode.com/problems/daily-temperatures/)** – Medium
3. **[Largest Rectangle in Histogram (LeetCode 84)](https://leetcode.com/problems/largest-rectangle-in-histogram/)** – Hard
4. **[Trapping Rain Water (LeetCode 42)](https://leetcode.com/problems/trapping-rain-water/)** – Hard
5. **[Sliding Window Maximum (LeetCode 239)](https://leetcode.com/problems/sliding-window-maximum/)** – Hard (Monotonic Deque)

### Time & Space Complexity
- **Time Complexity:** $O(N)$ — each element is pushed and popped at most once.
- **Space Complexity:** $O(N)$ for the stack/deque and result array.

```
