# Stack
[71. Simplify Path](#71-simplify-path)

# Monotone Stack
### Notes ###
https://zhuanlan.zhihu.com/p/26465701

[❤ 496. Next Greater Element I](#496-next-greater-element-i)
<br>[84. Largest Rectangle in Histogram](#84-largest-rectangle-in-histogram)
<br>[85. Maximal Rectangle](#85-maximal-rectangle)
<br>[42. Trapping Rain Water](#42-trapping-rain-water)


### 71. Simplify Path
> **Trick**
> 1. corner case: `/..hidden`也算是文件名字
> 2. 使用`/`来split，更加general和high level的去想问题，而不是细节的去想文件名称只能是a-z，这样会使得implementation变得太细节繁琐，代码不美，基本也都会出错。
```
class Solution {
    public String simplifyPath(String path) {
        Deque<String> stack = new LinkedList<>();
        Set<String> skip = new HashSet<>(Arrays.asList("..",".",""));
        for (String temp : path.split("/")) {
            if (temp.equals("..")) {
                if (!stack.isEmpty()) {
                    stack.pollLast();
                } 
            } else if(!skip.contains(temp)){
                stack.offerLast(temp);
            }
        }
        StringBuilder sb = new StringBuilder();
        while (!stack.isEmpty()){
            sb.insert(0, stack.pollLast());
            sb.insert(0, "/");
        }
        if (sb.length() == 0) {
            return "/";
        }
        return sb.toString();
    }
}
```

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
### 85. Maximal Rectangle
```
class Solution {
    public int maximalRectangle(char[][] matrix) {
        if (matrix == null || matrix.length == 0 || matrix[0].length == 0) {
            return 0;
        }
        int maxRect = 0;
        int[] height = new int[matrix[0].length];
        for (int i = 0; i < matrix.length; i++) {
            for (int j = 0; j < matrix[0].length; j++) {
                if (matrix[i][j] == '0') {
                    height[j] = 0;
                } else {
                    height[j]++;
                }
            }
            int[] heights = new int[height.length + 1];
            heights = Arrays.copyOf(height, height.length + 1);
            maxRect = Math.max(maxRect,findMaxRect(heights));
        }
        return maxRect;
    }
    private int findMaxRect(int[] heights) {
        Deque<Integer> stack = new LinkedList<>();
        int area = 0;
        for (int i = 0; i < heights.length; i++) {
            while(!stack.isEmpty() && heights[stack.peekLast()] >= heights[i]) {
                int h = heights[stack.pollLast()];
                int index = stack.isEmpty() ? -1 : stack.peekLast();
                area = Math.max(area, h * (i - index -1));
            }
            stack.offerLast(i);
        }
        return area;
    }
}
```

### 42. Trapping Rain Water
```
class Solution {
    public int trap(int[] height) {
        Deque<Integer> stack = new LinkedList<>();
        int water = 0;
        for (int i = 0; i < height.length; i++) {
            while (!stack.isEmpty() && height[i] > height[stack.peekLast()]) {
                int cur = stack.pollLast();
                if (!stack.isEmpty()) {
                    int h = Math.min(height[i], height[stack.peekLast()]);
                    int area = (h - height[cur]) * (i - stack.peekLast() - 1); 
                    water += area;
                }
            }
            stack.offerLast(i);
        }
        return water;
    }
}
```