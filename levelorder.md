# Level Order Traversal

**Unit 1.3: Tree Traversals | Lesson 4 of 4**

---

### A Different Perspective: Breadth-First Traversal

All the traversals we've studied so far - preorder, inorder, and postorder - are depth-first. They dive deep into one branch before exploring others. Level order traversal takes a completely different approach: it processes nodes level by level, left to right, like reading lines of text on a page.

This breadth-first strategy visits all nodes at depth 0, then all nodes at depth 1, then depth 2, and so on. Instead of following a single path deep into the tree, you spread out horizontally across each level. This fundamental shift in perspective opens up solutions to problems that are awkward or impossible with depth-first approaches.

Think about printing a tree visually or finding the shortest path to a node. Level order naturally gives you nodes at each depth together, making these operations straightforward. You're not recursively diving down - you're methodically sweeping across each level before moving to the next.

---

#### Understanding Level Order Pattern

Consider this tree:

```
        1
       / \
      2   3
     / \ / \
    4  5 6  7
```

Level order traversal visits nodes in this sequence: 1, 2, 3, 4, 5, 6, 7

Watch how this differs from depth-first traversals. You start at the root (level 0) and visit node 1. Instead of immediately going to its left child, you first visit all nodes at level 1: both 2 and 3. Only after completing level 1 do you move to level 2, visiting 4, 5, 6, and 7 from left to right.

This horizontal sweep is the essence of breadth-first search. At each level, you process nodes in the order they appear from left to right. When you finish a level completely, you move down to the next level. The traversal naturally groups nodes by their distance from the root.

The mechanics work through a queue data structure. Start by adding the root to a queue. Then repeatedly remove a node from the front of the queue, process it, and add its children to the back of the queue. The queue's first-in-first-out property ensures nodes are processed level by level in left-to-right order.

**IMAGE DESCRIPTION 1: Level Order Traversal Visualization**
Draw the tree with 7 nodes arranged in 3 levels. Use different background colors for each level: light blue for level 0 (node 1), light green for level 1 (nodes 2,3), light yellow for level 2 (nodes 4,5,6,7). Add numbered arrows showing visit order 1→2→3→4→5→6→7 moving left to right across each level. Below the tree, show a timeline with three segments labeled "Level 0: [1]", "Level 1: [2,3]", "Level 2: [4,5,6,7]". Include a small queue visualization showing how nodes enter and leave the queue.

---

#### Queue-Based Implementation

Level order traversal relies fundamentally on a queue. Unlike depth-first traversals that use stacks (explicitly or through recursion), breadth-first traversal needs FIFO ordering that only a queue provides.

The algorithm is straightforward. Create an empty queue and add the root. While the queue isn't empty, remove the front node, process it, then add its left and right children (if they exist) to the back of the queue. The queue ensures you finish all nodes at depth d before processing any node at depth d+1.

```python
from collections import deque

def level_order(root):
    if root is None:
        return []
    
    result = []
    queue = deque([root])
    
    while queue:
        node = queue.popleft()
        result.append(node.data)
        
        if node.left:
            queue.append(node.left)
        if node.right:
            queue.append(node.right)
    
    return result
```

Let's trace through our example tree. Initially, queue contains [1]. Remove 1, process it, add its children: queue becomes [2, 3]. Remove 2, process it, add children 4 and 5: queue is now [3, 4, 5]. Remove 3, process it, add children 6 and 7: queue is [4, 5, 6, 7]. Remove 4 (no children), then 5, then 6, then 7. The result is [1, 2, 3, 4, 5, 6, 7].

Notice how the queue naturally maintains level order. When you process node 1, you add level 1 nodes to the queue. When you process level 1 nodes, you add level 2 nodes. The queue acts as a buffer between levels, ensuring proper ordering without explicit level tracking.

Python's `collections.deque` is perfect for this because `popleft()` is O(1). Using a regular list with `pop(0)` would be O(n), making the entire traversal O(n²) instead of O(n). Choose your queue implementation wisely.

---

#### Level-by-Level Processing

Often you need to know which nodes are at each level, not just visit them in level order. This requires tracking level boundaries as you traverse.

The key insight: after adding all nodes at level d to the queue, the queue contains exactly the nodes at level d+1. Before processing any of them, note how many there are. Process exactly that many nodes, and you've completed one level.

