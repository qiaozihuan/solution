**【题目分析】**

转化后的题意：给你一张 $n(n \le 5 \times 10^4)$ 个点 $m(m \le 10^5)$ 条边的无向图，每条边有边权 $a_i,b_i$，$q(q \le 5 \times 10^4)$ 次询问，每次给定 $u,v,a,b$，问是否存在一条 $u$ 到 $v$ 的路径（可以不是简单路径），使得经过的边中，$\max\{a_i\} = a,\max\{b_i\} = b$。~~相信切紫题的您不可能不会这一步~~。

你可能想不到什么好的 poly-log 解法，再结合数据范围，也许就能猜到需要分块。我们先把所有边按照 $a_i$ 大小分块，那么显然每个询问 $q_i$ 都可以根据 $q_{i,a}$ 的大小分到一个块内，且前面的整块的边只要满足 $b_i \le q_{i,b}$ 都可以连接。

我们发现对 $a_i$ 排序后 $b_i$ 和 $q_{b,i}$ 的大小关系不好确定，因此我们重新将边按照 $b_i$ 每个块内排序。为了让整块内可选边的数量具有单调性，我们将询问离线，把询问按照 $q_{i,b}$ 排序。

接下来，我们把同一个块内的询问归类处理，使用并查集维护连通性。那么下面我们假设正在处理整块 $i$ 内的 $k$ 个询问 $q_1,q_2,\ldots,q_k$。

因为询问和边都是按照 $b_i$ 排序的，我们对于每个整块 $j$ 维护一个位置 $p_j$ 表示块内 $1 \sim p_j$ 的位置都是可以选的。显然 $p_j$ 只会单调不降。然后散块里的边暴力加边。但是加边会对下次询问造成影响，所以并查集需要支持撤销。维护一个记录操作的栈即可。并查集合并时，我们需要额外记录每个连通块内，两种边权的最大值。

请注意每次更换我们正在处理的整块时，所有数组都需要初始化。

分析时间复杂度，设块长为 $B$，初始化的复杂度 $\mathcal O(n \cdot\dfrac{m}{B})$，遍历整块的复杂度 $\mathcal O(q \cdot 
\dfrac{m}{B} \cdot \log m)$，遍历散块的复杂度 $\mathcal O(q \cdot B \cdot \log m)$，平衡后取 $B = \sqrt {m \log n}$，时间复杂度 $\mathcal O(q \sqrt{m \log n} \log m)$。虽然极限数据下理论值达到了 $10^9$，但是常数小跑不满加上长时限，还是可以轻松通过的。

**【代码】**

注意并查集撤销时，$x = y$ 的情况需要特判，否则 $siz_x$ 会变成 $0$。

注意 $n=1$ 的情况，块长和 $1$ 取 $\max$。

```cpp
/**
 *    author: sunkuangzheng
 *    create: 23.09.2023 10:36:35
**/
#include<bits/stdc++.h>
using namespace std;
const int maxn = 1e6+5;
int t,n,m,Q,id[maxn],bl[maxn],br[maxn],ms1[maxn],ms2[maxn],ms[maxn],fa[maxn],siz[maxn],p[5005],ans[maxn];
struct edge{int u,v,a,b,id;}g[maxn],q[maxn];
bool cmp(edge a,edge b){return a.a < b.a;}
bool cmpp(edge a,edge b){return a.b < b.b;}
int fd(int x){return x == fa[x] ? x : fd(fa[x]);}
struct op{int x,y,m1,m2;};
vector<edge> c[5005];stack<op> st;
void mg(int x,int y,int a,int b,int fg){
    x = fd(x),y = fd(y);
    if(siz[x] < siz[y]) swap(x,y);
    if(x != y) siz[x] += siz[y],fa[y] = x;
    if(fg) st.emplace(x,y,ms1[x],ms2[x]);
    ms1[x] = max(ms1[x],max(ms1[y],a)),ms2[x] = max(ms2[x],max(ms2[y],b));
}int main(){
    ios::sync_with_stdio(0),cin.tie(0);cin >> n >> m;
    for(int i = 1;i <= m;i ++) cin >> g[i].u >> g[i].v >> g[i].a >> g[i].b;
    sort(g+1,g+m+1,cmp);cin >> Q;
    int ll = max(sqrt(m * log2(n)),1),tot = (m + ll - 1) / ll;
    for(int i = 1;i <= m;i ++) id[i] = (i - 1) / ll + 1;
    for(int i = 1;i <= tot;i ++) bl[i] = (i - 1) * ll + 1,br[i] = min(m,bl[i] + ll - 1),ms[i] = g[br[i]].a,sort(g+bl[i],g+br[i]+1,cmpp);
    for(int i = 1;i <= Q;i ++) cin >> q[i].u >> q[i].v >> q[i].a >> q[i].b,q[i].id = i;
    sort(q+1,q+Q+1,cmp);int pp = 1;
    for(int i = 1;i <= Q;c[min(pp,tot)].push_back(q[i ++])) while(q[i].a >= ms[pp] && pp <= tot) pp ++;
    for(int i = 1;i <= tot;i ++){
        sort(c[i].begin(),c[i].end(),cmpp);
        for(int j = 1;j <= n;j ++) 
            fa[j] = j,siz[j] = 1,ms1[j] = -1,ms2[j] = -1;
        for(int j = 1;j <= tot;j ++) p[j] = bl[j];
        for(auto [u,v,a,b,id] : c[i]){
            for(int j = 1;j < i;j ++)
                while(b >= g[p[j]].b && p[j] <= br[j]) 
                    mg(g[p[j]].u,g[p[j]].v,g[p[j]].a,g[p[j]].b,0),p[j] ++;
            for(int j = bl[i];j <= br[i];j ++) 
                if(g[j].a <= a && g[j].b <= b) mg(g[j].u,g[j].v,g[j].a,g[j].b,1);
            ans[id] = (fd(u) == fd(v) && ms1[fd(u)] == a && ms2[fd(u)] == b);
            while(st.size()) {
                auto [x,y,w1,w2] = st.top();st.pop();
                if(x != y) fa[y] = y,siz[x] -= siz[y];
                ms1[x] = w1,ms2[x] = w2;
            }
        }
    }for(int i = 1;i <= Q;i ++) cout << (ans[i] ? "Yes\n" : "No\n");
}
```
