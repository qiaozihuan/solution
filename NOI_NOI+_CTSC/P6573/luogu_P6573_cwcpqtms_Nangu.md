一个与现有题解都不相同的思路，无需线段树、矩阵乘法。

题意就是一个有向图，每条边都保证只跨越相邻的块，多次询问两点间最短路。

对于一个询问 $u, v$，其所在的块分别为 $bu, bv$，显然当 $bu<bv$ 答案才可能不为 $-1$。$bu+1=bv$ 是平凡的，考虑 $bu+1<bv$，则必有对于任意一个块 $bk$ 满足 $bu<bk$ 且 $bk<bv$，有 $u$ 到 $v$ 的最短路内包含且仅包含块 $bk$ 内的一点。因此可以对任意一个 $bk$ 中的所有点求最短路，则两端点分别在块 $bk$ 两侧的答案即为 $\min dis_u+dis_v$。

于是考虑分治，每次枚举中间块 $bk$，可将两端点分别在 $bk$ 两侧的点的答案求出，再向左右两边递归即可。

时间复杂度 $O(kn\log^2n)$，常数较小。

```cpp
#include<bits/stdc++.h>
#define rep(i, j, k) for(int i=(j); i<=(k); ++i)
#define per(i, j, k) for(int i=(j); i>=(k); --i)
#define G(v, i, u) for(int i=head[u], v=e[i].v; i; v=e[i=e[i].nxt].v)
#define de(x) cout<<#x<<" "<<x<<"  "
#define nd cout<<endl
#define fin(x) freopen(x, "r", stdin)
#define fout(x) freopen(x, "w", stdout)
using namespace std;
typedef long long ll;
typedef pair<int, int> pii;
const int N=5e4+7;
const ll INF=1e15;
struct node{
    int v; ll w;
    bool operator<(const node a) const{
        return w>a.w;
    }
};
priority_queue<node> q;
struct query{
    int u, v, id;
};
int k, n, m, o;
ll dis1[N], dis2[N], res[N];
vector<pii> G[N], H[N];

void dij(int l, int r, int st, ll *dis, vector<pii> *G){
    fill(dis+l, dis+r+1, INF);
    q.push({st, dis[st]=0});
    while(!q.empty()){
        int u=q.top().v; ll w=q.top().w; q.pop();
        if(w!=dis[u]) continue;
        for(auto v:G[u]) 
            if(dis[v.first]>w+v.second && l<=v.first && v.first<=r) 
                q.push({v.first, dis[v.first]=w+v.second});
    }
}

void solve(int l, int r, vector<query> &q){
    if(l>r) return;
    int mid=l+r>>1;
    vector<query> ls, rs, now;
    for(auto x:q)
        if(x.v/k<mid)
            ls.emplace_back(x);
        else if(x.u/k>mid)
            rs.emplace_back(x);
        else 
            now.emplace_back(x);
    solve(l, mid-1, ls), solve(mid+1, r, rs);
    rep(u, mid*k, mid*k+k-1){
        dij(l*k, mid*k+k-1, u, dis1, H);
        dij(mid*k, r*k+k-1, u, dis2, G);
        for(auto x:now) res[x.id]=min(res[x.id], dis1[x.u]+dis2[x.v]);
    }
}

signed main(){
    // fin("toll.in"), fout("toll.out");
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
    cin>>k>>n>>m>>o;
    rep(i, 1, m){
        int u, v, w;
        cin>>u>>v>>w;
        G[u].emplace_back(v, w);
        H[v].emplace_back(u, w);
    }
    vector<query> q; query tmp;
    rep(i, 0, o-1){
        cin>>tmp.u>>tmp.v, tmp.id=i;
        if(tmp.u/k>tmp.v/k) continue;
        q.emplace_back(tmp);
    }
    fill(res, res+o, INF);
    solve(0, (n-1)/k, q);
    rep(i, 0, o-1) cout<<(res[i]==INF?-1:res[i])<<'\n';
}
