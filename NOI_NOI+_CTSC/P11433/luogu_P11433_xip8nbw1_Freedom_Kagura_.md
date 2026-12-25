前言：看到题解区没有解释官方题解的补一下

同样是去找三角形，看到其他题解都是打乱加点的顺序，而官方给的是，对一个已有三角形拆分成 $2$ 个新三角形

先按照顺序去找三角形，但不太可能恰好找到 $n$ 个，但是可以至少找到 $\lfloor \frac{2}{3} \cdot n \rfloor$ 个三角形，那么就相当于至少还有 $3 \cdot n$ 个点是还没有用的

若此时剩下的点还可构造出新三角形，那么就贪心的去构造

然后一共有 $2 \cdot n$ 个三角形与 $3 \cdot n$ 个未用的点，那么至少有 $n$ 个不相交的三角形是包含先前未用的 $2$ 个点

然后就可以去破环原有三角形，去同时构造 $2$ 个新三角形，这部分是 $O(n^3)$ 的。

```cpp
#include<bits/stdc++.h>
const int MAXN=1805;
int T,n,m,N;
std::vector <int> edge[MAXN],w_edge[MAXN][MAXN];//边所在三角形
std::vector <std::pair<int,int> > a_edge[MAXN];//每个点的可用边
bool is_edge[MAXN][MAXN],used[MAXN];
std::vector <std::vector<int> > ans;
inline void init(){
    ans.clear();
    for(int i=1;i<=N;i++) edge[i].clear(),a_edge[i].clear(),used[i]=0;
    for(int i=1;i<=N;i++) for(int j=1;j<=N;j++) is_edge[i][j]=0,w_edge[i][j].clear();
}
inline void add_edge(int u,int v,int w){
    if(!is_edge[u][w]||!is_edge[v][w]||!is_edge[u][v]) return;
    if(a_edge[w].size()>10) return;
    int du(0),dv(0);
    for(auto e:a_edge[w]){
        if(e.first==u||e.second==u) ++du;
        if(e.first==v||e.second==v) ++dv;
    }
    if(du>3||dv>3) return;
    a_edge[w].emplace_back(u,v);
    w_edge[u][v].emplace_back(w),w_edge[v][u].emplace_back(w);
}
inline void rem_edge(int u,int v){//选出三角形后将边去除
    for(auto w:w_edge[u][v])
        for(int i=0;i<a_edge[w].size();i++)
            if(a_edge[w][i]==std::pair <int,int> (u,v)||a_edge[w][i]==std::pair <int,int> (v,u)){
                std::swap(a_edge[w][i],a_edge[w].back());
                a_edge[w].pop_back();
                break;
            }
    w_edge[u][v].clear(),w_edge[v][u].clear();
}
inline void add_node(int u){
    used[u]=0;
    for(auto v:edge[u]) if(!used[v]) for(auto w:edge[v]) if(is_edge[u][w]) add_edge(u,v,w);
}
inline void rem_node(int u){//去除点
    used[u]=1;
    for(auto v:edge[u]) if(!used[v]) rem_edge(u,v);
}
inline void solve(){
    scanf("%d%d",&n,&m);
    N=6*n;//实际点数
    init();
    for(int i=1;i<=m;i++){
        int u,v;scanf("%d%d",&u,&v);
        edge[u].emplace_back(v),edge[v].emplace_back(u);
        is_edge[u][v]=is_edge[v][u]=1;
    }
    for(int i=1;i<=N;i++) for(auto j:edge[i]) for(auto k:edge[j]) add_edge(i,j,k);//预处理出每一条边可能属于哪个三角形，与点所可能被包含的对边
    for(int step=1;step<=n;step++){
        bool found(0);
        for(int i=1;i<=N;i++){
            if(used[i]||a_edge[i].empty()) continue;
            std::vector <int> tr={i,a_edge[i][0].first,a_edge[i][0].second};
            found=1;
            ans.emplace_back(tr);
            rem_node(tr[0]),rem_node(tr[1]),rem_node(tr[2]);
            break;
        }
        if(found) continue;//开始重组优化
        for(int t=0;t<ans.size();t++){
            if(found) break;
            for(int i=0;i<3;i++) for(int j=i+1;j<3;j++){
                if(found) break;
                int x=ans[t][i],y=ans[t][j],z=ans[t][3-i-j];
                for(auto e1:a_edge[x]) for(auto e2:a_edge[y]){
                    if(found) break;
                    if(e1.first==e2.first||e1.first==e2.second||e1.second==e2.first||e1.second==e2.second) continue;
                    add_node(z);
                    rem_node(e1.first),rem_node(e1.second),rem_node(e2.first),rem_node(e2.second);
                    std::vector <int> tr1={e1.first,e1.second,x},tr2={e2.first,e2.second,y};
                    ans[t]=tr1,ans.emplace_back(tr2);
                    found=1;
                }
            }
        }
    }
    for(auto it:ans) printf("%d %d %d\n",it[0],it[1],it[2]);
}
signed main(){
    scanf("%d",&T);
    while(T--) solve();
}
```