```python
def level_order_levels(root):
    if root is None:
        return []
    
    result = []
    queue = deque([root])
    
    while queue:
        level_size = len(queue)
        current_level = []
        
        for _ in range(level_size):
            node = queue.popleft()
            current_level.append(node.data)
            
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
        
        result.append(current_level)
    
    return result
```

This returns [[1], [2, 3], [4, 5, 6, 7]] instead of a flat list. Each inner list represents one level. The technique of capturing the queue size before processing is crucial for level-aware algorithms.

This pattern appears constantly in level order problems. Finding the maximum value at each level? Process level by level and track the max for each. Averaging values at each level? Process level by level and compute averages. The level boundary tracking enables these operations.

---

#### Time and Space Complexity

Level order traversal visits each node exactly once, performing constant work per node, giving O(n) time complexity. This matches depth-first traversals - any complete traversal must be at least O(n) since you need to touch every node.

Space complexity is more interesting. The queue can contain at most all nodes at one level. For a perfect binary tree, the last level contains roughly half the nodes. If you have n nodes total, the last level has about n/2 nodes, giving O(n) space complexity.

This differs from depth-first traversals where space was O(h) for height h. Balanced trees have h = O(log n), making depth-first more space-efficient for balanced trees. But for complete or nearly complete trees, many nodes are at the bottom level, making the queue large.

| Aspect | Level Order (BFS) | Depth-First (DFS) |
|--------|------------------|-------------------|
| Time | O(n) | O(n) |
| Space (Balanced) | O(n) | O(log n) |
| Space (Skewed) | O(1) | O(n) |
| Queue/Stack Max Size | O(width) | O(height) |

Interestingly, for completely skewed trees (essentially linked lists), level order only needs O(1) space because each level has just one node. Meanwhile, DFS needs O(n) space for the recursion stack. The space trade-offs depend entirely on tree shape.

**IMAGE DESCRIPTION 2: Queue Evolution**
Create a step-by-step diagram showing the queue state during traversal. Show 6 stages with the tree on the left and queue contents on the right. Stage 1: queue=[1]. Stage 2: process 1, queue=[2,3]. Stage 3: process 2, queue=[3,4,5]. Stage 4: process 3, queue=[4,5,6,7]. Stage 5: process 4, queue=[5,6,7]. Stage 6: process remaining. Use arrows showing "dequeue" (red) and "enqueue" (green) operations. Highlight which level's nodes are currently in the queue using color coding.

---

#### Finding Tree Width and Height

Level order traversal makes certain measurements trivial that are awkward with depth-first approaches.

Finding tree width (the maximum number of nodes at any level) is natural with level-by-level processing. As you process each level, track its size. The maximum size you encounter is the tree width. With depth-first, you'd need to track node counts per level throughout the traversal - more complex bookkeeping.

Finding the minimum depth to a leaf becomes elegant with level order. Process level by level, and the first time you encounter a leaf, you've found the minimum depth. Why? Because level order guarantees you explore closer levels before deeper ones. The first leaf you hit must be at minimum depth. With DFS, you'd need to explore the entire tree to be sure you found the shallowest leaf.

The rightmost node at each level is easily identified by checking if a node is the last one processed in its level. Similarly, the leftmost node is the first one processed. These visibility problems ("right side view" or "left side view" of the tree) are natural for level order.

---

#### Zigzag Level Order Traversal

A common variation asks for zigzag traversal: level 0 left-to-right, level 1 right-to-left, level 2 left-to-right, alternating throughout. This creates a snake-like pattern through the tree.

For our example tree, zigzag order would be: 1, 3, 2, 4, 5, 6, 7 (level 0 left-to-right, level 1 right-to-left, level 2 left-to-right).

One approach performs normal level order but reverses odd-numbered levels after collecting them. Another approach uses two stacks to naturally produce the zigzag pattern by pushing children in different orders on alternating levels.

The level-reversal approach is simpler to understand and implement:

```python
def zigzag_level_order(root):
    if root is None:
        return []
    
    result = []
    queue = deque([root])
    left_to_right = True
    
    while queue:
        level_size = len(queue)
        current_level = []
        
        for _ in range(level_size):
            node = queue.popleft()
            current_level.append(node.data)
            
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
        
        if not left_to_right:
            current_level.reverse()
        
        result.append(current_level)
        left_to_right = not left_to_right
    
    return result
```

The flag `left_to_right` toggles after each level. When it's False, reverse the level before adding to results. This produces the zigzag pattern without complicating the traversal logic itself.

