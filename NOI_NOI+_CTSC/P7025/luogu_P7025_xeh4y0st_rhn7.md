对于这种点不相交路径问题，第一时间想到点双。

下面令起点为 $s$，终点为 $t$。

首先，$s$ 和 $t$ 一定在同一个点双内，否则一定经过割点，最多一条路径。于是可以对每个点双独立考虑。

任取一个度数 $\ge 3$ 的点作为 $s$，任选 $s$ 的三个邻居 $a,b,c$ 作为三条路径的第二个点，如果找不到显然寄了。

否则我们把 $s$ 删了，由点双的性质，删去一个点后依然连通。

于是以 $a$ 为根建出 dfs 树，找到 $\operatorname{LCA}(b,c)$ 作为 $t$。显然 $a \to t$，$b \to t$，$c \to t$ 是不交的，由于我们先前把 $s$ 删了，这三条路径也不包含 $s$。

于是做完了，时间复杂度 $O(n+m)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5;
int t,n,m,u,v,vis[N],cnt,dfn[N],tot,low[N],st[N],tp,vis2[N],a[N],la,d[N],fa[N];
vector<int> G[N],scc[N];
void dfs(int x,int fa){
    dfn[x]=low[x]=++tot;st[++tp]=x;
	for(int y:G[x]){
		if(y==fa) continue;
        if(!dfn[y]){
            dfs(y,x);
            low[x]=min(low[x],low[y]);
            if(low[y]>=dfn[x]){
                cnt++;
                do{
                    scc[cnt].push_back(st[tp]);
				}while(st[tp--]!=y);
                scc[cnt].push_back(x);
            }
        }else low[x]=min(low[x],dfn[y]);
    }
}
void dfs2(int x){
    for(int y:G[x]){
        if(!vis2[y]) continue;
        vis2[y]=0;fa[y]=x;
        d[y]=d[x]+1;dfs2(y);
    }
}
int ans1[N],l1,ans2[N],l2,ans3[N],l3;
void solve(){
    cin>>n>>m;
    for(int i=1;i<=n;i++){
        G[i].clear(),scc[i].clear(),vis[i]=fa[i]=dfn[i]=vis2[i]=0;
    }
    cnt=tot=0;
    while(m--){
        cin>>u>>v;
        G[u].push_back(v);
        G[v].push_back(u);
    }
    for(int i=1;i<=n;i++){
        if(!dfn[i]) tp=0,dfs(i,0);
    }
    for(int i=1;i<=cnt;i++){
        int s=-1;
        for(int j:scc[i]) vis2[j]=1;
        for(int j:scc[i]){
            la=0;
            for(int k:G[j]){
                if(vis2[k]) a[++la]=k;
            }
            if(la>=3){s=j;break;}
        }
        if(s==-1){
            for(int j:scc[i]) vis2[j]=0;
            continue;
        }
        vis2[s]=vis2[a[1]]=0;dfs2(a[1]);
        int x=a[2],y=a[3];l1=l2=l3=0;
        while(x!=y){
            if(d[x]<d[y]) ans3[++l3]=y,y=fa[y];
            else ans2[++l2]=x,x=fa[x];
        }
        int t=x;
        while(x!=a[1]) ans1[++l1]=x,x=fa[x];
        cout<<s<<' '<<t<<'\n';
        cout<<l1+2<<' '<<s<<' '<<a[1]<<' ';
        for(int i=l1;i;i--) cout<<ans1[i]<<' ';
        cout<<'\n';
        cout<<l2+2<<' '<<s<<' ';
        for(int i=1;i<=l2;i++) cout<<ans2[i]<<' ';
        cout<<t<<'\n';
        cout<<l3+2<<' '<<s<<' ';
        for(int i=1;i<=l3;i++) cout<<ans3[i]<<' ';
        cout<<t<<'\n';
        return;
    }
    cout<<"-1\n";
}
int main(){
    ios::sync_with_stdio(0);
    cin>>t;
    while(t--) solve();
    return 0;
}
```
