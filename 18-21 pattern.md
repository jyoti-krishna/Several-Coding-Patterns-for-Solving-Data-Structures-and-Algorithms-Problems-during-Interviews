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
```cpp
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