Zigzag traversal appears in interview problems testing your understanding of level order variations. It's also used in some tree visualization algorithms where alternating directions make the layout more compact.

---

#### Vertical Order Traversal

Vertical order traversal is a fascinating variation where you group nodes by their horizontal distance from the root. Imagine drawing vertical lines through the tree - nodes on the same line belong to the same vertical group.

Define the root's horizontal position as 0. Its left child is at position -1, right child at +1. Every time you go left, subtract 1 from the position. Every time you go right, add 1. Nodes with the same horizontal position are in the same vertical column.

For our example tree:
- Node 1 is at position 0
- Nodes 2 and 3 are at positions -1 and +1
- Nodes 4, 5, 6, 7 are at positions -2, 0, 0, +2

Vertical columns would be:
- Column -2: [4]
- Column -1: [2]
- Column 0: [1, 5, 6]
- Column +1: [3]
- Column +2: [7]

The implementation combines level order traversal with position tracking. Use a dictionary to group nodes by their horizontal position, and process nodes in level order to maintain top-to-bottom ordering within each column.

```python
def vertical_order(root):
    if root is None:
        return []
    
    from collections import defaultdict, deque
    
    column_map = defaultdict(list)
    queue = deque([(root, 0)])  # (node, column)
    
    while queue:
        node, col = queue.popleft()
        column_map[col].append(node.data)
        
        if node.left:
            queue.append((node.left, col - 1))
        if node.right:
            queue.append((node.right, col + 1))
    
    # Return columns in left-to-right order
    return [column_map[col] for col in sorted(column_map.keys())]
```

Vertical order traversal has applications in tree visualization, certain pathfinding problems, and interview questions. It demonstrates how level order can be extended with additional coordinate tracking.

**IMAGE DESCRIPTION 3: Vertical Order Visualization**
Draw the tree with dashed vertical lines at different x-positions. Label columns as -2, -1, 0, +1, +2. Show node 1 at column 0, nodes 2,3 at columns -1,+1, nodes 4,5,6,7 at columns -2,0,0,+2. Use different colors for each column. Below, show the result grouped by column: [[-2:[4]], [-1:[2]], [0:[1,5,6]], [+1:[3]], [+2:[7]]]. Add arrows showing how position changes: "left child = parent - 1", "right child = parent + 1".

---

#### Finding Shortest Path

Level order traversal naturally finds the shortest path to a target node because it explores nodes in order of increasing distance from the root.

If you're looking for a specific value, perform level order traversal and return as soon as you find it. The number of levels traversed to reach that node is its depth - the shortest path length from root to that node. With depth-first traversal, you might explore deep paths before finding a shallow target.

This property generalizes beyond trees. In graph theory, breadth-first search finds shortest paths in unweighted graphs. The BFS algorithm on graphs is essentially level order traversal generalized to handle cycles and multiple paths.

For problems like "minimum depth of binary tree" (depth to the nearest leaf), level order is ideal. Process level by level until you encounter a leaf. That leaf's depth is the minimum depth. You don't need to explore deeper levels or other branches.

---

#### Level-Based Tree Operations

Many operations become simpler when you think in terms of levels rather than individual nodes.

Computing the average of node values at each level is straightforward with level-by-level processing. As you process each level, sum the values and divide by the level size. Return the list of averages. With DFS, you'd need to maintain running sums and counts for each depth level throughout the traversal.

Finding the maximum value at each level follows the same pattern. Process each level, track the maximum value in that level, add it to results.

Determining if a tree is complete (all levels filled except possibly the last, which fills left-to-right) uses level order with a null-checking trick. Once you encounter a null child, all subsequent nodes should also be null. If you find a non-null after a null, the tree isn't complete.

Connecting nodes at the same level (the "next right pointer" problem) naturally uses level order. As you process each level left-to-right, connect each node to the next node in the same level. The level-by-level processing makes this trivial.

---

#### Comparing BFS and DFS

Now that you understand both breadth-first (level order) and depth-first (preorder, inorder, postorder) traversals, let's compare their characteristics and use cases.

DFS goes deep before going wide. It uses less space for balanced trees (O(log n) vs O(n)) but can use more space for skewed trees. It's implemented naturally with recursion or explicit stacks. DFS is better when you need to explore complete paths or make decisions based on ancestor-descendant relationships.

BFS goes wide before going deep. It uses a queue and processes nodes level by level. Space usage is O(width) which can be large for trees with many leaves. BFS is better when you need shortest paths, level-based grouping, or need to terminate early when finding targets close to the root.

