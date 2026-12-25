## 简要题意

定义两个长度相等的序列 $A,B$ 是相似的，当且仅当将 $A$ 任意重排后，$A$ 与 $B$ 恰好只有一位不同。

给定一个长度为 $n$ 的序列 $a$，有 $m$ 次询问，每次询问给出两个区间 $[l_1,r_1],[l_2,r_2]$，你需要求出两个区间代表的序列是否相似。

$1\leq n,m\leq 10^5,\mathbf{0}\leq a_i\leq 10^9$。

## 思路

小清新 DS 题。

首先考虑我们如何转换题意让问题可以方便地用数据结构维护。不妨先思考另外一个问题，我们如何判断两个区间代表的序列是否重排后相同。

对于这类问题，我们通常的方法是哈希，这里我们需要设计一个顺序无关的哈希方法。一种比较简单的方法是构建一个映射 $f:\mathbb{N}\to \mathbb{N}$，具体映射关系可以通过随机数实现。则一个序列 $a$ 的哈希可以表示成 $\sum_{k\in a}f(k)\bmod 2^{64}$。这个哈希用线段树就可以维护。

回到本题，我们发现这个哈希并不能很好的刻画恰好一位不同这一性质，但是我们同时发现这个哈希方法和值域息息相关，可以考虑一些关于值域的做法。

我们建立可持久化权值线段树，回答询问的时候维护四个点（两个右端点和左端点的上一个点），我们要求恰好相差两个数，可以在权值树上二分，如果两个区间哈希值都相等，那么差 $0$ 个数，如果是叶子节点取两个区间这个值的数量之差的绝对值，如果有一边（左节点或右节点）相等就递归另一边，否则先递归一边，如果一边就相差不小于 $2$，就没必要继续递归了，否则递归下一边。

时间复杂度 $O((n+m)\log V)$，其中 $V$ 为值域。

## 代码

```cpp
#include <bits/stdc++.h>
//#define int long long
#define mid ((l + r) >> 1)
using namespace std;

const int N = 1e5 + 5, BD = 1e9;
int n, m, a[N];
using ui64 = unsigned long long;

struct node{
    ui64 v;
    int l, r, cnt;
} t[N << 5];
int root[N], tot;

void update(int p, ui64 v, int &i, int l, int r){
    t[++tot] = t[i]; i = tot;
    t[i].v += v, t[i].cnt++;
    if(l == r) return;
    if(p <= mid) update(p, v, t[i].l, l, mid);
    else update(p, v, t[i].r, mid + 1, r);
}

int query(int l1, int r1, int l2, int r2, int l, int r){
    auto judge = [&](int a, int b, int c, int d){
        return (t[b].v - t[a].v) == (t[d].v - t[c].v);
    };
    if(judge(l1, r1, l2, r2)) return 0;
    if(l == r) return abs((t[r1].cnt - t[l1].cnt) - (t[r2].cnt - t[l2].cnt));
    if(judge(t[l1].l, t[r1].l, t[l2].l, t[r2].l)) return query(t[l1].r, t[r1].r, t[l2].r, t[r2].r, mid + 1, r);
    if(judge(t[l1].r, t[r1].r, t[l2].r, t[r2].r)) return query(t[l1].l, t[r1].l, t[l2].l, t[r2].l, l, mid);
    int tmp = query(t[l1].r, t[r1].r, t[l2].r, t[r2].r, mid + 1, r);
    if(tmp >= 2) return tmp + 1;
    return tmp + query(t[l1].l, t[r1].l, t[l2].l, t[r2].l, l, mid);
}

mt19937_64 rnd(chrono::steady_clock::now().time_since_epoch().count());

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin >> n >> m; map<int,ui64> mp;
    for(int i=1;i<=n;i++){
        cin >> a[i];
        if(!mp.count(a[i])) mp[a[i]] = rnd();
    }
    for(int i=1;i<=n;i++){
        root[i] = root[i - 1], update(a[i], mp[a[i]], root[i], 0, BD);
    }
    while(m--){
        int l1, r1, l2, r2;
        cin >> l1 >> r1 >> l2 >> r2;
        cout << ((query(root[l1 - 1], root[r1], root[l2 - 1], root[r2], 0, BD) == 2) ? "DA" : "NE") << '\n';
    }
    return 0;
}

// Written by xiezheyuan
```
