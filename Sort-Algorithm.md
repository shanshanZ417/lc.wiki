| Sorting Algo  | Time complexity | Space complexity  | Worst time | stability |
| ------------- |:---------------:|:-----------------:|:----------:|:---------:|
| quick sort    | O(nlog(n))      | O(lgn)              | O(n^2)      | no       |
| Merge sort    | O(nlog(n))      | O(n)              | n/a        | yes       |
| Insertion sort| O(n^2)          | O(1)              | n/a        | yes       |
| Radix sort    | O(n)当k足够小    | O(n)              | O(kn)~K(n) | yes       |
| Bucket sort    |     |             |  | yes       |

### Bucket sort  
当sort by frequency的时候可以考虑Bucket sort    

### Quick sort  
https://blog.csdn.net/weshjiness/article/details/8660583

O(nlgn)取决于recursion tree的深度，幸运选的好每次都是中位数，那么两边都一半一半再继续下面的sort。深度是lgn，每次需要loop n, n/2, n/4... 的item，所以average O(nlgn)
但如果每次正好选到最大或者最小，那么每次只能一半是1个，一半是剩下的，整个tree就是个高度为n的歇着画的tree，那么时间复杂度最差为O(n^2)。
例如[2,3,1,4,5] 选到 pivot = 1，那么[1 3 2 4 5], left = 1, right = 0, 右边还剩下4个。

implementation中，如果while(nums[l] < pivot) 和 while(nums[r] > pivot)的话，最后变成，左边都是小于等于的值，右边都是大于等于的值。quick sort的< 或 > 是为了pivot value两边保持尽量一样多的分割，做到nlogn的时间复杂度，因为pivot选取可能会很极端，造成最差时间复杂度是n^2。

如果是rainbow sort中, while(nums[l] <= pivot) 和 while(nums[r] > pivot)的话，最后变成，左边都是小于等于的值，右边都是大于的值。比如[2,1,1,2,2] k=2 这个问题，如果用 < 或 > 分割，那么最后 right->end 的数就全都是2，2，2，但是我们不知道right->end部分会不会有1，所以右半部分的colorFrom和colorTo我们给的还是1和2，但是后边只有2没有1了，就会stackoverflow。  


Merge sort: https://www.jianshu.com/p/bb82dca89e2d
<br>Bucket sort/Radix sort/Counting sort(线性的排序算法)
<br>https://www.byvoid.com/zhs/blog/sort-radix
<br>https://www.cs.usfca.edu/~galles/visualization/RadixSort.html

[280. Wiggle Sort](#280-wiggle-sort)
<br>[324. Wiggle Sort II](#324-wiggle-sort-ii)
#### Self-defined sort order
[23. Merge k Sorted Lists](#23-merge-k-sorted-lists)
<br>[56. Merge Intervals](#56-merge-intervals)
<br>[179. Largest Number](#179-largest-number)
<br>[252. Meeting Rooms](#252-meeting-rooms)
#### Sort Algo
[❤️147. Insertion Sort List](#147-insertion-sort-list)
<br>[❤️148. Sort List](#148-sort-list)
<br>[164. Maximum Gap](#164-maximum-gap)
#### Two pointers
[75. Sort Colors](#75-sort-colors)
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

### 75. Sort Colors
> **Trick** 
> 1. [i...j...k]：i左边不包含i是0，k右边不包含k是2，[i-j)是1，[j-k]是未探索部分。
* Sol 1: Three pointers
```
class Solution {
    public void sortColors(int[] nums) {
        int zero = 0;
        int cur = 0;
        int two = nums.length - 1;
        while (cur <= two) {
            if (nums[cur] == 0 && cur >= zero) {
                nums[cur] = nums[zero];
                nums[zero++] = 0;
            } else if (nums[cur] == 2) {
                nums[cur] = nums[two];
                nums[two--] = 2;
            } else {
                cur++;
            }
        }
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

### 164. Maximum Gap
* Sol 1: Radix Sort
```
class Solution {
    public int maximumGap(int[] nums) {
        int max = Integer.MIN_VALUE;
        for (int i = 0; i < nums.length; i++) {
            max = Math.max(max, nums[i]);
        }
        for (int i = 1; max/i > 0; i = i*10) {
            radixSort(nums, i);
        }
        int result = 0;
        for (int i = 1; i < nums.length; i++) {
            result = Math.max(result, nums[i] - nums[i -1]);
        }
        return result;
    }
    private void radixSort(int[] nums, int digit) {
        int[] sortedNums = new int[nums.length];
        int[] bucket = new int[10];
        for (int i = 0; i < nums.length; i++) {
            bucket[(nums[i]/digit)%10]++;
        }
        for (int i = 1; i < bucket.length; i++) {
            bucket[i] += bucket[i - 1];
        }
        for (int i = nums.length - 1; i >= 0; i--) {
            sortedNums[bucket[(nums[i]/digit)%10] - 1] = nums[i];
            bucket[(nums[i]/digit)%10]--;
        }
        for (int i = 0 ; i < nums.length; i++){
            nums[i] = sortedNums[i];
        }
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

### 252. Meeting Rooms
> **Trick** 
> 1. i1.start.compareTo(i2.start); --> int cannot be dereferenced(int being a primitive, is not an object and thus does not have any methods, thus when you try and call .compareTo on it, you get an error.)
> 2. 
* Sol 1: Array sort
```
class Solution {
    public boolean canAttendMeetings(Interval[] intervals) {
        if (intervals == null || intervals.length == 0) {
            return true;
        }
        Arrays.sort(intervals, new Comparator<Interval>(){
            @Override
            public int compare(Interval i1, Interval i2) {
                return i1.start - i2.start;
            }
        });
        for (int i = 1; i < intervals.length; i++) {
            if (intervals[i].start < intervals[i - 1].end) {
                return false;
            }
        }
        return true;
    }
}
```

### 253. Meeting Rooms II
> **Trick** 
> 1. `minHeap.peek().end = i.end;`是错的。PriorityQueue在add addAll后会进行元素重排序，其余操作不会触发元素重排序。当外部修改元素后，需先删掉元素，再插入元素，以保持正确的顺序。
* Sol 1: Array sort + PriorityQueue
```
class Solution {
    public int minMeetingRooms(Interval[] intervals) {
        if (intervals == null || intervals.length == 0) {
            return 0;
        }
        Arrays.sort(intervals, new Comparator<Interval>(){
            @Override
            public int compare(Interval i1, Interval i2){
                return i1.start - i2.start;
            }
        });
        PriorityQueue<Interval> minHeap = new PriorityQueue<>(new Comparator<Interval>(){
            @Override
            public int compare(Interval i1, Interval i2){
                return i1.end - i2.end;
            }
        });
        for (Interval i : intervals) {
            if (minHeap.isEmpty()) {
                minHeap.offer(i);
            } else if (minHeap.peek().end <= i.start) {
                Interval cur = minHeap.poll();
                cur.end = i.end;
                minHeap.offer(cur);
            } else {
                minHeap.offer(i);
            }
        }
        return minHeap.size();   
    }
}
```