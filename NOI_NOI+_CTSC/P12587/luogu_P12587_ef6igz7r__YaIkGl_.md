## 思路

这道题单调栈还是很明显的吧。

首先对于一个区间 $\left[l,r\right]$，如果这是一个“坑”，那么当这个坑水时，水平面必然至少与 $l$ 和 $r$ 中的一个的仙人掌高度齐平，这是显然的。

那么考虑对于一次询问，我们找到一个 $i\in\left[l,r\right]$ 满足 $H_i$ 是这个区间中最大的，那么 $i$ 必然不会被水淹没，因为如果这个位置被淹没，那么就必须存在一个更高的位置把水拦住，而 $i$ 又是最高的位置，所以矛盾。那么对于 $i$，我们可以把区间分成两个部分：$\left[l,i\right)$ 和 $\left(i,r\right]$，此时我们如果存在一个 $j\in\left[l,i\right)$ ，那么必定可以找到一个位置 $k\in\left[l,i\right]$ 使得 $a_k\ge a_j$，也就是说，$i$ 左边的坑的水位取决于坑的左边缘的高度，对于右边同理。于是我们可以从 $i$ 出发，往左右跑单调栈，找到每一个 $a_j$ 对应的第一个 $k$ 满足 $a_k\ge a_j$，计算出这个坑的积水量累加。但此时有一个问题：如果我们有一个大坑，那么这个大坑里面是可以找出多对 $j,k$ 的，那么就会出现重复计算的情况，见下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/dn8dbvgn.png)

其中青色部分重复计算了两次。

所以我们考虑，对于每一对 $j,k$，都只计算它们让**水位上限上升后相比于原来多出来的水**，即上图中蓝色部分去除掉蓝色阴影部分剩下的部分，这样我们就成功的把重复计算的问题解决了。可是现在复杂度还为 $O(nq)$，显然无法通过，考虑进一步优化。

因为这道题没有修改操作，我们便可以自然而然得想到前缀和。我们把每对 $j,k(j<k)$ 多出来的那部分水（就是图片里那个纯蓝色部分）的贡献记录在 $j$ 上，如果查询区间 $\left[L,R\right]$ 满足 $j\in\left[L,R\right]$，那么我们就把这部分贡献算入。但是显然这样会把 $k$ 的限制忽略导致错误。回到开始时的 $O(nq)$ 的暴力，我们有非常关键的一步：找出最大值的位置，把区间分段。这道题也可以这么操作，我们设找出来的最大值的位置为 $i$，那么我们只需要查询前缀和中 $\left[L,i\right)$ 的贡献，再用后缀和算出 $\left(i,R\right]$ 的贡献，总和即为答案。复杂度为 $O(n\log n+q)$，瓶颈在于预处理区间最大值（我用的 st 表）。

```cpp
#include <bits/stdc++.h>
// #define long long long long   这个东西千万不能用别问我怎么知道的
using namespace std;

const int N = 5e5 + 10;
long long n, q, a[N], st[N][30], lg[N], S[N];
long long sum[N], pre[N], suf[N];
stack<long long> stk;

long long id(long long l, long long r) {
    long long len = lg[r - l + 1];
    return a[st[l][len]] > a[st[r - (1 << len) + 1][len]] ? st[l][len] : st[r - (1 << len) + 1][len];
}

void init(vector<int> H) {
    
    n = H.size();
    lg[0] = -1;
    for(long long i = 1; i <= n; i++) {
        a[i] = H[i - 1];
        sum[i] = sum[i - 1] + a[i];
        st[i][0] = i;
        lg[i] = lg[i >> 1] + 1;
    }
    for(long long j = 1; j <= 20; j++) {
        for(long long i = 1; i + (1 << j) - 1 <= n; i++) {
            st[i][j] = a[st[i][j - 1]] > a[st[i + (1 << (j - 1))][j - 1]] ? st[i][j - 1] : st[i + (1 << (j - 1))][j - 1];
        }
    }
    long long lst = 0;
    for(long long i = 1; i <= n; i++) {
        while(!stk.empty() && a[stk.top()] < a[i]) {
            stk.pop();
        }
        if(stk.size() && stk.top() != i - 1) {
            suf[i] = 1ll * a[i] * (i - stk.top() - 1) - (sum[i - 1] - sum[stk.top()]) - S[i - 1] + S[stk.top()];
            lst = i;
        }
        S[i] = S[i - 1] + suf[i];
        stk.push(i);
    }
    while(stk.size()) {
        stk.pop();
    }
    lst = n + 1;
    for(long long i = n; i >= 1; i--) {
        while(!stk.empty() && a[stk.top()] < a[i]) {
            stk.pop();
        }
        if(stk.size() && stk.top() != i + 1) {
            pre[i] = 1ll * a[i] * (stk.top() - i - 1) - (sum[stk.top() - 1] - sum[i]) - S[i + 1] + S[stk.top()];
            lst = i;
        }
        S[i] = S[i + 1] + pre[i];
        stk.push(i);
    }
    for(long long i = 1; i <= n; i++) {
        pre[i] += pre[i - 1];
    }
    for(long long i = n; i >= 1; i--) {
        suf[i] += suf[i + 1];
    }
}

long long query(int l, int r) {
    long long mid = id(l, r);
    return pre[mid - 1] - pre[l - 1] + suf[mid + 1] - suf[r + 1];
}
```

最后吐槽一下这道题的格式，居然不要主函数，害我白 CE 那么多发。
