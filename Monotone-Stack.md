### Notes ###
https://zhuanlan.zhihu.com/p/26465701

[❤ 496. Next Greater Element I](#496-next-greater-element-i)
<br>[](#)

### 496. Next Greater Element I
```
class Solution {
    public int[] nextGreaterElement(int[] nums1, int[] nums2) {
        Map<Integer, Integer> map = new HashMap<>();
        Deque<Integer> stack = new LinkedList<>();
        for (int num : nums2) {
        	while (!stack.isEmpty() && stack.peekLast() < num) {
        		map.put(stack.peekLast(), num);
        		stack.pollLast();
        	}
        	stack.offerLast(num);
        }
        int[] result = new int[nums1.length];
        int index = 0;
        for (int num : nums1){
            Integer i = map.get(num);
            if (i == null) {
                result[index++] = -1;
            } else {
                result[index++] = i;   
            }
        }
        return result;
    }
}
```