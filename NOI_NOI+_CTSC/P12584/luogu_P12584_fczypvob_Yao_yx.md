### [P12584 「KTSC 2019 R1」产油国](https://www.luogu.com.cn/problem/P12584)

如果最后分成了左右 $2$ 个连通块，则一定有一条边被额外边覆盖了 $\le 1$ 次，这个贡献可以直接计算。如果最后分成了从左到右三个连通块，不妨点数分别为 $A,B,C$，则贡献为 $2AB+2BC+4AC$。假设断开的边分别是 $(i,i+1)$ 和 $(j,j+1)$，则这两条边一定不被任何额外边覆盖。贡献为 $2i(n-i)+2j(n-j)$。直接维护 $2i(n-i)$ 最大值即可。

最后一种情况是分成了 $2$ 个连通块，其中左右两部分连通，其与中间的部分都不连通。此时相当于要求覆盖 $(i,i+1)$ 与覆盖 $(j,j+1)$ 的额外边边集不同。其贡献为 $2(j-i)(n-j+i)$。

从后往前扫 $i$。在单调栈上维护所有可能的 $j$：对于所有以 $i+1$ 为左端点的额外边的右端点 $r$，将所有 $j<r$ 的部分弹出单调栈，因为如果选了 $\le i$ 和 $j$ 的话中间部分和右边部分就相连了。不难发现到 $i$ 时刻单调栈中的所有 $j$ 都满足中间部分和右边部分不相连。

将一个额外边 $(l,r)$ 挂在 $r$ 处，在时刻 $r$ 将 $l$ 加入另一个单调栈。在每个时刻 $i$，如果栈顶大于 $i$ 则弹栈。最后得到的栈顶 $t$ 对应的 $r$ 就是最小的 $r$ 使得存在一条额外边 $(l,r)$ 使得 $(l,r)$ 跨过 $i$。那么中间部分和左边部分没有额外边相连就等价于 $j<t$。

一组 $i$ 和 $j$ 合法就等价于中间部分既不和左边部分有额外边相连，也不和右边部分有额外边相连。所以 $j$ 的所有可能的取值集合就是单调栈上 $<t$ 的部分。

给每条边编号：如果单调栈栈顶 $<t$ 则继承栈顶的编号，否则新开一个编号。则所有编号相同的的边可以互相作为 $i,j$。现在需要 $j-i$ 尽量接近 $n/2$。所以直接对每个相同编号的边维护一个链表状物，然后移动指针即可。

时间复杂度 $O(n)$。

```cpp
#include<bits/stdc++.h>
#define pii pair<int, int>
#define fi first
#define se second
#define ll long long
using namespace std;

const int MAXN = 5e5 + 5;
int n, m, tp, id, d[MAXN], stk[MAXN], idx[MAXN];
int tp1, stk1[MAXN], lst[MAXN], now[MAXN], L[MAXN], R[MAXN];
ll ans;

ll findEdges(int N, vector<int> A, vector<int> B){
    n = N, m = (int)A.size();
    for(int i = 1; i <= m; ++i){
        if(A[i - 1] > B[i - 1]) swap(A[i - 1], B[i - 1]);
        int x = A[i - 1], y = B[i - 1];
        R[x] = max(R[x], y);
        if(!L[y] || x < A[L[y]]) L[y] = i;
        d[x]++, d[y]--;
    }
    for(int i = 1; i < n; ++i) d[i] += d[i - 1];
    for(int i = 1; i < n; ++i) if(d[i] <= 1) ans = max(ans, 2ll * i * (n - i));
    for(int i = n - 1, j = 1, k = 1; i >= 1; --i){
        while(tp && stk[tp] < R[i + 1]) tp--;
        if(L[i + 1]) stk1[++tp1] = L[i + 1];
        while(tp1 && A[stk1[tp1] - 1] > i) tp1--;
        if(tp && tp1 && stk[tp] < B[stk1[tp1] - 1]){
            idx[i] = idx[stk[tp]];
            lst[stk[tp]] = i;
            while(now[idx[i]] - i >= n / 2){
                ans = max(ans, 2ll * (now[idx[i]] - i) * (n - (now[idx[i]] - i)));
                now[idx[i]] = lst[now[idx[i]]];
            }
            ans = max(ans, 2ll * (now[idx[i]] - i) * (n - (now[idx[i]] - i)));
        }else idx[i] = ++id, now[idx[i]] = i;
        stk[++tp] = i;
    }
    ll mx = 0;
    for(int i = 1; i < n; ++i) if(!d[i]){
        ans = max(ans, mx + 2ll * i * (n - i));
        mx = max(mx, 2ll * i * (n - i));
    }
    return ans;
}

```
