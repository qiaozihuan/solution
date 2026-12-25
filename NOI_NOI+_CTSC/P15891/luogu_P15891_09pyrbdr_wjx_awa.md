考试讲了这个题，老师给我提供了若干个很好的思路。目前讲解一下两种 $O(n \log^2 n)$ 与一种 $O(n \sqrt{n} \log n)$ 做法。

题解区全都用的李超线段树，实际上不用动态，直接静态凸包维护就行。

> 建议配合其他题解食用。

我们首先同样转化题意，对于起点 $s$，终点 $t$ 路径，要求 $dep_s \le \max(1,dep_e - k + 1)$，并且紧张度为：
$$
\begin{aligned}
  Tension &= z_e \cdot \Big(z_e + \sum_{i \in P} b_i\Big) + z_s^2 \\
  &= z_e \cdot (z_E + S_e - S_{fa_s}) + z_s^2 \\
  &= (-S_{fa_s}) \cdot z_e + z_s^2 + z_e^2 + z_e S_e
\end{aligned}
$$

其中 $S_u$ 根节点 $1 \to u$ 路径 $b_i$ 和。

然后我们考虑对一条长度为 $k$ 的祖先链做操作，显然可以做重链剖分（如果你分块好也可以分块），其被拆分成了 $\log n(\frac{n}{B})$ 条链，考虑离线下来做各个链上查询。

针对一条长度为 $L$ 的链，我们建一棵线段树，覆盖链上所有节点，维护区间内所有点 $(X_i,Y_i)$ 的上凸包。

然后建的时候类似于归并排序，先全局 $X$ 排序，再划分为左右子树，从而在 $O(L \log L)$ 建所有节点上凸包。

然后就是双指针，我们将重链收集到的查询，按照 $z_e$ 升序排序，而因为其递增，所以在凸包上取得的最大切点也是单调向右，于是维护一个指针就做完了。

我们共 $O(n \log n)$ 级别查询次数，所以时间复杂度 $O(n \log^2 n)$。

