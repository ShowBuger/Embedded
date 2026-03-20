## 34 在排序数组中查找元素的第一个和最后一个的位置

![[file-20260312142606061.png]]

```cpp
class Solution {
public:
    vector<int> searchRange(vector<int>& nums, int target) {
        int leftBorder = getleft(nums, target);
        int rightBorder = getright(nums, target);
        // 情况一
        if (leftBorder == -2 || rightBorder == -2) return {-1, -1};
        // 情况三
        if (rightBorder - leftBorder > 1) return {leftBorder + 1, rightBorder - 1};
        // 情况二
        return {-1, -1};
    }
private:
    int getright(vector<int>& nums, int target)
    {
        int left = 0;
        int right = nums.size() - 1;
        int rightboard = -2;
        while(left <= right)
        {
            int middle = left + (right -left) / 2;
            if(nums[middle] > target)
            {
                right = middle - 1;
            }
            else
            {
                left = middle + 1;
                rightboard = left;
            }
        }
        return rightboard;
    }
    int getleft(vector<int>& nums, int target)
    {
        int left = 0;
        int right = nums.size() - 1;
        int leftboard = -2;
        while(left <= right)
        {
            int middle = left + (right -left) / 2;
            if(nums[middle] < target)
            {
                left = middle + 1;
            }
            else
            {
                right = middle - 1;
                leftboard = right;
            }
        }
        return leftboard;
    }
};
```

二分法确定左右边界，根据不同的情况分类

## 27 移除元素

![[file-20260312154427254.png]]

```cpp
class Solution {
public:
    int removeElement(vector<int>& nums, int val) {
        int slowIndex = 0;
        for(int fastIndex = 0; fastIndex < nums.size(); fastIndex++)
        {
            if(val != nums[fastIndex])
            {
                nums[slowIndex++] = nums[fastIndex];
            }
        }
        return slowIndex;
    }
};
```

双指针法（快慢指针法）

## 26 删除有序数组中的重复项

![[file-20260312161935863.png]]

```cpp
class Solution {
public:
    int removeDuplicates(vector<int>& nums) {
        int n = nums.size();
        if (n == 0) {
            return 0;
        }
        int fast = 1, slow = 1;
        while (fast < n) { 
            if (nums[fast] != nums[fast - 1]) {
                nums[slow] = nums[fast];
                slow++;
            }
            fast++;
        }
        return slow;
    }
};

```
同样是双指针法，这题主要是判断慢指针何时移动，快指针元素不同于前一个元素时，替换慢指针对应元素为快指针元素，本质上是当快指针找到一个新的元素时，慢指针处把这个新元素插入。

## 977 有序数组的平方
![[file-20260313100349136.png]]

```cpp
class Solution {
public:
    vector<int> sortedSquares(vector<int>& nums) {
        int n = nums.size();
        vector<int> ans(n);
        for (int i = 0, j = n - 1, pos = n - 1; i <= j;) {
            if (nums[i] * nums[i] > nums[j] * nums[j]) {
                ans[pos] = nums[i] * nums[i];
                ++i;
            }
            else {
                ans[pos] = nums[j] * nums[j];
                --j;
            }
            --pos;
        }
        return ans;
    }
};
```
由于数组长度是固定的，可以直接从末尾添加元素。这样就能保证倒序

## 844 比较含退格的字符串
![[file-20260313101507249.png|697]]


双指针做法
![[file-20260313103557478.png]]

一个字符是否会被删掉，只取决于该字符后面的退格符，而与该字符前面的退格符无关。因此当我们逆序地遍历字符串，就可以立即确定当前字符是否会被删掉。
```cpp
class Solution {
public:
    bool backspaceCompare(string S, string T) {
        int i = S.length() - 1, j = T.length() - 1;
        int skipS = 0, skipT = 0;

        while (i >= 0 || j >= 0) {
            while (i >= 0) {
                if (S[i] == '#') {                   
                    skipS++, i--;
                } else if (skipS > 0) {
                    skipS--, i--;
                } else {
                    break;
                }
            }
            while (j >= 0) {
                if (T[j] == '#') {
                    skipT++, j--;
                } else if (skipT > 0) {
                    skipT--, j--;
                } else {
                    break;
                }
            }
            if (i >= 0 && j >= 0) {
                if (S[i] != T[j]) {
                    return false;
                }
            } else {
                if (i >= 0 || j >= 0) {
                    return false;
                }
            }
            i--, j--;
        }
        return true;
    }
};
```

栈做法
```cpp
class Solution {
public:
    bool backspaceCompare(string S, string T) {
        return build(S) == build(T);
    }

    string build(string str) {
        string ret;
        for (char ch : str) {
            if (ch != '#') {
                ret.push_back(ch);
            } else if (!ret.empty()) {
                ret.pop_back();
            }
        }
        return ret;
    }
};

```

## 209 长度最小的子数组
![[file-20260313113111574.png]]

滑动窗口法
```cpp
class Solution {
public:
    int minSubArrayLen(int target, vector<int>& nums) {
        int sum = 0;
        int len = 0;
        int i = 0;     
        int ret = INT32_MAX;
        for(int j = 0; j <nums.size(); j++)
        {
            sum += nums[j];
            while(sum >= target)
            {
                len = j - i + 1;
                ret = ret < len ? ret : len;
                sum -=nums[i++];
            }
        }
        return ret == INT32_MAX ? 0 : ret;
    }
};
```
每个元素被操作两次 时间复杂度是2 * n ,O(n)

## 904 水果成篮

![[file-20260313165504388.png]]

使用哈希表
```
class Solution {
public:
    int totalFruit(vector<int>& fruits) {
        int n = fruits.size();
        unordered_map<int, int> cnt;  //创建一个哈希表

        int left = 0, ans = 0;
        for (int right = 0; right < n; ++right) {
            ++cnt[fruits[right]];
            while (cnt.size() > 2) {
                auto it = cnt.find(fruits[left]);
                --it->second;
                if (it->second == 0) {
                    cnt.erase(it);
                }
                ++left;
            }
            ans = max(ans, right - left + 1);
        }
        return ans;
    }
};
```


## 59螺旋矩阵Ⅱ
![[file-20260317101612583.png]]

没有算法，模拟旋转，主要是要注意边界，每次都取一样的边界条件，循环就会变得简单
```cpp
class Solution {
public:
    vector<vector<int>> generateMatrix(int n) {
        vector<vector<int>> ans(n, vector<int>(n, 0));
        int count = 1;
        for (int i = 0; i < n/2; i++) //
        {
            for (int j = i; j < n - i - 1; j++) // 从左往右 不包含右边界
            {
                ans[i][j] = count++;
            }
            for (int j = i; j < n - i - 1; j++) // 从上到下，不包含下边界
            {
                ans[j][n - i - 1] = count++;
            }
            for (int j = n - i - 1; j > i; j--) // 从右到左，不包含左边界
            {
                ans[n - i - 1][j] = count++;
            }
            for (int j = n - i - 1; j > i; j--) // 从下到上，不包含上边界
            {
                ans[j][i] = count++;
            }
        }
        if (count == n * n) {
            ans[n / 2][n / 2] = count++;
        }
        return ans;
    }
};
```

