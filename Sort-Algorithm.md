Radix Sort: https://www.cs.usfca.edu/~galles/visualization/RadixSort.html

[280. Wiggle Sort](#280-wiggle-sort)
<br>[324. Wiggle Sort II](#324-wiggle-sort-ii)
[23. Merge k Sorted Lists](#23-merge-k-sorted-lists)
<br>[56. Merge Intervals](#56-merge-intervals)
<br>[❤️148. Sort List](#148-sort-list)
### 23. Merge k Sorted Lists 
* Sol 1: 
```
class Solution {
    public ListNode mergeKLists(ListNode[] lists) {
        ListNode dummy = new ListNode(0);
        ListNode head = dummy;
        PriorityQueue<ListNode> minheap = new PriorityQueue<>(new Comparator<ListNode>(){
            @Override
            public int compare(ListNode node1, ListNode node2) {
                return node1.val - node2.val;
            }
        });
        for (ListNode list : lists) {
            if (list != null) {
                minheap.offer(list);   
            }
        }
        while (!minheap.isEmpty()) {
            ListNode cur = minheap.poll();
            head.next = cur;
            head = head.next;
            if(cur.next != null) {
                minheap.offer(cur.next);                
            }
        }
        return dummy.next;
    }
}
```

### 56. Merge Intervals
* Sol 1: 
```
class Solution {
    public List<Interval> merge(List<Interval> intervals) {
        PriorityQueue<Interval> minheap = new PriorityQueue<>(new Comparator<Interval>() {
            @Override
            public int compare(Interval i1, Interval i2) {
                return i1.start - i2.start;
            }
        });
        List<Interval> result = new ArrayList<>();
        if (intervals == null || intervals.size() == 0) {
            return result;
        }
        for (Interval interval: intervals) {
            minheap.offer(interval);
        }
        Interval tmp = minheap.poll();
        while (!minheap.isEmpty()){
            Interval cur = minheap.poll();
            if (cur.start > tmp.end) {
                result.add(tmp);
                tmp = cur;
            } else {
                tmp.end = Math.max(cur.end, tmp.end);
            }
        }
        result.add(tmp);
        return result;
    }
}
```

### 148. Sort List
* Sol 1: 
```
class Solution {
    public ListNode sortList(ListNode head) {
        if (head == null || head.next == null) {
            return head;
        }
        ListNode slow = head;
        ListNode fast = head;
        while (fast.next != null && fast.next.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
        ListNode next = slow.next;
        slow.next = null;
        ListNode left = sortList(head);
        ListNode right = sortList(next);
        return merge(left, right);
     }
    private ListNode merge(ListNode left, ListNode right) {
        ListNode dummy = new ListNode(0);
        ListNode head = dummy;
        while (left != null && right != null) {
            if (left.val < right.val) {
                head.next = left;
                left = left.next;
            } else {
                head.next = right;
                right = right.next;
            }
            head = head.next;
        }
        if (left != null) {
            head.next = left;
        }
        if (right != null) {
            head.next = right;
        }
        return dummy.next;
    }
}
```