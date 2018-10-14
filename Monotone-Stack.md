### Notes ###
https://zhuanlan.zhihu.com/p/26465701

[❤ 496. Next Greater Element I](#496-next-greater-element-i)
<br>[84. Largest Rectangle in Histogram](#84-largest-rectangle-in-histogram)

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
### 84. Largest Rectangle in Histogram
```
class Solution {
    public int largestRectangleArea(int[] heights) {
        Deque<Integer> stack = new LinkedList<>();
        int area = 0;
        int[] hs = new int[heights.length + 1];
        hs = Arrays.copyOf(heights, heights.length + 1);
        for (int i = 0; i < hs.length; i++) {
            while(!stack.isEmpty() && hs[stack.peekLast()] >= hs[i]) {
                int h = hs[stack.pollLast()];
                int index = stack.isEmpty() ? -1 : stack.peekLast();
                area = Math.max(area, h * (i - index -1));
            }
            stack.offerLast(i);
        }
        return area;
    }
}
```