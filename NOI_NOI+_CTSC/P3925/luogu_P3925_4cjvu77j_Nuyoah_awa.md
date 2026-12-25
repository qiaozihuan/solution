### 题目大意

给一棵树，每个点的答案为这个点子树内所有点的点权排序后乘上 $1 \sim size$ 的排列，求所有点答案之和。

### 题目分析

我们对于每个点分开算点权时间复杂度很明显是 $\mathcal O(n^2 \log n)$ 的，很明显过不了，对于这种一个点答案由很多部分组成不可能一一算出的题，很容易想到逆向思维，对于每个部分算它对答案的贡献。

对于本题，我们看每个点只会对这个点到根节点的路径上的点的答案值有贡献，这个贡献值就是这个点分别在这条路上排的排名数之和乘上点权。我们考虑如何算排名和。

我们不妨再回到问题，对于每个点对子树内点权排序。观察一下，发现点权最大的点一定在他所对应的路径上的排序中都排在最后（因为没有比他大的）这样经过维护可能容易计算，并且只有这个点满足这一条件（因为根节点排序最后一定是它）。然后考虑若删掉这个点之后，原来次大的就成为了现在最大的，同时也满足上述条件，于是可以考虑用这个性质透过维护一系列数从而达到快速运算。

所以我们可以考虑从大到小枚举点，对于每个点，我们再设一个数组 $f$，初始的 $f_i = size_i$，然后对于每个点，对答案的贡献即为这个点到根路径上的 $f$ 和乘上点权，同时计算完答案以后，对于这条路径，$f$ 都减一即可为后续的点实现动态维护。然后就是树上路径减法，路径求和，重链剖分即可。时间复杂度即为树剖的时间复杂度 $\mathcal O(n \log ^2 n)$。

### code
```cpp
#include <iostream>
#include <cstdio>
#include <vector>
#include <algorithm>
#define mid ((l+r)>>1)
#define ls (p<<1)
#define rs (ls^1)
#define int long long

using namespace std;

const int N = 5e5 + 5, MOD = 1e9 + 7;
int n, deep[N], sz[N], fa[N], hs[N], dfn[N], rk[N], dfsid;
int top[N], t[N<<2], tag[N<<2], opt, x, y, z, ans;
struct node{
	int id, val;
}p[N];
vector <int> e[N];

bool cmp_val(node x, node y){return x.val > y.val;}

void dfs1(int x, int last)
{
    deep[x] = deep[last] + 1, sz[x] = 1, fa[x] = last;
    for(int i = 0;i < e[x].size();i++)
    {
        if(e[x][i] == last) continue;
        dfs1(e[x][i], x);
        sz[x] += sz[e[x][i]];
        if(sz[e[x][i]] > sz[hs[x]]) hs[x] = e[x][i];
    }
}

void dfs2(int x, int last)
{
    rk[(dfn[x] = ++dfsid)] = x;
    if(hs[x] != 0)
    {
        top[hs[x]] = top[x];
        dfs2(hs[x], x);
    }
    for(int i = 0;i < e[x].size();i++)
    {
        if(e[x][i] == last || e[x][i] == hs[x]) continue;
        dfs2(e[x][i], x);
    }
}

void push_down(int p, int l, int r)
{
    if(tag[p] == 0) return ;
    (t[ls] += (mid - l + 1) * tag[p] % MOD) %= MOD, (tag[ls] += tag[p]) %= MOD;
    (t[rs] += (r - mid) * tag[p] % MOD) %= MOD, (tag[rs] += tag[p]) %= MOD;
    tag[p] = 0;
}
void push_up(int p){t[p] = t[ls] + t[rs];}

void update(int p, int l, int r, int ll, int rr, int val)
{
    if(ll <= l && r <= rr)
    {
        (t[p] += val * (r - l + 1) % MOD) %= MOD;
        (tag[p] += val) %= MOD;
        return ;
    }
    push_down(p, l, r);
    if(ll <= mid)   update(ls, l, mid, ll, rr, val);
    if(rr > mid)    update(rs, mid + 1, r, ll, rr, val);
    push_up(p);
}

int query(int p, int l, int r, int ll, int rr)
{
    if(ll <= l && r <= rr)
        return t[p];
    int res = 0;
    push_down(p, l, r);
    if(ll <= mid)   (res += query(ls, l, mid, ll, rr)) %= MOD;
    if(rr > mid)    (res += query(rs, mid + 1, r, ll, rr)) %= MOD;
    return res;
}

void add(int x, int y, int z)
{
    while(top[x] != top[y])
    {
        if(deep[top[x]] < deep[top[y]])
            swap(x, y);
        update(1, 1, n, dfn[top[x]], dfn[x], z);
        x = fa[top[x]];
    }
    if(deep[x] < deep[y])   swap(x, y);
    update(1, 1, n, dfn[y], dfn[x], z);
}

int solve(int x, int y)
{
    int res = 0;
    while(top[x] != top[y])
    {
        if(deep[top[x]] < deep[top[y]])
            swap(x, y);
        (res += query(1, 1, n, dfn[top[x]], dfn[x])) %= MOD;
        x = fa[top[x]];
    }
    if(deep[x] < deep[y])   swap(x, y);
    (res += query(1, 1, n, dfn[y], dfn[x])) %= MOD;
    return res;
}

void build(int p, int l, int r)
{
    if(l == r)
    {
        t[p] = sz[rk[l]] % MOD, tag[p] = 0;
        return ;
    }
    build(ls, l, mid), build(rs, mid + 1, r);
    push_up(p);
}

signed main()
{
    scanf("%lld", &n);
    for(int i = 1, u, v;i < n;i++)
    {
        scanf("%lld %lld", &u, &v);
        e[u].push_back(v);
        e[v].push_back(u);
    }
    for(int i = 1;i <= n;i++)
    {
    	scanf("%lld", &p[i].val);
    	p[i].id = i;
	}
    dfs1(1, 0);
    for(int i = 1;i <= n;i++)   top[i] = i;
    dfs2(1, 0);
    build(1, 1, n);
    sort(p + 1, p + n + 1, cmp_val);
    for(int i = 1;i <= n;i++)
    {
    	(ans += solve(1, p[i].id) * p[i].val % MOD) %= MOD;
    	add(1, p[i].id, -1);
	}
	printf("%lld\n", ans);
    return 0;
}
```
