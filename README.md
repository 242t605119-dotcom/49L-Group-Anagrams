# LeetCode 49 - Group Anagrams

## Problem

Given an array of strings, group the words that are anagrams of each other.

Two strings are anagrams if they contain the same characters with the same frequency, but the order of the characters can be different.

## Example

Input:

```text id="v0p6sq"
strs = ["eat","tea","tan","ate","nat","bat"]
```

Output:

```text id="n3x4kd"
[["bat"],["nat","tan"],["ate","eat","tea"]]
```

## Approach

I use a dictionary to group the anagrams.

For each word, I sort its characters and use the sorted word as a key in the dictionary.

For example:

```text id="qk3w9a"
"eat" → "aet"
"tea" → "aet"
"ate" → "aet"
```

Since they have the same key, they are placed in the same group.

Finally, I return all the groups from the dictionary.

## Complexity

* Time Complexity: `O(n × k log k)`
* Space Complexity: `O(n × k)`

Where `n` is the number of strings and `k` is the maximum length of a string.

## Topics

* Array
* Hash Table
* String
* Sorting

## Language

Python

## Author

T.Nandhini
