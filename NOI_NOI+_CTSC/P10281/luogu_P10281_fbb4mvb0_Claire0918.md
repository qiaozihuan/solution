对于 $[l_i, r_i]$，能够使得 $[l_j, r_j]$ 与其重叠至少 $k_i$ 的充分必要条件是
$$
\begin{cases}
r_j - l_j \geq k & A\\
l_j \leq r_i - k & B\\
r_j \geq l_i + k & C\\
\end{cases}
$$
可以直接使用三维偏序，时间复杂度 $\mathcal{O}(n \log^2n)$。此处有一种更优的做法。

我们化简答案的式子
$$
\begin{aligned}
res_i &= \sum_{j \neq i} [A \wedge B \wedge C]\\
&= \sum_{j \neq i} [A] - \sum_{j \neq i} [A \wedge \neg(B \wedge C)]\\
&= \sum_{j \neq i} [A] - \sum_{j \neq i} [A \wedge (\neg B \vee \neg C)]\\
\end{aligned}
$$
注意到 $\neg B$ 是 $l_j > r_i - k$，$\neg C$ 是 $r_j < l_i + k$。如果 $\neg B$ 和 $\neg C$ 同时成立，那么将两式相加即可得到 $r_i - l_i + r_j - l_j < 2k$。题目保证了 $r_i - l_i \geq k$，$A$ 要求 $r_j - l_j \geq k$，从而 $r_i - l_i + r_j - l_j \geq 2k$，这与 $\neg B$ 和 $\neg C$ 同时成立矛盾，所以当 $[A] = 1$ 时，$[\neg B \wedge \neg C] = 0$。

从而
$$
\begin{aligned}
res_i
&= \sum_{j \neq i} [A] - \sum_{j \neq i} [A \wedge (\neg B \vee \neg C)]\\
&= \sum_{j \neq i} [A] - \sum_{j \neq i} [A \wedge \neg B] - \sum_{j \neq i} [A \wedge \neg C] + \sum_{j \neq i} [A \wedge (\neg B \wedge \neg C)]\\
&= \sum_{j \neq i} [A] - \sum_{j \neq i} [A \wedge \neg B] - \sum_{j \neq i} [A \wedge \neg C]\\
\end{aligned}
$$
分别对 $A \wedge \neg B$ 和 $A \wedge \neg C$ 做二维偏序即可。排序维护 $A$。维护 $B$ 和 $C$ 需要支持插入和查询排名的数据结构，离散化后使用普通线段树即可。时间复杂度 $\mathcal{O}(n \log n)$。

实现时注意条件中的不等号是否能取等。注意 $j \neq i$，所以 $i$ 不能计入答案。

Code：
```cpp
#include<bits/stdc++.h>
#define mem(a, v) memset(a, v, sizeof(a));

using namespace std;

const int maxn = 2e5 + 10;

struct seg{
    int l, r, k, idx;
} a[maxn], b[maxn];

struct{
    struct{
        int l, r, val;
    } tree[maxn << 3];

    inline void build(int index, int l, int r){
        tree[index].l = l, tree[index].r = r;
        if (l == r){
            return;
        }
        const int mid = l + r >> 1;
        build(index << 1, l, mid), build(index << 1 | 1, mid + 1, r);
    }

    inline void modify(int index, int x){
        tree[index].val++;
        if (tree[index].l == tree[index].r){
            return;
        }
        const int mid = tree[index].l + tree[index].r >> 1;
        modify(index << 1 | (x > mid), x);
    }

    inline int query(int index, int l, int r){
        if (l <= tree[index].l && r >= tree[index].r){
            return tree[index].val;
        }
        const int mid = tree[index].l + tree[index].r >> 1;
        int res = 0;
        if (l <= mid){
            res += query(index << 1, l, r);
        }
        if (r > mid){
            res += query(index << 1 | 1, l, r);
        }
        return res;
    }
} L, R;

int n;
vector<int> temp;
int res[maxn];

inline int find(int x){
    return lower_bound(temp.begin(), temp.end(), x) - temp.begin() + 1;
}

int main(){
    scanf("%d", &n);
    for (int i = 1; i <= n; i++){
        scanf("%d %d %d", &a[i].l, &a[i].r, &a[i].k), a[i].idx = i, b[i] = a[i];
        temp.push_back(a[i].l), temp.push_back(a[i].r);
    }
    sort(temp.begin(), temp.end()), temp.erase(unique(temp.begin(), temp.end()), temp.end());
    sort(a + 1, a + n + 1, [](seg x, seg y){return x.k > y.k;});
    sort(b + 1, b + n + 1, [](seg x, seg y){return x.r - x.l > y.r - y.l;});
    L.build(1, 1, n << 1), R.build(1, 1, n << 1);
    for (int i = 1, p = 1; i <= n; i++){
        const int l = a[i].l, r = a[i].r, k = a[i].k;
        while (p <= n && b[p].r - b[p].l >= k){
            L.modify(1, find(b[p].l)), R.modify(1, find(b[p].r)), p++;
        }
        res[a[i].idx] = (p - 1) - L.query(1, find(r - k + 1), n << 1) - R.query(1, 1, find(l + k) - 1) - 1;
    }
    for (int i = 1; i <= n; i++){
        printf("%d\n", res[i]);
    }

return 0;
}
```

