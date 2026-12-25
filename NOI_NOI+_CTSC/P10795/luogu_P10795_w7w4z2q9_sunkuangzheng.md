$\textbf{P10975}$

路径问题直接点分治，我们在路径的 $\min$ 一侧统计贡献。记分治中心 $rt$ 到 $u$ 的最小值记为 $pr_u$，则相当于路径有 $pr$ 和 $b$ 两条限制，二维数点即可。注意 $\min$ 在分治中心时会算重，要减去多算的。

时间复杂度 $\mathcal O(n \log^2 n)$，需要轻度卡常。

```cpp
/**
 *    author: sunkuangzheng
 *    created: 20.07.2024 13:06:11
**/
#include<bits/stdc++.h>
#ifdef DEBUG_LOCAL
#include <mydebug/debug.h>
#else
#define debug(...) 0
#endif
using ll = int;
const int N = 5e5+5;
using namespace std;
int T,n,a[N],b[N],u,v,siz[N],rt,tt,f,vis[N],pre[N],fp[N]; vector<int> _g[N]; long long ans1,ans2,ans[N];
#define ff for(int v : _g[u]) if(!vis[v] && v != f)
vector<int> tp;
int mx = 0;
vector<tuple<int,int,int,int>> g;
struct fwt{
    ll t[N]; ll re;
    void upd(int x,ll p){for(;x <= n + 1;x += x & -x) t[x] += p;}
    ll qry(int x){for(re = 0;x;x -= x & -x) re += t[x]; return re;}
    ll sum(int l,int r){return (l <= r ? qry(r) - qry(l - 1) : 0);}
}t;
inline void add_p(int x,int y,int val){g.emplace_back(-x,0,y,val);};
inline void add_qry(int l,int r,int ql,int qr,int id){
    mx = max(mx,id); 
    g.emplace_back(-l,ql,qr,id);
}inline void solve(){
    sort(g.begin(),g.end());
    for(auto [x,tp,y,id] : g){
        if(!tp) t.upd(y,id); else ans[id] += (t.qry(y) - t.qry(tp - 1)); 
    }for(auto [x,tp,y,id] : g){
        if(!tp) t.upd(y,-id);
    }return ;
}void clr(){mx = 0; for(auto [x,t,y,id] : g) if(t) ans[abs(id)] = 0; g.clear();}
void dfs1(int u,int f,int sz){
    siz[u] = 1; int mx = 0;
    ff dfs1(v,u,sz),siz[u] += siz[v],mx = max(mx,siz[v]);
    if(mx = max(mx,sz - siz[u]),mx < tt) tt = mx,rt = u;
}void dfs3(int u,int f,int vl){vl = min(vl,a[u]),pre[u] = vl,tp.emplace_back(u); ff dfs3(v,u,vl);}
void slv(int u,int op,int vl){
    debug(u);
    if(op == -1) tp.clear(),dfs3(u,0,a[vl]);
    if(op == 1){ tp.clear(),tp.push_back(u),pre[u] = a[u]; ff dfs3(v,u,a[u]);}
    clr(); 
    for(int i : tp){
        add_p(pre[i],b[i],1); 
        int x = fp[pre[i]]; debug(pre[i],b[i],x);
        if(b[i] <= b[x]) add_qry(pre[i],n,b[x],n,i);
        if(b[i] >= b[x]) add_qry(pre[i],n,1,b[x],i);
        if(x == vl){
            if(b[i] <= b[x]) add_qry(pre[i],n,b[x],n,i + n);
            if(b[i] >= b[x]) add_qry(pre[i],n,1,b[x],i + n);
        }
    }solve(); 
    for(int i : tp)
        debug(i,ans[i]),
    	ans1 += op * fp[pre[i]] * ans[i],
		ans2 -= op * fp[pre[i]] * ans[i + n];
	debug(ans1,ans2);
}void dfs2(int u){
    vis[u] = 1,slv(u,1,u);
    ff slv(v,-1,u);
    ff tt = 1e9,dfs1(v,u,siz[v]),dfs2(rt);
}int main(){
    // freopen("1.in","r",stdin),freopen("1.out","w",stdout);
    ios::sync_with_stdio(0),cin.tie(0);
    cin >> n; vector<int> c,d;
    for(int i = 1;i <= n;i ++) cin >> a[i],c.push_back(a[i]);
    for(int i = 1;i <= n;i ++) cin >> b[i],d.push_back(b[i]);
    pre[0] = n;
    sort(c.begin(),c.end()),sort(d.begin(),d.end()),d.erase(unique(d.begin(),d.end()),d.end());
    for(int i = 1;i <= n;i ++) a[i] = lower_bound(c.begin(),c.end(),a[i]) - c.begin() + 1,
                               b[i] = lower_bound(d.begin(),d.end(),b[i]) - d.begin() + 1,
                               fp[a[i]] = i; 
    for(int i = 1;i < n;i ++) cin >> u >> v,_g[u].push_back(v),_g[v].push_back(u);
    tt = 1e9,dfs1(1,0,n),dfs2(rt); 
    debug(ans2),assert(ans2 % 2 == 0),cout << ans1 + ans2 / 2 << "\n";
    fprintf(stderr,"%.3lf ms\n",1e3 * clock() / CLOCKS_PER_SEC);
}
```