| When to Use | DFS | BFS |
|-------------|-----|-----|
| Path-based problems | ✓ | |
| Ancestor-descendant relationships | ✓ | |
| Memory efficiency (balanced trees) | ✓ | |
| Shortest path to target | | ✓ |
| Level-based grouping | | ✓ |
| Width/minimum depth | | ✓ |
| Early termination on shallow targets | | ✓ |

Neither is universally better. The choice depends on your specific problem requirements. Often, recognizing whether a problem naturally fits BFS or DFS is half the solution.

---

#### Practical Applications

Level order traversal appears throughout computer science in various guises.

File system traversal often uses breadth-first order when you want to process all files in a directory before descending into subdirectories. Tools that limit search depth naturally use BFS.

Network broadcasting uses BFS principles. When a message spreads through a network, nodes typically propagate it to immediate neighbors first, creating a breadth-first propagation pattern.

Social network friend suggestions often use BFS. Your immediate friends are at level 1. Friends-of-friends are at level 2. The suggestion algorithm explores level by level, prioritizing closer connections.

Web crawlers may use BFS to stay close to the starting page. Links on the starting page are level 1, links from those pages are level 2, and so on. Depth-limited BFS prevents the crawler from getting too far from the seed page.

Game AI pathfinding in unweighted scenarios uses BFS. Finding the minimum number of moves to reach a position is naturally breadth-first - explore all positions reachable in 1 move, then 2 moves, etc.

---

#### Implementation Considerations

When implementing level order traversal, several practical details matter.

Choose an efficient queue implementation. Python's `collections.deque` provides O(1) enqueue and dequeue. Avoid using lists with `pop(0)` which is O(n). In other languages, use the standard queue or deque provided by the library.

For problems requiring level-by-level processing, always capture the queue size before the inner loop. This size represents exactly the nodes at the current level. Process that many nodes, and you've completed one level. Don't query `len(queue)` inside the loop as it changes with each iteration.

Handle empty trees explicitly. Check if root is None and return the appropriate empty result (empty list, zero, etc.) before setting up the queue. This prevents errors and provides clean base case handling.

When tracking additional information (like column positions or levels), use tuples in the queue: `(node, metadata)`. Python makes this easy with tuple unpacking: `node, col = queue.popleft()`.

For interview problems, clearly state you're using BFS/level order traversal and explain why it's appropriate. This demonstrates algorithmic thinking beyond just coding.

---

#### Common Problem Patterns

Several problem patterns repeatedly appear that leverage level order traversal.

The "right side view" problem asks for the rightmost node at each level. Process level by level, and the last node in each level is the right-side visible node.

The "left side view" is symmetric - the first node at each level. Level order makes these trivial compared to DFS approaches.

Finding cousins (nodes at the same level with different parents) is natural with level order. Track parents while processing each level.

Checking if a tree is symmetric uses a modified level order where you compare nodes pairwise at each level in mirrored positions.

Serialization with level markers uses level order traversal to create strings like "1|2,3|4,5,6,7|" where pipes separate levels. This format is human-readable and preserves level structure.

---

#### Key Takeaways

Level order traversal processes nodes breadth-first, visiting all nodes at each depth before moving deeper. This horizontal sweep contrasts with depth-first's vertical dive and enables different algorithmic approaches.

Implementation relies on a queue to maintain FIFO ordering. The queue size before processing each level tells you how many nodes are at that level, enabling level-by-level operations.

Applications include finding shortest paths, computing level-based statistics, tree width and minimum depth calculations, and any problem where level information matters.

Variations like zigzag traversal and vertical order demonstrate how the basic level order pattern extends to solve related problems with additional bookkeeping.

Understanding when to use BFS versus DFS is crucial. BFS excels at level-based problems and shortest paths, while DFS excels at path-based problems and ancestor-descendant relationships.

---

#### Next Steps

You've now mastered all major tree traversal techniques: preorder, inorder, postorder, and level order. These form the foundation for solving virtually any tree problem you'll encounter in interviews or real-world applications.

Next, we'll move beyond traversal into Binary Search Trees (BST), where we add an ordering property that enables efficient searching. You'll learn how BSTs maintain sorted data dynamically, implement insertion and deletion operations, and understand the importance of balancing. The traversal techniques you've learned will continue to be essential as you work with BSTs and more advanced tree structures.