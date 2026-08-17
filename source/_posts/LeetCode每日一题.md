---
title: LeetCode每日一题
date: 2020-11-30 22:31:02
updated: 2020-12-04 15:27:20
tags: LeetCode
---
> ~~*每日一题是不可能真的每日一题的，也就诓诓自己罢了*~~

### [321\. Create Maximum Number](https://leetcode-cn.com/problems/create-maximum-number/)

~~利用动态规划的思想，对于从这两个数组中选出k个数字组成的最大数：~~

~~假设第一个数组中有x个数，可以用反证法证明这x个数组成的子序列在第一个数组中一定是最大的；第二个数组中有(k-x)个数，可以用反证法证明这(k-x)个数组成的子序列在第二个数组中也一定是最大的，即本题具有最优子结构性质。~~

~~最后遍历所有可能的x的值合并得到的最大数。~~

复盘的时候看到[这位大佬的题解](https://leetcode-cn.com/problems/create-maximum-number/solution/cshou-xian-qiu-jie-zi-wen-ti-zai-he-bing-zi-wen-ti/)，深感自己表达能力的欠缺，在此附上：

> 假设最大子序列中，包含来自nums1的s个元素和来自nums2的k-s个元素，
> 
> 那么可以通过反证法证明，来自nums1的s个元素，构成了nums1的长度为s的最大子序列；来自nums2的k-s个元素，构成了nums2的长度为k-s的最大子序列。
> 
> 因此，可以首先分别求出nums1中长度为s的最大子序列，和nums2中长度为k-s的最大子序列，然后求它们归并起来的最大子序列的长度，最后对一切可能的s求最大值。

```c++
class Solution
{
protected:
    vector<int> maxSequence(vector<int> nums, int x) {
        vector<int> ans;
        int len = nums.size();
        int res = len - x; // 可以被丢弃的数字数目
        // 利用单调栈进行维护
        for (int i = 0; i < len; i++) {
            while (ans.size() > 0 && ans.back() < nums[i] && res > 0) {
                ans.pop_back();
                res--;
            }
            if (ans.size() < x) {
                ans.push_back(nums[i]);
            }
            else {
                // 若已取满则直接丢弃
                res--; 
            }   
        }
        return ans;
    }
    vector<int> merge(vector<int> nums1, vector<int> nums2)
    {
        vector<int> ans;
        int len1 = nums1.size(), len2 = nums2.size();
        // 确保nums1和nums2无遗漏地追加入ans
        nums1.push_back(-1);
        nums2.push_back(-1);
        // lexicographical_compare用于字典序比较
        for (int i = 0, j = 0;;) {
            bool cmp = lexicographical_compare(nums1.begin() + i, nums1.end() - 1, nums2.begin() + j, nums2.end() - 1);
            if (!cmp && i < len1) {
                ans.push_back(nums1[i]);
                i++;
            }
            else if (cmp && j < len2) {
                ans.push_back(nums2[j]);
                j++;
            }
            else
                return ans;
        }
    }

public:
    vector<int> maxNumber(vector<int>& nums1, vector<int>& nums2, int k) {
        vector<int> ans;
        int len1 = nums1.size(), len2 = nums2.size();
        // 限定nums1能够取到的个数
        int min1 = max(0, k - len2), max1 = min(k, len1);
        for (int i = min1; i <= max1; i++) {
            vector<int> tmp = merge(maxSequence(nums1, i), maxSequence(nums2, k - i));
            if (tmp > ans) ans = tmp;
        }
        return ans;
    }
};
```

### [34\. Find First and Last Position of Element in Sorted Array](https://leetcode-cn.com/problems/find-first-and-last-position-of-element-in-sorted-array/)

直接二分即可，只需要注意在找开始位置的时候，中点等于目标值时还需要继续向左搜；同样的，在找结束位置时，中点等于目标值时还需要继续向右搜。

```c++
class Solution
{
protected:
    vector<int> ans = {-1, -1};
    int len;
    int left, right, mid;
    // 图方便也可以直接lower_bound,upper_bound
    void searchStart(vector<int> &nums, int target)
    {
        left = 0, right = len - 1;
        while (left <= right)
        {
            mid = (left + right) / 2;
            if (nums[mid] == target)
            {
                ans[0] = mid;
                right = mid - 1;
            }
            else if (nums[mid] > target)
            {
                right = mid - 1;
            }
            else
            {
                left = mid + 1;
            }
        }
    }
    void searchEnd(vector<int> &nums, int target)
    {
        left = 0, right = len - 1;
        while (left <= right)
        {
            mid = (left + right) / 2;
            if (nums[mid] == target)
            {
                ans[1] = mid;
                left = mid + 1;
            }
            else if (nums[mid] > target)
            {
                right = mid - 1;
            }
            else
            {
                left = mid + 1;
            }
        }
    }

public:
    vector<int> searchRange(vector<int> &nums, int target)
    {
        len = nums.size();
        searchStart(nums, target);
        searchEnd(nums, target);
        return ans;
    }
};
```

### [767\. Reorganize String](https://leetcode-cn.com/problems/reorganize-string/)

初步的想法：对于每一个字母，统计出现的频次，若某个字母的出现的频次超过阈值则返回空串，否则可以生成新的字符串。然后以频次降序生成优先队列，每次取出频次最大的两个字母追加入新字符串中。

直接上代码：

```c++
class Solution
{
protected:
    int count[26]; // 用于记录字母出现的频率
    int maxl;
    // 阈值
    // 对于奇数，比如5，如果一个字母出现超过（5+1）/2=3次则不可能生成新字符串
    // 对于偶数，比如6，如果一个字母出现超过 6/2=3次则不可能生成新字符串
    string newS; // 生成的新字符串
    priority_queue<pair<int, char>> q;

public:
    string reorganizeString(string S)
    {
        int len = S.size();
        if (len % 2)
            maxl = (len + 1) / 2;
        else
            maxl = len / 2;
        for (int i = 0; i < len; i++)
        {
            count[S[i] - 'a']++;
            if (count[S[i] - 'a'] > maxl)
                return newS;
        }
        for (int i = 0; i < 26; i++)
        {
            if (count[i] > 0)
                q.push(make_pair(count[i], i + 'a'));
        }
        while (!q.empty())
        {
            pair<int, char> cur1, cur2;
            // 每次取数目最多的两个字母追加入newS
            if (q.size() > 1)
            {
                cur1 = q.top();
                newS += cur1.second;
                cur1.first--;
                q.pop();
                cur2 = q.top();
                newS += cur2.second;
                cur2.first--;
                q.pop();
                if (cur1.first > 0)
                    q.push(cur1);
                if (cur2.first > 0)
                    q.push(cur2);
            }
            else
            {
                cur1 = q.top();
                q.pop();
                newS += cur1.second;
            }
        }
        return newS;
    }
};
```
