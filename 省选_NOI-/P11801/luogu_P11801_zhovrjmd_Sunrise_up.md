## 思路

对于任意点 $u$，定义免费连通块 $C_u$，表示所有满足的点 $v$ 构成的连通块：存在从 $u$ 到 $v$ 的路径，路径上所有点编号均 $\le u$。

那么 $C_u$ 一定是连通的，并且我们在 $C_u$ 内任意移动，权值不变。

假设当前连通块的最大点为 $mx$，若要从当前连通块 $C_{mx}$ 走到块外的点，必须经过一个与 $C_{mx}$ 相邻的编号的点，这个节点会成为新的前缀最大值，并且权值 $+1$。

那我们贪心的选择走到相邻的最大编号的点，这是最优的，下面是原因：
  
若走到相邻的最大点 $mx'>mx$，则新的免费连通块 $C_{mx'}$ 会包含原连通块 $C_{mx}$，且所有与 $C_{mx}$ 相邻的点都能被免费到达。

要让 $s$ 到 $t$ 的权值最小，等价于从 $C_s$ 开始扩展，找到最小的扩展次数，使得扩展后的连通块包含 $t$。

假设按照上面扩展的方式扩展到最小的 $C_k$ 包含 $t$，那 $s$ 到 $t$ 的所有路径中，路径上最大点编号的最小值 $mi\le k$；

求 $mi$ 就是求最小瓶颈路，将原图的每条无向边 $(u,v)$ 的权值设为 $\max(u,v)$ 即可用 Kruskal 重构树求解。

那这个扩展的次数怎么求？我们可以对于每个 $C_x$，和将要扩展到的连通块 $C_y$，$x$ 和 $y$ 连一条边，构成了一颗树，那每扩展一次，就往上跳一个点，可以使用倍增优化。

## 代码

时间复杂度 $O(n\log n)$。
```
#include<bits/stdc++.h>
using namespace std;
const int N=200001;
int n,m,f[2*N],cnt,fa[2*N],dp[2*N],st[2*N][21],va[2*N],q,x,y,f2[N],st2[N][21],mx[N],ww[N],ans;
struct node{int u,v,w;}p[N];
vector<int> e[N];
bool cmp(node x,node y){return x.w<y.w;}
int find(int x){return f[x]==x?x:f[x]=find(f[x]);}
void merge(int x,int y){f[find(x)]=find(y);}
int find2(int x){return f2[x]==x?x:f2[x]=find2(f2[x]);}
void merge2(int x,int y){f2[find2(x)]=find2(y);}
int lca(int x,int y){
    if(dp[x]<dp[y])swap(x,y);
    for(int i=20;i>=0;i--)if((1<<i)<=dp[x]-dp[y])x=st[x][i];
    if(x==y)return x;
    for(int i=20;i>=0;i--)if(st[x][i]!=st[y][i])x=st[x][i],y=st[y][i];
    return fa[x];
}
vector<int> g[2*N];
void dfs(int x,int faf){
    fa[x]=st[x][0]=faf,dp[x]=dp[faf]+1;
    for(int k:g[x])if(k!=faf)dfs(k,x);
}
int main(){
    ios::sync_with_stdio(0);cin.tie(0);
    cin>>n>>m>>q;
    for(int i=1;i<=2*n;i++)f[i]=fa[i]=i;
    for(int i=1;i<=n;i++)f2[i]=mx[i]=ww[i]=i;
    for(int i=1;i<=m;i++){
        cin>>p[i].u>>p[i].v;
        p[i].w=max(p[i].u,p[i].v);
        e[p[i].u].push_back(p[i].v);
        e[p[i].v].push_back(p[i].u);
    }
    sort(p+1,p+m+1,cmp);
    for(int x=1;x<=n;x++){
        for(auto y:e[x]){//计算x能跳到的最大节点mx[x]
            if(y<x)mx[x]=max(mx[x],ww[find2(y)]);
            else mx[x]=max(mx[x],y);
        }
        ww[x]=mx[x];
        for(auto y:e[x]){//合并x和更小的点的连通块，更新连通块的最大可跳点
    	    if(y<x&&find2(x)!=find2(y))ww[find2(y)]=max(ww[find2(y)],ww[find2(x)]),merge2(x,y);
		}
        st2[x][0]=mx[x];
    }
    cnt=n;
    for(int i=1;i<=m;i++){
        if(find(p[i].u)!=find(p[i].v)){
            int fu=find(p[i].u),fv=find(p[i].v);
            g[++cnt].push_back(fu),g[fu].push_back(cnt);
            g[cnt].push_back(fv),g[fv].push_back(cnt);
            merge(p[i].u,cnt),merge(p[i].v,cnt);
            va[cnt]=p[i].w;
        }
    }
    dfs(cnt,0);
    for(int k=1;k<=20;k++){
        for(int i=1;i<=cnt;i++)st[i][k]=st[i][k-1]?st[st[i][k-1]][k-1]:0;
        for(int i=1;i<=n;i++)st2[i][k]=(st2[i][k-1]?st2[st2[i][k-1]][k-1]:0);
	}
    while(q--){
        cin>>x>>y,ans=1;
        int mm=va[lca(x,y)];
        if(x<mm){
        	for(int k=20;k>=0;k--)if(st2[x][k]&&st2[x][k]<mm)ans+=(1<<k),x=st2[x][k];
    		ans++;
		}
        cout<<ans<<'\n';
    }
}
```
