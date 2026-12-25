分开考虑两个询问。

对于第二个操作，拆分成两条链，然后考虑在树上 dfs 的过程中把当前遍历的点以及其所有祖先加入字典树，然后我们在字典树上对于每个点 $u$ 求出原树上深度最深的点 $v$ 使得插入这个点的点权 $a_v$ 后字典树上存在点 $u$，我们记 $dp_{u} = dep_v$，那么查询一条链时只要视字典树上只存在 $dp_{u} \geq dep_{lca}$ 的节点 $u$，也就是不走 $dp_{u} < dep_{lca}$ 的点，然后用一样的贪心处理异或最大值。在完成对一个点的 dfs 后需要记得撤销操作。

对于第一个操作，子树限制变为 dfs 序区间限制，记这个区间限制为 $[L,R]$，我们把询问挂在 $R$ 上，从小到大对区间做扫描线，相仿的，扫描线的过程中对于字典树上每个点 $u$ 维护最大的点 $v$ 使得插入 dfs 序为 $v$ 的原树上的节点的点权后字典树上存在点 $u$，记这个值为 $dp_{u}$，在贪心求异或最大值时只走 $dp_{u} \geq L$ 的点即可。

时间复杂度依然是 $O(n \log V)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 1e5+114;
int n,a[maxn];
vector<int> E[maxn];
int dep[maxn],sz[maxn],son[maxn],top[maxn],father[maxn];
int L[maxn],R[maxn],dfncnt;
int node[maxn];
/*树剖*/
void dfs1(int u,int fa){
    father[u]=fa;
    sz[u]=1;
    L[u]=++dfncnt;
    node[dfncnt]=u;
    dep[u]=dep[fa]+1;
    for(int v:E[u]){
        if(v!=fa){
            dfs1(v,u);
            sz[u]+=sz[v];
            if(sz[v]>sz[son[u]]) son[u]=v;
        }
    }
    R[u]=dfncnt;
}
void dfs2(int u,int tp){
    top[u]=tp;
    if(son[u]!=0) dfs2(son[u],tp);
    for(int v:E[u]){
        if(v!=father[u]&&v!=son[u]) dfs2(v,v);
    }
}
int LCA(int u,int v){
    while(top[u]!=top[v]){
        if(dep[top[u]]<dep[top[v]]) swap(u,v);
        u=father[top[u]];
    }
    if(dep[u]<dep[v]) swap(u,v);
    return v;
}
/*字典树*/
int tot,rt;
int tr[maxn*31],ls[maxn*31],rs[maxn*31];
vector< pair<int,int> > del[maxn];
void ins(int x,int tm,int p){
    int u=rt;
    for(int i=30;i>=0;i--){
        if((1<<i)&x){
            if(rs[u]==0) rs[u]=++tot;
            u=rs[u];
            if(tm>tr[u]) del[p].push_back(make_pair(u,tr[u])),tr[u]=tm;            

        }else{
            if(ls[u]==0) ls[u]=++tot;
            u=ls[u];
            if(tm>tr[u]) del[p].push_back(make_pair(u,tr[u])),tr[u]=tm;
        }
    }
}
void delet(int p){
    while(del[p].size()>0){
        tr[del[p].back().first]=del[p].back().second;
        del[p].pop_back();
    }
}
int ask(int x,int ltm){
    //>=ltm
    int u=rt,ans=0;
    for(int i=30;i>=0;i--){
        if((1<<i)&x){
            if(tr[ls[u]]>=ltm){
                u=ls[u];
                ans+=(1<<i);
            }else u=rs[u];
        }else{
            if(tr[rs[u]]>=ltm){
                u=rs[u];
                ans+=(1<<i);
            }else u=ls[u];
        }
    }
    return ans;
}
/*处理询问*/
int answer[maxn],q;
int type[maxn],X[maxn],Y[maxn],Z[maxn],lca[maxn];
vector<int> opt1[maxn];//(r id)
vector<int> opt2[maxn];//(x id)
void solve1(int u){
    ins(a[u],dep[u],u);
    for(int id:opt2[u]){
        answer[id]=max(answer[id],ask(Z[id],dep[lca[id]]));
    }
    for(int v:E[u]){
        if(v!=father[u]) solve1(v);
    }
    delet(u);
}
void solve2(){
    for(int i=1;i<=tot;i++) tr[i]=ls[i]=rs[i]=0;
    tot=0;
    rt=++tot;
    for(int i=1;i<=n;i++){
        ins(a[node[i]],i,i);
        for(int id:opt1[i]){
            answer[id]=max(answer[id],ask(Z[id],L[X[id]]));
        }
    }
}
/*主函数*/
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>q;
    for(int i=1;i<=n;i++){
        cin>>a[i];
    }
    for(int i=1;i<n;i++){
        int u,v;
        cin>>u>>v;
        E[u].push_back(v);
        E[v].push_back(u);
    }
    dfs1(1,0);
    dfs2(1,1);
    for(int i=1;i<=q;i++){
        cin>>type[i];
        if(type[i]==1){
            cin>>X[i];
            cin>>Z[i];
            opt1[R[X[i]]].push_back(i);
        }else{
            cin>>X[i]>>Y[i]>>Z[i];
            lca[i]=LCA(X[i],Y[i]);
            opt2[X[i]].push_back(i);
            opt2[Y[i]].push_back(i);
        }
    }
    rt=++tot;
    solve1(1);
    solve2();
    for(int i=1;i<=q;i++) cout<<answer[i]<<'\n';
    return 0;
}
```
