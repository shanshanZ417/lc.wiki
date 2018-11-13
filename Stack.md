# Stack
[71. Simplify Path](#71-simplify-path)
<br>[❤ 456. 132 Pattern](#456-132-pattern)

# Monotone Stack
### Notes ###
https://zhuanlan.zhihu.com/p/26465701

[❤ 496. Next Greater Element I](#496-next-greater-element-i)
[503. Next Greater Element II](#503-next-greater-element-ii)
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
### 456. 132 Pattern
> **Trick** 
> 1. 用stack存的是j，同时maintain k来保证stack里面所有j都大于k。如果有更大的值进来，那就等于形成了一个更优的i > k 的这样一个组合。
> 2. 之所以要所有的nums[i]都放进去，是因为要确保找到k在可能范围内足够大，这样找到对应的i可能性比较大。
* Sol 1: Stack + one pass
```
class Solution {
    public boolean find132pattern(int[] nums) {
        int third = Integer.MIN_VALUE;
        Deque<Integer> stack = new LinkedList<>();
        for (int i = nums.length - 1; i >= 0; i--) {
            if (nums[i] < third) {
                return true;
            }
            while (!stack.isEmpty() && nums[i] > stack.peekLast()) {
                third = stack.pollLast();
            }
            stack.offerLast(nums[i]);
        }
        return false;
    }
}
```
* Sol 2: Brute force(optimized)
<br>如果想找到132，如果能maintain一个最小的i，那么那就等于形成了一个更优的i < j 或者 i < k。再用一个O(n)去看看有没有合适的k即可。
```
class Solution {
    public boolean find132pattern(int[] nums) {
        int min = Integer.MAX_VALUE;
        for (int i = 0; i < nums.length - 1; i++) {
            min = Math.min(min, nums[i]);
            for (int j = i + 1; j < nums.length; j++) {
                if (nums[j] > min && nums[j] < nums[i]) {
                    return true;
                }
            }
        }
        return false;
    }
}
```
* Sol 3: Stack + two pass
```
class Solution {
    public boolean find132pattern(int[] nums) {
        int[] min = new int[nums.length];
        int cur_min = Integer.MAX_VALUE;
        for (int i = 0; i < nums.length; i++) {
            cur_min = Math.min(cur_min, nums[i]);
            min[i] = cur_min;
        }
        Deque<Integer> stack = new LinkedList<>();
        for (int i = nums.length - 1; i >= 0; i--) {
            if (nums[i] <= min[i]) {
                continue;
            }
            while (!stack.isEmpty() && min[i] >= stack.peekLast()) {
                stack.pollLast();
            }
            if (!stack.isEmpty() && nums[i] > stack.peekLast()) {
                return true;
            }
            stack.offerLast(nums[i]);
        }
        return false;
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

### 503. Next Greater Element II
> **Trick**
> 1. Circular array 一般可以extend成2*num.length ?
* Sol 1: 和I思想一样，只不过变成circular。
```
class Solution {
    public int[] nextGreaterElements(int[] nums) {
        Deque<Integer> stack = new LinkedList<>();
        int[] result = new int[nums.length];
        for (int i = 0; i < nums.length; i++) {
            result[i] = -1;
            while (!stack.isEmpty() && nums[i] > nums[stack.peekLast()]) {
                result[stack.pollLast()] = nums[i];
            }
            stack.offerLast(i);
        }
        for (int i = 0; i < nums.length; i++) {
            while (!stack.isEmpty() && nums[i] > nums[stack.peekLast()]) {
                result[stack.pollLast()] = nums[i];
            }
        }
        return result;
    }
}
/* 一模一样，只不过写在一个for loop中。
class Solution {
    public int[] nextGreaterElements(int[] nums) {
        Deque<Integer> stack = new LinkedList<>();
        int[] result = new int[nums.length];
        for (int i = 0; i < nums.length * 2; i++) {
            int index = i % nums.length;
            if (i < nums.length) {
                result[index] = -1;
            }
            while (!stack.isEmpty() && nums[index] > nums[stack.peekLast()]) {
                result[stack.pollLast()] = nums[index];
            }
            stack.offerLast(index);
        }
        return result;
    }
}
*/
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