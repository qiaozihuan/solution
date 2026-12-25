[题目传送门](https://www.luogu.com.cn/problem/P11405)
- - - 
## 算法分析
令 $f_i$ 表示拍死前 $i$ 个甲虫的答案，有 $f_i=\displaystyle\min_{j=i-k}^{i-1}\{f_j+\max_{x=j+1}^i s_x\}$。  
因为时限 300ms，我们要考虑 $O(n)$ 的算法（不过好像可以用 `priority_queue` 过）。  
对于决策点 $j$，要 $j=i-k$ 或 $s_j$ 为 $[j,i]$ 的严格最大值，否则选 $j-1$ 是不劣的。  

设 $pre_i$ 表示满足 $s_i<s_j$ 且 $i < j$ 的最小的 $j$，$last_i$ 表示满足 $s_i<s_j$ 且 $i > j$ 的最小的 $j$。  
我们维护一个单调递减的单调队列存决策点为 $last_i$ 的下标 $i$。    
如果 $last_i+k\le pre_i$，则点 $i$ 会在 $pre_i$ 入队时从队尾弹出，这些用栈存；否则 $i$ 会从队头弹出，这些用单调队列存。  
这样子用 2 个单调队列和一个单调栈即可线性维护。
## Code
```cpp
#include<bits/stdc++.h>
#define lnt long long

using namespace std;

const int N = 3e6 + 10;
const int mod = 1e9 + 7;
int last[N], pre[N], a[N];
int q2[N], l2 = 1, r2; // 单调队列（队头弹出）
int q[N], l = 1, r; // 单调队列（决策点）
int q1[N], top; // 栈（队尾弹出）
lnt f[N]; // dp数组

lnt calc(int x, int y) {
    int z = max(last[q[x]], y);
    return f[z] + a[q[x]];
} // 求转移的答案

int solve(int n, int k, int s[]) {
    memset(f, 0x3f, sizeof f);
    for(int i = n; i; i--) {
        a[i] = s[i - 1];
        while(top && a[i] > a[q1[top]]) {
            last[q1[top--]] = i;
        } pre[i] = q1[top];
        q1[++top] = i; // 求 last 和 pre
    } top = 0, f[0] = 0;
    for(int i = 1; i <= n; i++) {
        while(l <= r && a[q[r]] <= a[i]) r--;
        q[++r] = i; lnt sum = calc(r, i - k);
        while(l <= r && i - k + 1 > last[q[l]]) l++;
        while(top && q1[top] >= r) top--;
        if(pre[i] && pre[i] <= last[i] + k) { // 分类放入栈或队列
            lnt sq1 = calc(q1[top], i - k);
            if(!top || sq1 > sum) q1[++top] = r;
        } else {
            while(l2 <= r2 && calc(q2[r2], i - k) > sum) r2--;
            q2[++r2] = r;
        } lnt f1 = f[i], f2 = f[i], f3 = f[i];
        while(l2 <= r2 && q2[l2] < l) l2++;
        if(l2 <= r2) f1 = calc(q2[l2], i - k); // 从队列的最大值转移
        if(l > 1) f2 = calc(l - 1, i - k); // 从 i-k 转移
        if(top) f3 = calc(q1[top], i - k); // 从栈的最大值转移
        f[i] = min({f[i], f1, f2, f3});
    } lnt ans = 0;
    for(int i = n, w = 1; i; i--) {
        ans = (ans + f[i] % mod * w % mod) % mod;
        w = w * 23ll % mod; 
    } return (int)(ans % mod);
}
```