:::success[重剖做法]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int N = 3e5 + 5;
struct Point{ int x,y; };
struct TreeNode{ vector <Point> v; int ptr; } tree[N << 2];
struct Node{ int x,y,id; } tmp[N],arr[N];
struct Que{ int ql,qr,z,e; }; vector <Que> ZQ[N];
int n,k; vector <int> e[N],chain[N];
int z[N],b[N],s[N],dep[N],sz[N],heavy[N],fa[N],top[N],bel[N],chainc,ans[N];
void dfs(int now){
    sz[now] = 1; for (auto v : e[now]) if (v != fa[now])
        fa[v] = now, dep[v] = dep[now] + 1, s[v] = s[now] + b[v], dfs(v),
        sz[now] += sz[v], heavy[now] = (sz[heavy[now]] > sz[v] ? heavy[now] : v);
} void dfs2(int now){
    if (top[now] == now) ++chainc;
    bel[now] = chainc; chain[chainc].emplace_back(now);
    if (heavy[now]) top[heavy[now]] = top[now], dfs2(heavy[now]);
    for (auto v : e[now]) if (v != fa[now] && v != heavy[now])
        dfs2(top[v] = v);
} void build(int rt,int L,int R,int l,int r){
    // O(L log L) 造凸包
    tree[rt].ptr = 0; auto &v = tree[rt].v;
    v.clear(); for (int i = l;i <= r;++i){
        if (!v.empty() && v.back().x == arr[i].x) continue;
        while (v.size() >= 2){
            Point b = v.back(),a = v[v.size() - 2];
            if ((__int128_t)(b.y - a.y) * (arr[i].x - b.x) <= (__int128_t)(arr[i].y - b.y) * (b.x - a.x))
                v.pop_back(); else break;
        } v.emplace_back((Point){arr[i].x,arr[i].y});
    } if (L == R) return ;
    int mid = L + R >> 1;
    int p1 = l,p2 = l + (mid - L + 1);
    for (int i = l;i <= r;++i)
        if (arr[i].id <= mid) tmp[p1++] = arr[i];
        else tmp[p2++] = arr[i];
    for (int i = l;i <= r;++i) arr[i] = tmp[i];
    build(rt << 1,L,mid,l,p1 - 1);
    build(rt << 1 | 1,mid + 1,R,p1,r);
} void qry(int rt,int L,int R,int l,int r,int z,int e){
    if (l <= L && R <= r){
        auto &v = tree[rt].v; auto &ptr = tree[rt].ptr;
        if (v.empty()) return ;
        while (ptr + 1 < v.size())
            if (v[ptr].x * z + v[ptr].y <= v[ptr + 1].x * z + v[ptr + 1].y)
                ++ptr; else break;
        ans[e] = max(ans[e],v[ptr].x * z + v[ptr].y + z * z + z * s[e]);
        return ;
    } int mid = L + R >> 1;
    if (l <= mid) qry(rt << 1,L,mid,l,r,z,e);
    if (mid < r ) qry(rt << 1 | 1,mid + 1,R,l,r,z,e);
} void solve(int cid){
    if (chain[cid].empty() || ZQ[cid].empty()) return ;
    int m = 0; for (auto u : chain[cid])
        ++m, arr[m] = {-s[fa[u]],z[u] * z[u],m};
    sort(arr + 1,arr + m + 1,[](Node x,Node y){ return x.x != y.x ? x.x < y.x : x.y > y.y; });
    build(1,1,m,1,m); sort(ZQ[cid].begin(),ZQ[cid].end(),[](Que x,Que y){
        return x.z < y.z;
    }); for (auto q : ZQ[cid]) qry(1,1,m,q.ql,q.qr,q.z,q.e);
} signed main(){
    cin.tie(0) -> ios::sync_with_stdio(0);
    cin >> n >> k;
    for (int i = 2;i <= n;++i){
        int p; cin >> p;
        e[p].emplace_back(i);
    } for (int i = 2;i <= n;++i) cin >> z[i];
    for (int i = 2;i <= n;++i) cin >> b[i];
    dfs(1); dfs2(top[1] = 1);
    for (int i = 1;i <= n;++i) ans[i] = -4e18;
    for (int i = 2;i <= n;++i){
        int L = max(1ll,dep[i] - k + 1),cur = i;
        while (cur != 1 && dep[cur] >= L){
            int t = top[cur];
            if (dep[t] <= L){
                ZQ[bel[t]].push_back({L - dep[t] + 1,dep[cur] - dep[t] + 1,z[i],i});
                break;
            } else ZQ[bel[t]].push_back({1,dep[cur] - dep[t] + 1,z[i],i}),
                cur = fa[t];
        }
    } for (int i = 1;i <= chainc;++i) solve(i);
    int fin = -4e18; for (int i = 1;i <= n;++i)
        fin = max(fin,ans[i]);
    cout << fin << '\n'; return 0;
}
```
:::

:::success[分块做法]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int N = 3e5 + 5,B = 1500;
const int inf = 4e18;
struct Point{ int x,y; } pth[N],block[N / B + 5][B + 5]; vector <Point> hull[N / B + 5];
int n,k; vector <int> e[N];
int z[N],b[N],bhsz,ans = -inf;

__inline bool cmp_dis(const Point &x,const Point &y){ return x.x == y.x ? x.y < y.y : x.x < y.x; }
__inline int calc(const Point &p,int k){ return p.x * k + p.y; }
__inline long long binary(const vector <Point> &v,int k){
    if (v.empty()) return -inf;
    int l = 0,r = v.size() - 1;
    while (l < r){ int mid = l + r >> 1; if (calc(v[mid],k) <= calc(v[mid + 1],k)) l = mid + 1; else r = mid; }
    return calc(v[l],k);
} void dfs(int now,int d,int curs){
    Point p = {-curs,z[now] * z[now]}; pth[d] = p;
    int bel = (d - 1) / B,idt = (d - 1) % B;
    int pos = upper_bound(block[bel],block[bel] + idt,p,cmp_dis) - block[bel];
    memmove(block[bel] + pos + 1,block[bel] + pos,(idt - pos) * sizeof(Point));
    block[bel][pos] = p;
    bool flag = 0; if (idt == B - 1){
        auto &v = hull[bhsz++];
        v.clear(); for (int i = 0;i < B;++i){
            if (!v.empty() && v.back().x == block[bel][i].x) v.pop_back();
            while (v.size() >= 2){
                Point P1 = v[v.size() - 2],P2 = v.back(),P3 = block[bel][i];
                if ((__int128_t)(P2.y - P1.y) * (P3.x - P2.x) <= (__int128_t)(P3.y - P2.y) * (P2.x - P1.x))
                    v.pop_back(); else break;
            } v.push_back(block[bel][i]);
        } flag = 1;
    } int mx = -inf,l = max(1ll,d - k + 1),r = d;
    int fi = (l == 1) ? 1 : ((l - 2) / B + 2),ls = min(bhsz,r / B);
    if (fi <= ls){
        for (int i = l;i <= (fi - 1) * B;++i) mx = max(mx,pth[i].x * z[now] + pth[i].y);
        for (int i = ls * B + 1;i <= r;++i) mx = max(mx,pth[i].x * z[now] + pth[i].y);
        for (int i = fi;i <= ls;++i) mx = max(mx,binary(hull[i - 1],z[now]));
    } else for (int i = l;i <= r;++i) mx = max(mx,pth[i].x * z[now] + pth[i].y);
    ans = max(ans,mx + z[now] * z[now] + z[now] * (curs + b[now]));
    for (auto v : e[now]) dfs(v,d + 1,curs + b[now]);
    if (flag) --bhsz; memmove(block[bel] + pos,block[bel] + pos + 1,(idt - pos) * sizeof(Point));
} signed main(){
    cin.tie(0) -> ios::sync_with_stdio(0);
    for (int i = 0;i < N / B + 5;++i) hull[i].reserve(B);
    cin >> n >> k;
    for (int i = 2,pa;i <= n;++i) cin >> pa, e[pa].emplace_back(i);
    for (int i = 2;i <= n;++i) cin >> z[i];
    for (int i = 2;i <= n;++i) cin >> b[i];
    for (auto v : e[1]) dfs(v,1,0); cout << ans; return 0;
}
```
:::

---

我们发现这个本质上还是划分链的形态，想想还有那些是可以做到 $\log$ 级别——那就是我们的倍增。

我们同样的对于点 $u$ 处理 $\log$ 个长为 $2^j$ 的祖先链中上凸包，对于处理 $2^{j + 1}$ 长的凸包，同样为凸包合并，双指针归并即可，也没有 $\log$。

现在时间复杂度的瓶颈在于 $u$ 的倍增会跳 $\log n$ 次，共 $n \log n$ 的询问，而对于每个询问，我们离线下来之后同样在处理每个凸包的时候直接二分，从而达到 $O(n \log^2 n)$。

__注意：这里必须要离线，不然你的总空间为 $O(n^2)$。__

代码不放了，类似。
