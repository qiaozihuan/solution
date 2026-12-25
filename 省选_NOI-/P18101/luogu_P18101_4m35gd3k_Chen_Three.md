## 题意

初始有一个长为 $n$ 的全 $0$ 序列，有若干操作，第 $i$ 个操作可以将一个前缀或一个后缀变为 $i$。求执行 $[L,R]$ 的操作后序列不同值的数量。

## 题解

考虑一个操作在什么时候有效：

- 当前时刻有效，必须出现在 $i$ 时刻后（连出现都没有贡献个滚木啊）。
- 当前时刻有效，不能被后面的操作覆盖（覆盖之后这个操作完全被后面替代）。

记一个序列“存活”的时间是 $[l_i, r_i]$，有 $l_i=i$，对于 $r_i$ 我们考虑有两种情况：被同一侧，更晚且更长的操作覆盖；被覆盖了完整序列的若干操作覆盖。

第一种情况，我们找到最近的覆盖它的序列，可以使用单调队列/单调栈实现。

第二种情况，我们可以想到一定是左侧和右侧拼成的完整区间，或者是由一个完整的 $[1,n]$ 区间覆盖。

对于 $[1,n]$ 区间，直接将前面所有的 $r_j$ 对 $i$ 取最小值。

对于拼成的区间，那么不妨设操作为 $a,b$，对于任何的 $i$，如果 $i<a<b$，那么 $i$ 会在 $b$ 时刻消失，我们可以通过先将 $b$ 对 $a$ 的贡献放置在 $a$ 上，在将 $a$ 贡献给 $i$。此时我们发现 $b$ 的贡献是一个二维数点的形式 $a<b,r_a \ge l_b-1$（另一侧同理）。而 $a$ 的贡献使用后缀最小值即可。

此时我们有了每个操作的贡献时刻 $[l_i,r_i]$。对于一次询问，显然有 $L \le l_i \le R, R < r_i$，这仍然是一个二维数点的形式，于是排序+树状数组即可。

这个写法有一些小细节，比如 $r_a \ge l_b-1, R<r_i$ 为了方便可能会使用一些 $\pm 1$ 的行为，但我们发现树状数组写法需要离散化，这导致部分情况下不能直接 $\pm 1$，不过考虑到如果下一个数真的是 $x+1$，才会有这种问题，而这种情况可以放心 $+1$，于是可以直接写，不过实现上就多了很多小细节，其中部分写在注释里了。


## 复杂度分析

一次单调队列 $O(n)$，两次二维数点 $O(n\log n)$。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N = 5e5 + 5, INF = 2e9;
struct node{
    int op, x, l, r;
}a[N];
struct Query{
    int l, r, id;
    bool op;
    inline bool operator < (const Query &a) const{
        if(r == a.r) return id < a.id;
        return r > a.r;
    }
}p[N];
bool vis[N];
int to[N], len, tr[2][N], tmp[N], q_t, bit[N], ans[N], m;
inline int lowbit(int x){
    return x & -x;
}
inline void Update(int pos, int upd){
    for(int i = pos; i <= m + 1; i += lowbit(i)) bit[i] += upd;
}
inline int Query(int pos){
    int ans = 0;
    for(int i = pos; i; i -= lowbit(i)) ans += bit[i];
    return ans;
}
inline void update(int pos, int upd, bool op){
    for(int i = pos; i <= len; i += lowbit(i)) tr[op][i] = min(tr[op][i], upd);
}
inline int query(int pos, bool op){
    int ans = INF;
    for(int i = pos; i; i -= lowbit(i)) ans = min(ans, tr[op][i]);
    return ans;
}
int main(){
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
    int n, q, l, r;
    cin >> n >> m >> q;
    for(int i = 1; i <= m; i++) cin >> a[i].op >> a[i].x, to[i] = a[i].x, a[i].l = i, a[i].r = m + 1;
    sort(to + 1, to + m + 1);
    len = unique(to + 1, to + m + 1) - to - 1;
    for(int i = 1; i <= m; i++) a[i].x = lower_bound(to + 1, to + len + 1, a[i].x) - to;
    deque<int> dq;
    for(int i = m; i; i--){
        if(a[i].op) continue;
        while(!dq.empty() && a[dq.back()].x < a[i].x) dq.pop_back();
        if(!dq.empty()) a[i].r = min(a[i].r, dq.back());
        dq.push_back(i);
    }
    dq.clear();
    for(int i = m; i; i--){
        if(!a[i].op) continue;
        while(!dq.empty() && a[dq.back()].x > a[i].x) dq.pop_back();
        if(!dq.empty()) a[i].r = min(a[i].r, dq.back());
        dq.push_back(i);
    }
    memset(tmp, 0x3f, sizeof(tmp));
    memset(tr, 0x3f, sizeof(tr));
    vector<int> add;
    for(int i = 1; i <= m; i++) if(!a[i].op && to[a[i].x + 1] == to[a[i].x] + 1) vis[i] = 1, a[i].x++, add.push_back(i); //对一次虚拟+1
    for(int i = m; i; i--){
        if(!vis[i] && ((!a[i].op && to[a[i].x] == n) || (a[i].op && to[a[i].x] == 1))) tmp[i - 1] = i;//注意如果我们对这个+1不能看作完整区间
        if(!a[i].op) tmp[i - 1] = min(tmp[i - 1], query(a[i].x, 1)), update(len - a[i].x + 1, i, 0);
        else tmp[i - 1] = min(tmp[i - 1], query(len - a[i].x + 1, 0)), update(a[i].x, i, 1);
    }
    for(int i = m; i; i--) tmp[i] = min(tmp[i], tmp[i + 1]), a[i].r = min(a[i].r, tmp[i]);
    for(int i : add) a[i].x--;//减回去
    for(int i = 1; i <= q; i++) cin >> l >> r, p[++q_t] = {l, r + 1, i, 1};
    for(int i = 1; i <= m; i++) p[++q_t] = {a[i].l, a[i].r, 0, 0};
    sort(p + 1, p + q_t + 1);
    for(int i = 1; i <= q_t; i++){
        if(!p[i].op) Update(p[i].l, 1);
        else ans[p[i].id] = Query(p[i].r - 1) - Query(p[i].l - 1);
    }
    for(int i = 1; i <= q; i++) cout << ans[i] << "\n";
    return 0;
}
```

## 闲言

赛时其是我先想到的是另一个做法，考虑从后往前考虑，倍增地跳当前左区间和右区间，直到他们重叠，此时我们发现难点在于统计被同侧区间覆盖的情况，考虑使用两颗树套树，可能双 $\log$ 或三 $\log$，遂放弃，~希望有大手子能实现~。
