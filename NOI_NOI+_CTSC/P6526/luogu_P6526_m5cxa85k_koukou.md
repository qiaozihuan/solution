给了一个很奇怪的计算距离的式子，直接拆拆拆。

考虑一个新插入的点会产生哪些贡献。

设 $i<j$，因为编号就是插入顺序，所以 $\max(i,j)=j$。

于是两个不同点间的芙兰距离为 $|x_i-x_j|+|y_i-y_j|+v_j$。

曼哈顿距离也可以拆四个方向。定义 $A_0=x+y,A_1=x-y,A_2=-x+y,A_3=-x-y$，那么有：

$$
|x_i-x_j|+|y_i-y_j|=\max_{0\le k<4}\{A_k(i)-A_k(j)\}
$$

设在插入 $j$ 之前，第 $k$ 个方向的最大值为

$$
M_k=\max_{i<j}A_k(i)
$$

则所有以 $j$ 为编号较大端点的距离最大值为

$$
w_j=\max\left(v_j,\max_{0\le k<4}\{M_k+v_j-A_k(j)\}\right)
$$

于是操作二显然就是 $\max_{i\le n}w_i$，维护四个方向最大值就做完了。

现在考虑恶心的操作三，我们要忽略点 $a$。

对于后来插入的一个点 $j>a$，它的答案会因为删除 $a$ 而发生变化，当且仅当 $a$ 影响了某个方向的 $M_k$。

也就是说，只有四个方向当前最大值对应的点需要特殊处理。那么维护一下最大值和严格次大值就行了。

具体的,对于每一个方向维护最大值，严格次大值，最大值的出现次数和其中一个取到最大值的位置。插入是简单的。

于是如果现在要忽略点 $a$，某个方向删除 $a$ 后的最大值就是

$$
B_k(a)=\begin{cases}mx_k,&id_k\ne a,\\mx_k,&id_k=a,\ cnt_k>1,\\smx_k,&id_k=a,\ cnt_k=1.\end{cases}
$$

变量名应该都看得懂。

设 $f_a$ 表示到目前为止，忽略 $a$ 时，那些不能直接使用普通 $w_i$ 的部分的最大答案。

当点 $a$ 刚插入时，如果忽略它，那么所有以 $a$ 为右端点的贡献都不能要，所以 $f_a$ 直接等于插入 $a$ 之前的全局答案。

接下来每插入一个点 $j$，先取出当前四个方向的 $id$，去重以后最多四个点。

对于其中每一个点 $a$，精确算一下忽略 $a$ 时，以 $j$ 为右端点能够得到的最大答案：

$$
\max\left(v_j,\max_k\{B_k(a)+v_j-A_k(j)\}\right)
$$

然后更新 $f_a$。

处理完这些以后，再正常算出 $w_j$，最后才把点 $j$ 插入四个方向的最大值中。

假设点 $a$ 在插入第 $t$ 个点以后，已经不再是任何一个方向记录的 $id$，那么它以后永远不可能重新变成 $id$。这是显然的。

因此从 $t+1$ 开始，删除 $a$ 已经不会影响任何一个方向最大值，也就是说 $w_j$ 本身就是删除 $a$ 后的合法答案。

记 $stop_a=t$，那么查询忽略 $a$ 的答案就是

$$
\max\left(f_a,\max_{j>stop_a}w_j\right)
$$

如果 $a$ 当前仍然是某个方向的 $id$，那么直接输出 $f_a$。

现在问题只剩下动态维护 $\max_{j\ge L}w_j$。

显然可以上线段树，不过没有必要。

维护一个单调栈，存若干个二元组 $(pos,w)$，其中位置严格递增，$w$ 严格递减。

插入新的 $w_n$ 时，只要栈顶满足 $w_{\text{top}}\le w_n$ 就直接弹掉。

因为以后任何包含 $n$ 的后缀，旧的这个值都不可能再成为最大值。

然后插入 $(n,w_n)$。

于是查询后缀 $[L,n]$ 的最大值，只需要在栈里二分第一个 $pos\ge L$ 的位置，它对应的 $w$ 就是答案。

单调栈均摊是 $O(1)$ 的，所以操作一和操作二都是 $O(1)$ 的，操作三是 $O(\log n)$ 的。

:::success[Code]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll inf = 4e18;
const int N = 2e6 + 5;
int n, q, top, stop[N], stpos[N];
ll f[N], stval[N], allans = -inf, lastans;
struct Node
{
    int cnt, id;
    ll maxn, smaxn;
}t[4];
bool istop(int x)
{
    for(int i = 0; i < 4; i++)
    {
        if(t[i].id == x) return 1;
    }
    return 0;
}
ll get(int k, int ban)
{
    if(t[k].id != ban || t[k].cnt > 1) return t[k].maxn;
    return t[k].smaxn;
}
void insert(int k, ll x, int id)
{
    if(x > t[k].maxn) t[k].smaxn = t[k].maxn, t[k].maxn = x, t[k].cnt = 1, t[k].id = id;
    else if(x == t[k].maxn) t[k].cnt++;
    else if(x > t[k].smaxn) t[k].smaxn = x;
    return;
}
ll query(int l)
{
    int p = lower_bound(stpos + 1, stpos + top + 1, l) - stpos;
    if(p > top) return -inf;
    return stval[p];
}
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    // freopen(".in", "r", stdin);
    // freopen(".out", "w", stdout);
    for(int i = 0; i < 4; i++) t[i].maxn = t[i].smaxn = -inf;
    cin >> q;
    while(q--)
    {
        int op;
        cin >> op;
        if(op == 1)
        {
            ll x, y, v;
            cin >> x >> y >> v;
            ll key = (lastans % 3 + 3) % 3;
            ++n, x ^= key, y ^= key, v ^= key;
            ll a[4] = {x + y, x - y, -x + y, -x - y};
            f[n] = allans;
            int old[4], cnt = 0;
            for(int i = 0; i < 4; i++)
            {
                int id = t[i].id;
                if(!id) continue;
                bool flag = 0;
                for(int j = 0; j < cnt; j++)
                {
                    if(old[j] == id) flag = 1;
                }
                if(!flag) old[cnt++] = id;
            }
            for(int i = 0; i < cnt; i++)
            {
                int ban = old[i];
                ll cur = v;
                for(int k = 0; k < 4; k++)
                {
                    ll best = get(k, ban);
                    if(best != -inf) cur = max(cur, best + v - a[k]);
                }
                f[ban] = max(f[ban], cur);
            }
            ll w = v;
            for(int i = 0; i < 4; i++)
            {
                if(t[i].cnt) w = max(w, t[i].maxn + v - a[i]);
            }
            allans = max(allans, w);
            while(top && stval[top] <= w) top--;
            stpos[++top] = n, stval[top] = w;
            for(int i = 0; i < 4; i++) insert(i, a[i], n);
            for(int i = 0; i < cnt; i++)
            {
                if(!istop(old[i])) stop[old[i]] = n;
            }
            if(!istop(n)) stop[n] = n;
        }
        else if(op == 2)
        {
            cout << allans << "\n";
            lastans = allans;
        }
        else
        {
            int a;
            cin >> a;
            ll ans = f[a];
            if(stop[a]) ans = max(ans, query(stop[a] + 1));
            cout << ans << "\n";
            lastans = ans;
        }
    }
    return 0;
}
```
:::
