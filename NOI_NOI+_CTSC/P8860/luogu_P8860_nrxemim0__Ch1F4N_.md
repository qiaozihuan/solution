考虑进行操作的过程，$1 \to n$ 的路径数量会不断地减少，直到具有某种唯一性。

这种唯一性与操作中涉及的边强相关，不妨记录一条 $1 \to n$ 的路径的代表元集合是路径中经过的被操作涉及的边构成的集合，我们发现最终状态下代表元集合是唯一的。

证明是显然的，如果存在两个不同的代表元集合 $S,T$，那么对于最小的 $u$ 满足 $u$ 不同时处于或同时不处于 $S,T$ 中，由于存在不经过 $u$ 的路径，所以 $u$ 会被删去也就是同时不处于 $S,T$ 中，这与假设矛盾。

同时我们发现确定了最后的代表元集合就能确定出每次操作是否会成功。

考虑找出这个代表元集合，我们考虑从路径的角度考虑这件事，对于两条代表元分别为 $S,T$ 的路径，如果 $S \not = T$，依然找到最小的 $u$ 满足 $u$ 不同时处于或同时不处于 $S,T$ 中，根据上面的分析最终的代表元集合不会包括 $u$，所以 $S,T$ 中包含 $u$ 那个就会被淘汰掉。

注意到这个过程等价于从前往后考虑每次操作，尽可能地不选当前操作涉及的边进入最终的路径，如果对于一条边将其的权值设置为第一次被操作涉及的时间，定义一条路径的时间序列为 $t$，如果路径经过了权值为 $i$ 的则 $t_i=1$ 否则 $t_i=0$，我们实际上希望最小化 $t$ 的字典序。

用主席树维护最短路的过程即可，快速比较两棵树可以通过维护子树哈希值实现，时间复杂度 $O((n+m) \log n \log q)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 2e5+114;
int tr[maxn*200],ls[maxn*200],rs[maxn*200];
#define ull unsigned long long
ull sum[maxn*200];
ull val[maxn*200];
mt19937_64 rd(time(0));
int tot;
int n,m,q;
void pushup(int cur){
    tr[cur]=tr[ls[cur]]+tr[rs[cur]];
    sum[cur]=sum[ls[cur]]+sum[rs[cur]];
}
bool cmp(int u,int v,int lt,int rt){
    if(lt==rt){
        return tr[u]>tr[v];
    }
    int mid=(lt+rt)>>1;
    if(sum[ls[u]]==sum[ls[v]]) return cmp(rs[u],rs[v],mid+1,rt);
    else return cmp(ls[u],ls[v],lt,mid);
}
void ins(int &cur,int lst,int lt,int rt,int pos){
    cur=++tot;
    tr[cur]=tr[lst];
    sum[cur]=sum[lst];
    ls[cur]=ls[lst];
    rs[cur]=rs[lst];
    if(lt==rt){
        tr[cur]=1;
        sum[cur]=val[pos];
        return ;
    }
    int mid=(lt+rt)>>1;
    if(pos<=mid) ins(ls[cur],ls[lst],lt,mid,pos);
    else ins(rs[cur],rs[lst],mid+1,rt,pos);
    pushup(cur);
}
struct node{
    int root,u;
    node(int Root=0,int U=0){
        root=Root,u=U;
    }
    bool operator<(const node &x)const{
        if(sum[x.root]==sum[root]) return root>x.root;
        return cmp(root,x.root,1,q);
    }
};
priority_queue<node> Q;
node dis[maxn];
int use[maxn];
int vis[maxn];
int del[maxn];
vector< pair<int,int> > E[maxn];//(v,id)
int ans[maxn];
int rk[maxn];
void Out(int cur,int lt,int rt){
    if(lt==rt){
        int output=(tr[cur]^1);
        if(ans[rk[lt]]==1) output=0;
        if(ans[rk[lt]]==2) output=0;
        cout<<output<<"\n";
        if(output==1) ans[rk[lt]]=1;
        else ans[rk[lt]]=2;
        return ;
    }
    int mid=(lt+rt)>>1;
    Out(ls[cur],lt,mid);
    Out(rs[cur],mid+1,rt);
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>m>>q;
    for(int i=1;i<=m;i++){
        int u,v;
        cin>>u>>v;
        E[u].push_back(make_pair(v,i));
    }
    for(int i=1;i<=q;i++) val[i]=rd();
    for(int i=1;i<=q;i++){
        int x;
        cin>>x;
        del[x]=(del[x]==0?i:del[x]);
        rk[i]=x;
    }   
    use[1]=1;
    dis[1].u=1;
    Q.push(dis[1]);
    while(Q.size()>0){
        int u=Q.top().u;
        Q.pop();
        if(vis[u]==1) continue;
        vis[u]=1;
        for(pair<int,int> nxt:E[u]){
            int v=nxt.first,id=nxt.second;
            int upd=0;
            if(del[id]==0) upd=dis[u].root;
            else ins(upd,dis[u].root,1,q,del[id]);
            //cout<<u<<"->"<<v<<" "<<del[id]<<" "<<tr[dis[u].root]<<"->"<<tr[upd]<<"\n";
            if(use[v]==0||cmp(dis[v].root,upd,1,q)==true){
                use[v]=1;
                dis[v].u=v;
                dis[v].root=upd;
                Q.push(dis[v]);
            }
        }
    }
    Out(dis[n].root,1,q);
    return 0;
}
```
