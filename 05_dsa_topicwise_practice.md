# 📊 DSA Topic-Wise Practice Questions (40 per Topic)

> **For**: Senior Backend Developer (7+ yrs) — Interview Prep  
> **Language**: Java  
> **Strategy**: Focus on patterns, not memorization

---

# 🔢 TOPIC 1: Arrays & Strings (40 Questions)

## Easy (Q1–Q15)
| # | Problem | Pattern | Difficulty |
|---|---|---|---|
| 1 | Two Sum | HashMap lookup | ⭐ |
| 2 | Best Time to Buy and Sell Stock | Sliding window / Kadane | ⭐ |
| 3 | Contains Duplicate | HashSet | ⭐ |
| 4 | Valid Anagram | Character frequency array | ⭐ |
| 5 | Reverse String | Two pointers | ⭐ |
| 6 | Merge Sorted Array | Two pointers from end | ⭐ |
| 7 | Move Zeroes | Two pointers (read/write) | ⭐ |
| 8 | Plus One | Array math (carry) | ⭐ |
| 9 | Single Number | XOR bit manipulation | ⭐ |
| 10 | Intersection of Two Arrays II | HashMap counting | ⭐ |
| 11 | Valid Palindrome | Two pointers | ⭐ |
| 12 | Majority Element | Boyer-Moore Voting | ⭐ |
| 13 | Remove Duplicates from Sorted Array | Two pointers | ⭐ |
| 14 | Search Insert Position | Binary Search | ⭐ |
| 15 | Maximum Subarray (Kadane's) | Dynamic Programming / Greedy | ⭐ |

## Medium (Q16–Q32)
| # | Problem | Pattern | Difficulty |
|---|---|---|---|
| 16 | Three Sum | Sort + Two pointers | ⭐⭐ |
| 17 | Container With Most Water | Two pointers (greedy) | ⭐⭐ |
| 18 | Product of Array Except Self | Prefix/Suffix products | ⭐⭐ |
| 19 | Longest Substring Without Repeating Chars | Sliding window + HashSet | ⭐⭐ |
| 20 | Group Anagrams | HashMap (sorted key) | ⭐⭐ |
| 21 | Next Permutation | Two pointers + reverse | ⭐⭐ |
| 22 | Rotate Array | Reverse technique | ⭐⭐ |
| 23 | Spiral Matrix | Simulation (boundaries) | ⭐⭐ |
| 24 | Set Matrix Zeroes | In-place marking | ⭐⭐ |
| 25 | Longest Palindromic Substring | Expand from center | ⭐⭐ |
| 26 | 4Sum | Sort + Two pointers (k-sum) | ⭐⭐ |
| 27 | Jump Game | Greedy (max reach) | ⭐⭐ |
| 28 | Merge Intervals | Sort + merge | ⭐⭐ |
| 29 | Sort Colors (Dutch National Flag) | Three pointers | ⭐⭐ |
| 30 | Subarray Sum Equals K | Prefix sum + HashMap | ⭐⭐ |
| 31 | Find All Anagrams in a String | Sliding window + freq array | ⭐⭐ |
| 32 | Minimum Size Subarray Sum | Sliding window | ⭐⭐ |

## Hard (Q33–Q40)
| # | Problem | Pattern | Difficulty |
|---|---|---|---|
| 33 | Trapping Rain Water | Two pointer / Stack | ⭐⭐⭐ |
| 34 | Median of Two Sorted Arrays | Binary Search | ⭐⭐⭐ |
| 35 | First Missing Positive | Cyclic Sort | ⭐⭐⭐ |
| 36 | Longest Consecutive Sequence | HashSet | ⭐⭐⭐ |
| 37 | Minimum Window Substring | Sliding window (shrink) | ⭐⭐⭐ |
| 38 | Largest Rectangle in Histogram | Stack | ⭐⭐⭐ |
| 39 | Sliding Window Maximum | Deque (monotonic) | ⭐⭐⭐ |
| 40 | Count of Smaller Numbers After Self | Merge sort / BIT | ⭐⭐⭐ |

### 🔑 Key Solutions (Arrays)

**Two Sum (HashMap approach):**
```java
public int[] twoSum(int[] nums, int target) {
    Map<Integer, Integer> map = new HashMap<>();
    for (int i = 0; i < nums.length; i++) {
        int complement = target - nums[i];
        if (map.containsKey(complement)) {
            return new int[]{map.get(complement), i};
        }
        map.put(nums[i], i);
    }
    return new int[]{};
}
// Time: O(n), Space: O(n)
```

**Sliding Window — Longest Substring Without Repeating:**
```java
public int lengthOfLongestSubstring(String s) {
    Set<Character> set = new HashSet<>();
    int left = 0, maxLen = 0;
    for (int right = 0; right < s.length(); right++) {
        while (set.contains(s.charAt(right))) {
            set.remove(s.charAt(left++)); // shrink window
        }
        set.add(s.charAt(right));
        maxLen = Math.max(maxLen, right - left + 1);
    }
    return maxLen;
}
// Time: O(n), Space: O(min(n, charset))
```

**Trapping Rain Water (Two Pointers):**
```java
public int trap(int[] height) {
    int left = 0, right = height.length - 1;
    int leftMax = 0, rightMax = 0, water = 0;
    while (left < right) {
        if (height[left] < height[right]) {
            leftMax = Math.max(leftMax, height[left]);
            water += leftMax - height[left];
            left++;
        } else {
            rightMax = Math.max(rightMax, height[right]);
            water += rightMax - height[right];
            right--;
        }
    }
    return water;
}
// Time: O(n), Space: O(1)
```

---

# 🔗 TOPIC 2: Linked List (40 Questions)

## Easy (Q1–Q15)
| # | Problem | Pattern |
|---|---|---|
| 1 | Reverse Linked List | Iterative / Recursive |
| 2 | Merge Two Sorted Lists | Two pointer merge |
| 3 | Linked List Cycle | Slow & Fast pointers |
| 4 | Remove Nth Node From End | Two pointers (gap N) |
| 5 | Middle of the Linked List | Slow & Fast |
| 6 | Delete Node (given only the node) | Copy next |
| 7 | Palindrome Linked List | Reverse half + compare |
| 8 | Intersection of Two Linked Lists | Length diff / two pointers |
| 9 | Remove Duplicates from Sorted List | Linear scan |
| 10 | Add Two Numbers | Carry simulation |
| 11 | Convert List to Binary | Traverse and build |
| 12 | Remove All Elements with Value | Sentinel head |
| 13 | Get Kth from Last | Two pointers |
| 14 | Is Linked List a Cycle (return start) | Floyd's algorithm |
| 15 | Swap Nodes in Pairs | Pointer manipulation |

## Medium (Q16–Q32)
| # | Problem | Pattern |
|---|---|---|
| 16 | Reorder List (L0→Ln→L1→Ln-1...) | Find mid + reverse + merge |
| 17 | Add Two Numbers II | Stack or reverse |
| 18 | Copy List with Random Pointer | HashMap / interleave |
| 19 | Flatten a Multilevel Doubly Linked List | Stack / recursion |
| 20 | Rotate List | Find length + circular |
| 21 | Partition List | Two dummy lists |
| 22 | Remove Duplicates from Sorted List II | Sentinel + skip |
| 23 | Sort List (Merge Sort) | Top-down / Bottom-up |
| 24 | Insertion Sort List | Build sorted portion |
| 25 | Odd Even Linked List | Split and merge |
| 26 | Split Linked List in Parts | Calculate part sizes |
| 27 | Linked List Components | HashSet lookup |
| 28 | Next Greater Node in Linked List | Stack |
| 29 | Design Linked List | Implementation |
| 30 | LRU Cache | HashMap + Doubly Linked List |
| 31 | Swap Pairs Recursively | Recursion |
| 32 | Remove Zero-Sum Consecutive Nodes | Prefix sum |

## Hard (Q33–Q40)
| # | Problem | Pattern |
|---|---|---|
| 33 | Merge k Sorted Lists | Min-Heap / Divide & Conquer |
| 34 | Reverse Nodes in k-Group | Iterative k reversal |
| 35 | LFU Cache | HashMap + Doubly Linked List + Freq Map |
| 36 | Design Browser History | Doubly Linked List |
| 37 | Linked List in Binary Tree | Recursion + KMP |
| 38 | All O(1) Data Structure | HashMap + DLL |
| 39 | Design Skiplist | Multi-level linked list |
| 40 | Reverse in Groups of K with Remainder | Modified k-group |

### 🔑 Key Solutions (Linked List)

**Reverse Linked List:**
```java
public ListNode reverseList(ListNode head) {
    ListNode prev = null, curr = head;
    while (curr != null) {
        ListNode next = curr.next;
        curr.next = prev;
        prev = curr;
        curr = next;
    }
    return prev;
}
```

**Detect Cycle Start (Floyd's):**
```java
public ListNode detectCycle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) {
            ListNode start = head;
            while (start != slow) {
                start = start.next;
                slow = slow.next;
            }
            return start;
        }
    }
    return null;
}
```

**Merge K Sorted Lists (Min-Heap):**
```java
public ListNode mergeKLists(ListNode[] lists) {
    PriorityQueue<ListNode> pq = new PriorityQueue<>(Comparator.comparingInt(a -> a.val));
    for (ListNode l : lists) if (l != null) pq.add(l);
    
    ListNode dummy = new ListNode(0), curr = dummy;
    while (!pq.isEmpty()) {
        ListNode node = pq.poll();
        curr.next = node;
        curr = curr.next;
        if (node.next != null) pq.add(node.next);
    }
    return dummy.next;
}
// Time: O(N logK), Space: O(K)
```

---

# 🌳 TOPIC 3: Trees & BST (40 Questions)

| # | Problem | Pattern | Difficulty |
|---|---|---|---|
| 1 | Inorder Traversal | Recursion / Stack | ⭐ |
| 2 | Preorder Traversal | Recursion / Stack | ⭐ |
| 3 | Postorder Traversal | Recursion / Two Stacks | ⭐ |
| 4 | Level Order Traversal (BFS) | Queue | ⭐ |
| 5 | Maximum Depth of Binary Tree | DFS | ⭐ |
| 6 | Symmetric Tree | Mirror recursion | ⭐ |
| 7 | Invert Binary Tree | Recursion | ⭐ |
| 8 | Path Sum | DFS | ⭐ |
| 9 | Same Tree | Recursion | ⭐ |
| 10 | Minimum Depth | BFS / DFS | ⭐ |
| 11 | Validate BST | Inorder / Range check | ⭐⭐ |
| 12 | Kth Smallest in BST | Inorder + counter | ⭐⭐ |
| 13 | LCA of Binary Tree | DFS | ⭐⭐ |
| 14 | LCA of BST | Use BST property | ⭐ |
| 15 | Binary Tree Zigzag Level Order | BFS + flag | ⭐⭐ |
| 16 | Construct Tree from Preorder + Inorder | Recursion + HashMap | ⭐⭐ |
| 17 | Flatten Binary Tree to Linked List | Morris / Stack | ⭐⭐ |
| 18 | Binary Tree Right Side View | BFS (last of each level) | ⭐⭐ |
| 19 | Count Complete Tree Nodes | Binary search on levels | ⭐⭐ |
| 20 | Diameter of Binary Tree | DFS + global max | ⭐ |
| 21 | Balanced Binary Tree | DFS bottom-up | ⭐ |
| 22 | Convert Sorted Array to BST | Recursion (mid) | ⭐ |
| 23 | Populating Next Right Pointers | Level BFS | ⭐⭐ |
| 24 | Sum Root to Leaf Numbers | DFS + accumulate | ⭐⭐ |
| 25 | Binary Tree Maximum Path Sum | DFS + global max | ⭐⭐⭐ |
| 26 | Serialize and Deserialize Tree | BFS / Preorder | ⭐⭐⭐ |
| 27 | Vertical Order Traversal | BFS + TreeMap | ⭐⭐⭐ |
| 28 | Delete Node in BST | Find successor | ⭐⭐ |
| 29 | Trim BST | Recursion | ⭐⭐ |
| 30 | All Paths Root to Leaf | DFS backtracking | ⭐⭐ |
| 31 | House Robber III | DFS + DP | ⭐⭐ |
| 32 | Binary Tree Cameras | DFS greedy | ⭐⭐⭐ |
| 33 | Recover BST (Two nodes swapped) | Inorder + detect swap | ⭐⭐⭐ |
| 34 | Binary Tree from Preorder Traversal | Monotonic stack | ⭐⭐ |
| 35 | Subtree of Another Tree | Recursion | ⭐ |
| 36 | Most Frequent Subtree Sum | DFS + HashMap | ⭐⭐ |
| 37 | Merge Two Binary Trees | Recursion | ⭐ |
| 38 | BST Iterator | Stack (inorder) | ⭐⭐ |
| 39 | Distribute Coins in Tree | DFS bottom-up | ⭐⭐⭐ |
| 40 | Unique BST Count (Catalan) | DP | ⭐⭐ |

### 🔑 Key Solutions (Trees)

**Level Order Traversal (BFS):**
```java
public List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> result = new ArrayList<>();
    if (root == null) return result;
    
    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);
    
    while (!queue.isEmpty()) {
        int levelSize = queue.size();
        List<Integer> level = new ArrayList<>();
        for (int i = 0; i < levelSize; i++) {
            TreeNode node = queue.poll();
            level.add(node.val);
            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
        result.add(level);
    }
    return result;
}
```

**Validate BST:**
```java
public boolean isValidBST(TreeNode root) {
    return validate(root, Long.MIN_VALUE, Long.MAX_VALUE);
}

private boolean validate(TreeNode node, long min, long max) {
    if (node == null) return true;
    if (node.val <= min || node.val >= max) return false;
    return validate(node.left, min, node.val) &&
           validate(node.right, node.val, max);
}
```

**Lowest Common Ancestor:**
```java
public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
    if (root == null || root == p || root == q) return root;
    TreeNode left = lowestCommonAncestor(root.left, p, q);
    TreeNode right = lowestCommonAncestor(root.right, p, q);
    if (left != null && right != null) return root;
    return left != null ? left : right;
}
```

---

# 📦 TOPIC 4: Stack & Queue (40 Questions)

| # | Problem | Pattern | Difficulty |
|---|---|---|---|
| 1 | Valid Parentheses | Stack | ⭐ |
| 2 | Min Stack | Two stacks / store diff | ⭐ |
| 3 | Implement Queue using Stacks | Two stacks | ⭐ |
| 4 | Implement Stack using Queues | Single queue rotation | ⭐ |
| 5 | Next Greater Element I | Monotonic stack | ⭐ |
| 6 | Daily Temperatures | Monotonic stack | ⭐⭐ |
| 7 | Evaluate Reverse Polish Notation | Stack | ⭐⭐ |
| 8 | Simplify Path | Stack + split | ⭐⭐ |
| 9 | Decode String | Stack / recursion | ⭐⭐ |
| 10 | Asteroid Collision | Stack simulation | ⭐⭐ |
| 11 | Remove K Digits | Monotonic stack (greedy) | ⭐⭐ |
| 12 | 132 Pattern | Monotonic stack | ⭐⭐ |
| 13 | Online Stock Span | Monotonic stack | ⭐⭐ |
| 14 | Remove All Adjacent Duplicates | Stack | ⭐ |
| 15 | Basic Calculator | Stack + sign tracking | ⭐⭐⭐ |
| 16 | Basic Calculator II | Stack + operators | ⭐⭐ |
| 17 | Largest Rectangle in Histogram | Monotonic stack | ⭐⭐⭐ |
| 18 | Maximal Rectangle | Histogram per row | ⭐⭐⭐ |
| 19 | Sliding Window Maximum | Deque | ⭐⭐⭐ |
| 20 | Circular Queue Design | Array + pointers | ⭐⭐ |
| 21 | Design Max Stack | Two stacks | ⭐⭐ |
| 22 | Validate Stack Sequences | Simulation | ⭐⭐ |
| 23 | Remove Outermost Parentheses | Counter | ⭐ |
| 24 | Car Fleet | Sort + stack | ⭐⭐ |
| 25 | Sum of Subarray Minimums | Monotonic stack | ⭐⭐ |
| 26 | Longest Valid Parentheses | Stack / DP | ⭐⭐⭐ |
| 27 | Score of Parentheses | Stack | ⭐⭐ |
| 28 | Maximum Width Ramp | Stack + binary search | ⭐⭐ |
| 29 | Trapping Rain Water (Stack) | Stack approach | ⭐⭐⭐ |
| 30 | Min Cost Tree From Leaf Values | Monotonic stack | ⭐⭐ |
| 31 | Exclusive Time of Functions | Stack | ⭐⭐ |
| 32 | Steps to Make Array Non-Dec | Stack | ⭐⭐ |
| 33 | Number of Visible People | Monotonic stack | ⭐⭐⭐ |
| 34 | Maximum Frequency Stack | Stack + HashMap | ⭐⭐⭐ |
| 35 | Priority Queue (Heap basics) | Heap | ⭐⭐ |
| 36 | Kth Largest Element | Min-Heap | ⭐⭐ |
| 37 | Top K Frequent Elements | Heap / Bucket sort | ⭐⭐ |
| 38 | Task Scheduler | Greedy / Heap | ⭐⭐ |
| 39 | Find Median from Data Stream | Two heaps | ⭐⭐⭐ |
| 40 | Merge K Sorted Lists | Min-Heap | ⭐⭐⭐ |

---

# 🗺️ TOPIC 5: HashMap & HashSet (40 Questions)

| # | Problem | Pattern | Difficulty |
|---|---|---|---|
| 1 | Two Sum | HashMap | ⭐ |
| 2 | Contains Duplicate | HashSet | ⭐ |
| 3 | Valid Anagram | Frequency map | ⭐ |
| 4 | Group Anagrams | Sorted key map | ⭐⭐ |
| 5 | Longest Consecutive Sequence | HashSet | ⭐⭐ |
| 6 | Subarray Sum Equals K | Prefix sum + map | ⭐⭐ |
| 7 | First Unique Character | Frequency map | ⭐ |
| 8 | Isomorphic Strings | Two maps | ⭐ |
| 9 | Word Pattern | Map bi-directional | ⭐ |
| 10 | Happy Number | HashSet cycle detect | ⭐ |
| 11 | Intersection of Arrays | HashSet | ⭐ |
| 12 | Top K Frequent Elements | Map + heap | ⭐⭐ |
| 13 | Find All Duplicates | Index marking | ⭐⭐ |
| 14 | Contiguous Array (0s and 1s) | Prefix sum + map | ⭐⭐ |
| 15 | 4Sum II | Two-pass HashMap | ⭐⭐ |
| 16 | LRU Cache | HashMap + DLL | ⭐⭐ |
| 17 | LFU Cache | HashMap + freq map | ⭐⭐⭐ |
| 18 | Design HashMap | Array of buckets | ⭐ |
| 19 | Design HashSet | Chaining | ⭐ |
| 20 | Ransom Note | Frequency count | ⭐ |
| 21 | Longest Substring Without Repeating | Map/Set + sliding window | ⭐⭐ |
| 22 | Minimum Window Substring | Map + sliding window | ⭐⭐⭐ |
| 23 | Copy List with Random Pointer | HashMap | ⭐⭐ |
| 24 | Encode and Decode TinyURL | HashMap bi-map | ⭐⭐ |
| 25 | Brick Wall | HashMap (gap positions) | ⭐⭐ |
| 26 | Max Points on a Line | Slope as key | ⭐⭐⭐ |
| 27 | Palindrome Pairs | Trie / HashMap | ⭐⭐⭐ |
| 28 | Count Primes | Sieve of Eratosthenes | ⭐⭐ |
| 29 | Bulls and Cows | Two-pass counting | ⭐⭐ |
| 30 | Find Anagram Indices | Sliding window + map | ⭐⭐ |
| 31 | Most Common Word | Map + Set | ⭐ |
| 32 | Jewels and Stones | HashSet | ⭐ |
| 33 | Subdomain Visit Count | Map aggregation | ⭐⭐ |
| 34 | Custom Sort String | Order map | ⭐⭐ |
| 35 | Verifying an Alien Dictionary | Order map | ⭐ |
| 36 | Repeated DNA Sequences | HashSet (10-char window) | ⭐⭐ |
| 37 | Employee Importance | Map + BFS/DFS | ⭐⭐ |
| 38 | Logger Rate Limiter | HashMap (timestamp) | ⭐ |
| 39 | Time Based Key-Value Store | TreeMap / Binary search | ⭐⭐ |
| 40 | Snapshot Array | HashMap of snaps | ⭐⭐ |

---

# 📈 TOPIC 6: Dynamic Programming (40 Questions)

| # | Problem | Pattern | Difficulty |
|---|---|---|---|
| 1 | Climbing Stairs | Fibonacci variant | ⭐ |
| 2 | House Robber | Linear DP | ⭐⭐ |
| 3 | House Robber II (circular) | Linear DP (two passes) | ⭐⭐ |
| 4 | Coin Change | Unbounded knapsack | ⭐⭐ |
| 5 | Coin Change II (count ways) | Unbounded knapsack | ⭐⭐ |
| 6 | Longest Increasing Subsequence | DP / Binary Search | ⭐⭐ |
| 7 | Longest Common Subsequence | 2D DP | ⭐⭐ |
| 8 | Edit Distance | 2D DP | ⭐⭐⭐ |
| 9 | 0/1 Knapsack | Classic DP | ⭐⭐ |
| 10 | Partition Equal Subset Sum | 0/1 Knapsack variant | ⭐⭐ |
| 11 | Word Break | DP + HashSet | ⭐⭐ |
| 12 | Unique Paths | Grid DP | ⭐⭐ |
| 13 | Unique Paths II (with obstacles) | Grid DP | ⭐⭐ |
| 14 | Minimum Path Sum | Grid DP | ⭐⭐ |
| 15 | Decode Ways | Linear DP | ⭐⭐ |
| 16 | Maximum Product Subarray | Track min & max | ⭐⭐ |
| 17 | Palindromic Substrings | Expand center / DP | ⭐⭐ |
| 18 | Longest Palindromic Subsequence | 2D DP | ⭐⭐ |
| 19 | Target Sum | 0/1 Knapsack | ⭐⭐ |
| 20 | Regular Expression Matching | 2D DP | ⭐⭐⭐ |
| 21 | Wildcard Matching | 2D DP | ⭐⭐⭐ |
| 22 | Interleaving String | 2D DP | ⭐⭐⭐ |
| 23 | Best Time Buy/Sell Stock with Cooldown | State machine DP | ⭐⭐ |
| 24 | Best Time Buy/Sell Stock (k transactions) | 3D → 2D DP | ⭐⭐ |
| 25 | Jump Game II | Greedy / DP | ⭐⭐ |
| 26 | Matrix Chain Multiplication | Interval DP | ⭐⭐⭐ |
| 27 | Burst Balloons | Interval DP | ⭐⭐⭐ |
| 28 | Minimum Cost to Cut Stick | Interval DP | ⭐⭐⭐ |
| 29 | Distinct Subsequences | 2D DP | ⭐⭐⭐ |
| 30 | Minimum Falling Path Sum | Grid DP | ⭐⭐ |
| 31 | Triangle (min path) | Bottom-up DP | ⭐⭐ |
| 32 | Longest String Chain | HashMap + DP | ⭐⭐ |
| 33 | Number of Longest Increasing Subseq | LIS variant | ⭐⭐ |
| 34 | Maximal Square | 2D DP | ⭐⭐ |
| 35 | Stone Game | Minimax / DP | ⭐⭐ |
| 36 | Perfect Squares | BFS / DP | ⭐⭐ |
| 37 | Integer Break | DP / Math | ⭐⭐ |
| 38 | Counting Bits | DP + bit manip | ⭐ |
| 39 | Frog Jump | HashMap + DP | ⭐⭐⭐ |
| 40 | Cherry Pickup | 3D DP | ⭐⭐⭐ |

### 🔑 Key DP Solutions

**Coin Change:**
```java
public int coinChange(int[] coins, int amount) {
    int[] dp = new int[amount + 1];
    Arrays.fill(dp, amount + 1);
    dp[0] = 0;
    for (int i = 1; i <= amount; i++) {
        for (int coin : coins) {
            if (coin <= i) {
                dp[i] = Math.min(dp[i], dp[i - coin] + 1);
            }
        }
    }
    return dp[amount] > amount ? -1 : dp[amount];
}
// Time: O(amount * coins), Space: O(amount)
```

**Longest Common Subsequence:**
```java
public int longestCommonSubsequence(String text1, String text2) {
    int m = text1.length(), n = text2.length();
    int[][] dp = new int[m + 1][n + 1];
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (text1.charAt(i - 1) == text2.charAt(j - 1)) {
                dp[i][j] = dp[i - 1][j - 1] + 1;
            } else {
                dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);
            }
        }
    }
    return dp[m][n];
}
```

---

# 🔍 TOPIC 7: Graph & BFS/DFS (40 Questions)

| # | Problem | Pattern | Difficulty |
|---|---|---|---|
| 1 | Number of Islands | DFS/BFS grid | ⭐⭐ |
| 2 | Flood Fill | DFS/BFS | ⭐ |
| 3 | Clone Graph | BFS + HashMap | ⭐⭐ |
| 4 | Course Schedule (Cycle Detection) | Topological sort (DFS) | ⭐⭐ |
| 5 | Course Schedule II (Order) | Topological sort (BFS/Kahn) | ⭐⭐ |
| 6 | Pacific Atlantic Water Flow | Multi-source BFS | ⭐⭐ |
| 7 | Rotting Oranges | Multi-source BFS | ⭐⭐ |
| 8 | Surrounded Regions | DFS from borders | ⭐⭐ |
| 9 | Word Ladder | BFS shortest path | ⭐⭐⭐ |
| 10 | 01 Matrix | Multi-source BFS | ⭐⭐ |
| 11 | Graph Valid Tree | Union-Find / DFS | ⭐⭐ |
| 12 | Number of Connected Components | Union-Find / DFS | ⭐⭐ |
| 13 | Redundant Connection | Union-Find | ⭐⭐ |
| 14 | Accounts Merge | Union-Find | ⭐⭐ |
| 15 | Cheapest Flights Within K Stops | BFS / Bellman-Ford | ⭐⭐ |
| 16 | Network Delay Time | Dijkstra's | ⭐⭐ |
| 17 | Shortest Path in Binary Matrix | BFS | ⭐⭐ |
| 18 | Minimum Spanning Tree | Kruskal / Prim | ⭐⭐ |
| 19 | Is Graph Bipartite? | BFS/DFS coloring | ⭐⭐ |
| 20 | All Paths From Source to Target | DFS backtracking | ⭐⭐ |
| 21 | Detect Cycle in Directed Graph | DFS (3-color) | ⭐⭐ |
| 22 | Detect Cycle in Undirected Graph | Union-Find / DFS | ⭐⭐ |
| 23 | Alien Dictionary | Topological sort | ⭐⭐⭐ |
| 24 | Minimum Height Trees | BFS leaf trimming | ⭐⭐ |
| 25 | Reconstruct Itinerary | Euler path (DFS) | ⭐⭐⭐ |
| 26 | Evaluate Division | BFS/DFS weighted graph | ⭐⭐ |
| 27 | Swim in Rising Water | Binary search + BFS | ⭐⭐⭐ |
| 28 | Critical Connections | Tarjan's algorithm | ⭐⭐⭐ |
| 29 | Making a Large Island | DFS + Union-Find | ⭐⭐⭐ |
| 30 | Shortest Path Visiting All Nodes | BFS + bitmask | ⭐⭐⭐ |
| 31 | Parallel Courses | Topological + BFS layers | ⭐⭐ |
| 32 | Walls and Gates | Multi-source BFS | ⭐⭐ |
| 33 | Shortest Bridge | DFS + BFS | ⭐⭐ |
| 34 | Snakes and Ladders | BFS | ⭐⭐ |
| 35 | Open the Lock | BFS | ⭐⭐ |
| 36 | Bus Routes | BFS (route-level) | ⭐⭐⭐ |
| 37 | Path With Maximum Probability | Dijkstra (max) | ⭐⭐ |
| 38 | Find the City with Smallest Friends | Floyd-Warshall | ⭐⭐ |
| 39 | Regions Cut By Slashes | Union-Find / DFS | ⭐⭐ |
| 40 | Word Search | DFS backtracking | ⭐⭐ |

### 🔑 Key Solutions (Graphs)

**Number of Islands (DFS):**
```java
public int numIslands(char[][] grid) {
    int count = 0;
    for (int i = 0; i < grid.length; i++) {
        for (int j = 0; j < grid[0].length; j++) {
            if (grid[i][j] == '1') {
                dfs(grid, i, j);
                count++;
            }
        }
    }
    return count;
}

private void dfs(char[][] grid, int i, int j) {
    if (i < 0 || j < 0 || i >= grid.length || j >= grid[0].length || grid[i][j] == '0')
        return;
    grid[i][j] = '0'; // mark visited
    dfs(grid, i + 1, j);
    dfs(grid, i - 1, j);
    dfs(grid, i, j + 1);
    dfs(grid, i, j - 1);
}
```

**Topological Sort (Kahn's BFS — Course Schedule II):**
```java
public int[] findOrder(int numCourses, int[][] prerequisites) {
    List<List<Integer>> adj = new ArrayList<>();
    int[] indegree = new int[numCourses];
    for (int i = 0; i < numCourses; i++) adj.add(new ArrayList<>());
    
    for (int[] p : prerequisites) {
        adj.get(p[1]).add(p[0]);
        indegree[p[0]]++;
    }
    
    Queue<Integer> queue = new LinkedList<>();
    for (int i = 0; i < numCourses; i++)
        if (indegree[i] == 0) queue.offer(i);
    
    int[] order = new int[numCourses];
    int idx = 0;
    while (!queue.isEmpty()) {
        int course = queue.poll();
        order[idx++] = course;
        for (int next : adj.get(course)) {
            if (--indegree[next] == 0) queue.offer(next);
        }
    }
    return idx == numCourses ? order : new int[]{};
}
```

---

# 🧮 TOPIC 8: Binary Search (40 Questions)

| # | Problem | Pattern | Difficulty |
|---|---|---|---|
| 1 | Binary Search | Classic | ⭐ |
| 2 | Search Insert Position | Lower bound | ⭐ |
| 3 | First Bad Version | Binary search on answer | ⭐ |
| 4 | Find First and Last Position | Two binary searches | ⭐⭐ |
| 5 | Search in Rotated Sorted Array | Modified BS | ⭐⭐ |
| 6 | Search in Rotated Array II (dupes) | Modified BS | ⭐⭐ |
| 7 | Find Minimum in Rotated Array | BS on condition | ⭐⭐ |
| 8 | Peak Element | BS on condition | ⭐⭐ |
| 9 | Sqrt(x) | BS on answer | ⭐ |
| 10 | Search a 2D Matrix | Treat as 1D BS | ⭐⭐ |
| 11 | Search a 2D Matrix II | Staircase search | ⭐⭐ |
| 12 | Koko Eating Bananas | BS on answer | ⭐⭐ |
| 13 | Capacity to Ship Packages (D days) | BS on answer | ⭐⭐ |
| 14 | Split Array Largest Sum | BS on answer | ⭐⭐⭐ |
| 15 | Aggressive Cows / Magnetic Balls | BS on answer | ⭐⭐ |
| 16 | Median of Two Sorted Arrays | BS partition | ⭐⭐⭐ |
| 17 | Find in Mountain Array | Two BS | ⭐⭐⭐ |
| 18 | Single Element in Sorted Array | BS on pairs | ⭐⭐ |
| 19 | H-Index II | BS | ⭐⭐ |
| 20 | Find K Closest Elements | BS + sliding window | ⭐⭐ |
| 21 | Time Based Key-Value Store | BS on timestamps | ⭐⭐ |
| 22 | Random Pick with Weight | Prefix sum + BS | ⭐⭐ |
| 23 | Minimum in Rotated Array II | BS (with dupes) | ⭐⭐⭐ |
| 24 | Allocate Books | BS on answer | ⭐⭐ |
| 25 | Painter's Partition | BS on answer | ⭐⭐ |
| 26 | Count Negative Numbers in Matrix | BS per row | ⭐ |
| 27 | Longest Increasing Subsequence (BS) | Patience sort | ⭐⭐ |
| 28 | Russian Doll Envelopes | Sort + LIS (BS) | ⭐⭐⭐ |
| 29 | Nth Magical Number | BS + math | ⭐⭐⭐ |
| 30 | Minimize Max Distance to Gas Station | BS on answer | ⭐⭐⭐ |
| 31 | Kth Smallest in Sorted Matrix | BS on value | ⭐⭐ |
| 32 | Kth Smallest Pair Distance | BS + two pointers | ⭐⭐⭐ |
| 33 | Find Peak Element II (2D) | BS on columns | ⭐⭐⭐ |
| 34 | Smallest Rotation with Highest Score | Math + BS | ⭐⭐⭐ |
| 35 | Count Complete Tree Nodes | BS on levels | ⭐⭐ |
| 36 | Maximum Value at Given Index | BS on answer | ⭐⭐ |
| 37 | Min Number of Days to Make Bouquets | BS on days | ⭐⭐ |
| 38 | Preimage Size of Factorial Zero Func | BS + factorial | ⭐⭐⭐ |
| 39 | Missing Element in Sorted Array | BS | ⭐⭐ |
| 40 | Cutting Ribbons | BS on length | ⭐⭐ |

---

# 🔄 TOPIC 9: Backtracking & Recursion (40 Questions)

| # | Problem | Pattern | Difficulty |
|---|---|---|---|
| 1 | Subsets | Include/Exclude | ⭐⭐ |
| 2 | Subsets II (with duplicates) | Skip duplicates | ⭐⭐ |
| 3 | Permutations | Swap / visited | ⭐⭐ |
| 4 | Permutations II (with duplicates) | Sort + skip | ⭐⭐ |
| 5 | Combinations | Backtrack | ⭐⭐ |
| 6 | Combination Sum | Unbounded backtrack | ⭐⭐ |
| 7 | Combination Sum II | Skip consecutive dupes | ⭐⭐ |
| 8 | Combination Sum III | Fixed size k | ⭐⭐ |
| 9 | Letter Combinations of Phone Number | BFS / backtrack | ⭐⭐ |
| 10 | Generate Parentheses | Backtrack (open/close count) | ⭐⭐ |
| 11 | Palindrome Partitioning | Backtrack + palindrome check | ⭐⭐ |
| 12 | Word Search | Grid backtrack | ⭐⭐ |
| 13 | Word Search II | Trie + grid backtrack | ⭐⭐⭐ |
| 14 | N-Queens | Column + diagonal tracking | ⭐⭐⭐ |
| 15 | N-Queens II (count only) | Same as above | ⭐⭐⭐ |
| 16 | Sudoku Solver | Constraint backtrack | ⭐⭐⭐ |
| 17 | Restore IP Addresses | Backtrack with validation | ⭐⭐ |
| 18 | Path Sum II (all paths) | DFS backtrack | ⭐⭐ |
| 19 | Beautiful Arrangement | Constraint backtrack | ⭐⭐ |
| 20 | Partition to K Equal Sum Subsets | Backtrack + pruning | ⭐⭐⭐ |
| 21 | Matchsticks to Square | Backtrack + pruning | ⭐⭐ |
| 22 | Additive Number | Backtrack | ⭐⭐ |
| 23 | Split Array into Fibonacci Sequence | Backtrack | ⭐⭐ |
| 24 | Expression Add Operators | Backtrack | ⭐⭐⭐ |
| 25 | Target Sum | Backtrack / DP | ⭐⭐ |
| 26 | Letter Case Permutation | Binary backtrack | ⭐⭐ |
| 27 | Gray Code | Bit manipulation / backtrack | ⭐⭐ |
| 28 | Count Numbers with Unique Digits | Math / backtrack | ⭐⭐ |
| 29 | Factor Combinations | Backtrack | ⭐⭐ |
| 30 | Generalized Abbreviation | Backtrack | ⭐⭐ |
| 31 | Strobogrammatic Number II | Recursion | ⭐⭐ |
| 32 | Permutation Sequence | Math + remove | ⭐⭐⭐ |
| 33 | Word Squares | Trie + backtrack | ⭐⭐⭐ |
| 34 | Remove Invalid Parentheses | BFS/backtrack | ⭐⭐⭐ |
| 35 | Zuma Game | BFS / backtrack | ⭐⭐⭐ |
| 36 | Unique Paths III | Grid backtrack | ⭐⭐⭐ |
| 37 | Robot Room Cleaner | Backtrack + turn | ⭐⭐⭐ |
| 38 | Android Unlock Patterns | Backtrack + skip map | ⭐⭐ |
| 39 | Maximum Length Concatenated String | Backtrack + bitmask | ⭐⭐ |
| 40 | Tiling a Rectangle with Fewest Squares | Backtrack | ⭐⭐⭐ |

---

# 🧩 TOPIC 10: Greedy & Intervals (40 Questions)

| # | Problem | Pattern | Difficulty |
|---|---|---|---|
| 1 | Assign Cookies | Sort + two pointers | ⭐ |
| 2 | Best Time to Buy and Sell Stock II | Greedy (take all profits) | ⭐ |
| 3 | Jump Game | Greedy (max reach) | ⭐⭐ |
| 4 | Jump Game II | Greedy (BFS layers) | ⭐⭐ |
| 5 | Gas Station | Circular greedy | ⭐⭐ |
| 6 | Candy | Two-pass greedy | ⭐⭐⭐ |
| 7 | Merge Intervals | Sort + merge | ⭐⭐ |
| 8 | Insert Interval | Sort + merge | ⭐⭐ |
| 9 | Non-overlapping Intervals | Sort by end + greedy | ⭐⭐ |
| 10 | Meeting Rooms | Sort + check overlap | ⭐ |
| 11 | Meeting Rooms II | Min-Heap / sweep line | ⭐⭐ |
| 12 | Interval List Intersections | Two pointers | ⭐⭐ |
| 13 | Minimum Arrows to Burst Balloons | Sort by end + greedy | ⭐⭐ |
| 14 | Partition Labels | Two-pass greedy | ⭐⭐ |
| 15 | Task Scheduler | Greedy (most freq first) | ⭐⭐ |
| 16 | Queue Reconstruction by Height | Sort + insert | ⭐⭐ |
| 17 | Reorganize String | Greedy + heap | ⭐⭐ |
| 18 | Lemonade Change | Simulation greedy | ⭐ |
| 19 | Boats to Save People | Sort + two pointers | ⭐⭐ |
| 20 | Minimum Number of Platforms | Event sort | ⭐⭐ |
| 21 | Activity Selection | Sort by finish | ⭐⭐ |
| 22 | Job Sequencing Problem | Sort by profit + greedy | ⭐⭐ |
| 23 | Fractional Knapsack | Sort by value/weight | ⭐⭐ |
| 24 | Minimum Cost for Tickets | DP + greedy | ⭐⭐ |
| 25 | Car Pooling | Sweep line | ⭐⭐ |
| 26 | Maximum Events That Can Be Attended | Heap + greedy | ⭐⭐ |
| 27 | Maximum Length of Pair Chain | Sort by end + greedy | ⭐⭐ |
| 28 | Minimum Deletions for Unique Freq | Greedy | ⭐⭐ |
| 29 | Remove Covered Intervals | Sort + greedy | ⭐⭐ |
| 30 | Video Stitching | Sort + greedy | ⭐⭐ |
| 31 | Maximum Swap | Greedy (last occurrence) | ⭐⭐ |
| 32 | Monotone Increasing Digits | Greedy from right | ⭐⭐ |
| 33 | Wiggle Subsequence | Greedy (peak/valley) | ⭐⭐ |
| 34 | Dota2 Senate | Queue + greedy | ⭐⭐ |
| 35 | Hand of Straights | TreeMap + greedy | ⭐⭐ |
| 36 | Valid Triangle Number | Sort + two pointers | ⭐⭐ |
| 37 | Reduce Array to Half | Greedy + freq sort | ⭐⭐ |
| 38 | Maximum Units on a Truck | Sort + greedy | ⭐ |
| 39 | Two City Scheduling | Sort by diff + greedy | ⭐⭐ |
| 40 | IPO | Heap + greedy | ⭐⭐⭐ |

---

## 📝 DSA Study Strategy for 7.5 Year Experienced Developer

### Priority Order (by interview frequency):
1. **Arrays + Strings** → Most asked, warming up
2. **HashMap/HashSet** → Foundation for many problems
3. **Binary Search** → "Binary Search on Answer" is extremely common
4. **Trees/BST** → BFS, DFS, LCA always asked
5. **Dynamic Programming** → 2-3 DP questions expected in FAANG
6. **Graphs** → Topological sort, shortest path
7. **Stack/Queue** → Monotonic stack is a strong pattern
8. **Backtracking** → Subsets, Permutations, Combinations
9. **Greedy/Intervals** → Meeting rooms, merge intervals
10. **Linked List** → Cycle detection, reversal, merge

### Daily Plan (4 weeks):
| Week | Focus | Problems/Day |
|---|---|---|
| Week 1 | Arrays, HashMap, Binary Search | 5-6 |
| Week 2 | Trees, Stacks, Linked Lists | 4-5 |
| Week 3 | DP, Graphs | 3-4 |
| Week 4 | Backtracking, Greedy, Mixed Practice | 4-5 |