---

我们注意到除了上文提及的条件，如果满足下列二条件之一，也有 $|[l_i, r_i] \cap [l_j, r_j]| \geq k_i$ 
$$
A: r_j \geq r_i, l_j \leq r_i - k_i\\
B: l_i + k_i \leq r_j < r_i, r_j - l_j \geq k_i\\
$$
并且因为 $A$ 要求 $r_j \geq r_i$，$B$ 要求 $r_j < r_i$，所以 $[A \wedge B] = 0$。

从而答案
$$
\begin{aligned}
res_i &= \sum_{j \neq i} [A \vee B]\\
&= \sum_{j \neq i} [A] + \sum_{j \neq i} [B] - \sum_{j \neq i} [A \wedge B]\\
&= \sum_{j \neq i} [A] + \sum_{j \neq i} [B]
\end{aligned}
$$
分别维护两个二维偏序即可，时间复杂度 $\mathcal{O}(n\log n)$。因为比第一种做法少一棵线段树，所以常数略优。

注意到第一种做法的式子化简需要所求的值具有可差分性，但是如果需要维护不具有可差分性的值（如给 $[l_i, r_i]$ 赋权，求所有满足 $|[l_i, r_i] \cap [l_j, r_j]| \geq k_i$ 的 $[l_j, r_j]$ 权值最大值，即 [NOIP2024](https://www.luogu.com.cn/problem/P11364)），那么就不再能使用第一种做法，而必须使用第二种做法。

Code：
```cpp
#include<bits/stdc++.h>
#define mem(a, v) memset(a, v, sizeof(a));

using namespace std;

const int maxn = 2e5 + 10;

struct seg{
    int l, r, k, idx;
} a[maxn], b[maxn];

namespace segtree{
    int tree[maxn << 3];
    inline void modify(int index, int L, int R, int x){
        tree[index]++;
        if (L == R){
            return;
        }
        const int mid = L + R >> 1;
        if (x <= mid){
            modify(index << 1, L, mid, x);
        }else{
            modify(index << 1 | 1, mid + 1, R, x);
        }
    }
    inline int query(int index, int L, int R, int l, int r){
        if (l <=L && r >= R){
            return tree[index];
        }
        const int mid = L + R >> 1;
        int res = 0;
        if (l <= mid){
            res += query(index << 1, L, mid, l, r);
        }
        if (r > mid){
            res += query(index << 1 | 1, mid + 1, R, l, r);
        }
        return res;
    }
};

int n;
vector<int> temp;
int res[maxn];

inline int find(int x){
    return lower_bound(temp.begin(), temp.end(), x) - temp.begin() + 1;
}

int main(){
    scanf("%d", &n);
    for (int i = 1; i <= n; i++){
        scanf("%d %d %d", &a[i].l, &a[i].r, &a[i].k), a[i].idx = i, b[i] = a[i];
        temp.push_back(a[i].l), temp.push_back(a[i].r);
    }
    sort(temp.begin(), temp.end()), temp.erase(unique(temp.begin(), temp.end()), temp.end());
    sort(a + 1, a + n + 1, [](seg x, seg y){return x.r - x.k < y.r - y.k;});
    sort(b + 1, b + n + 1, [](seg x, seg y){return x.l < y.l;});
    for (int i = 1, p = 1; i <= n; i++){
        const int l = a[i].l, r = a[i].r, k = a[i].k;
        while (p <= n && b[p].l <= r - k){
            segtree::modify(1, 1, n << 1, find(b[p].r)), p++;
        }
        res[a[i].idx] = segtree::query(1, 1, n << 1, find(r), n << 1);
    }
    mem(segtree::tree, 0);
    sort(a + 1, a + n + 1, [](seg x, seg y){return x.k > y.k;});
    sort(b + 1, b + n + 1, [](seg x, seg y){return x.r - x.l > y.r - y.l;});
    for (int i = 1, p = 1; i <= n; i++){
        const int l = a[i].l, r = a[i].r, k = a[i].k;
        while (p <= n && b[p].r - b[p].l >= k){
            segtree::modify(1, 1, n << 1, find(b[p].r)), p++;
        }
        res[a[i].idx] += segtree::query(1, 1, n << 1, find(l + k), find(r) - 1);
    }
    for (int i = 1; i <= n; i++){
        printf("%d\n", res[i] - 1);
    }

return 0;
}
```
