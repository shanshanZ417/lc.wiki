| Sorting Algo  | Time complexity | Space complexity  | Worst time | stability |
| ------------- |:---------------:|:-----------------:|:----------:|:---------:|
| Merge sort    | O(nlog(n))      | O(n)              | n/a        | yes       |
| Insertion sort| O(n^2)          | O(1)              | n/a        | yes       |

Merge sort: https://www.jianshu.com/p/bb82dca89e2d
Radix sort: https://www.cs.usfca.edu/~galles/visualization/RadixSort.html

[280. Wiggle Sort](#280-wiggle-sort)
<br>[324. Wiggle Sort II](#324-wiggle-sort-ii)
#### Self-defined sort order
[23. Merge k Sorted Lists](#23-merge-k-sorted-lists)
<br>[56. Merge Intervals](#56-merge-intervals)
<br>[179. Largest Number](#179-largest-number)
#### Sort Algo
[❤️147. Insertion Sort List](#147-insertion-sort-list)
<br>[❤️148. Sort List](#148-sort-list)
### 23. Merge k Sorted Lists 
* Sol 1: PriorityQueue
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
* Sol 1: PriorityQueue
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

### 147. Insertion Sort List
> **Trick** 
> 1. 需要保证 1⃣️每次loop的head 2⃣️下一个需要sort的item 3⃣️LinkedList保证链接准确
> 2. 1⃣️直接用dummy实现 2⃣️开头的时候就要更新 3⃣️这个我在犹豫的是：从哪里开始排（第一个就ok不要想的复杂）；排过之后的item.next怎么搞（这个有点牛逼，开始的时候绝对不能dummy.next = head,如果dummy.next = null我们可以保证cur.next = null不会出环也不会有问题--> 想像成一个新的头部，没必要和后面的ListNode连起来。）。
* Sol 1: 其实就是LinkedList上的**insertion sort**
```
class Solution {
    public ListNode insertionSortList(ListNode head) {
        ListNode dummy = new ListNode(0);
        ListNode start = dummy;
        ListNode cur = head;
        ListNode nextCur = null;
        while (cur != null) {
            nextCur = cur.next;
            while (start.next != null && start.next.val < cur.val){
                start = start.next;
            }
            cur.next = start.next;
            start.next = cur;
            start = dummy;
            cur = nextCur;
        }
        return dummy.next;
    }
}
```

### 148. Sort List
* Sol 1: 其实就是LinkedList上的**merge sort**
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

### 179. Largest Number
> **Trick** 
> 1. order的方式定义比较巧妙`(str2 + str1).compareTo(str1 + str2)`
> 2. 考虑到[0,0,0]->"0"的corner case。
* Sol 1: Array sort
```
class Solution {
    public String largestNumber(int[] nums) {
        String[] str = new String[nums.length];
        int index = 0;
        for (int i : nums) {
            str[index++] = String.valueOf(i);
        }
        Arrays.sort(str, new Comparator<String>(){
           @Override
            public int compare(String str1, String str2) {
                return (str2 + str1).compareTo(str1 + str2);
            }
        });
        if (str[0].charAt(0) == '0') {
            return "0";
        }
        StringBuilder sb = new StringBuilder();
        for (String s : str){
            sb.append(s);
        }
        return sb.toString();
    }
}
```