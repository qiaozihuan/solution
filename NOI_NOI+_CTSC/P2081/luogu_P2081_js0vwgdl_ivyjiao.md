### 题意简述：

给出一棵树或基环树，有边权，任选一个点出发，每个点只能走一次，直到走到不能走为止，求期望路径长度。

### $\text{subtask}~1$，测试点 $1\sim 5$：

我们约定：

1. 此树以 $1$ 为根。
2. $s_u$ 为 $u$ 的儿子数量。
3. $w_{u,v}$ 为边 $(u,v)$ 的长度。
4. $down_u$ 为从 $u$ 出发，第一步向任意儿子走，期望的路径长度。
5. $up_u$ 为从 $u$ 出发，第一步向父亲走，期望的路径长度。
5. $ans_u$ 为从 $u$ 出发，期望的路径长度。

由于我是使用 vector 存图的，所以 $s_u=G_u$ 的大小 $-1$，$w_{u,v}$ 能直接得到。

对于 $down_u$，因为每个点只能走一次，所以走到儿子之后一定不会再走回父亲 $u$。所以：

$$down_u=\dfrac{\sum_{v~\text{is a son of}~u} (w_{u,v}+down_v)}{son_u}$$

对于 $up_u$，我们先走到 $fa_u$，长度为 $w_{fa,u}$，接下来我们有两种可能：继续向父亲走或者向兄弟节点走，由于不能走回来，所以期望为：

$$up_u=w_{fa,u}+\dfrac{up_{fa}+down_{fa}\times son_{fa}-down_u-w
_{fa,u}}{son_{fa}+1-1}$$

简化得：

$$up_u=w_{fa,u}+\dfrac{up_{fa}+down_{fa}\times son_{fa}-down_u-w
_{fa,u}}{son_{fa}}$$

容易发现这个东西需要用到 $w_{fa,u}$，很不方便，于是我们直接从 $u$ 更新每个儿子 $v$，得：

$$up_v=w_{u,v}+\dfrac{up_u+down_u\times son_u-down_v-w
_{u,v}}{son_u}$$

特殊情况为没有父亲的根节点 $1$，$up_1=0$；当 $u=1$ 时，$up_v=w_{u,v}$。

对于 $ans_u$，我们要特判没有父亲的根节点 $1$，所以得：

$$ans_u=\begin{cases}
  down_u & u=1 \\
  \dfrac{up_u+down_u\times son_u}{son_u+1} &u\neq 1
\end{cases}$$

其实对于 $ans_u$，两种情况是可以合并的，但是对于 $up_u$ 不行，因为会出现除以 $0$ 的情况从而过不去样例 $1$，但是能过所有数据。

最后的答案就是：

$$rans=\dfrac{\sum_{i=1}^n ans_i}{n}$$

时间复杂度 $O(n)$。

然而如果只有这些，那这题也就是绿题，所以难点一定在后面。

### $\text{subtask}~2$，测试点 $6\sim 10$：

一个经典的 trick：基环树处理其它节点后单独处理环上的点。

对于此题，我们把每个环上的节点都看作是一个根，有且只有一些（可能没有）环外节点做它的子树。

我们先把环上的点记录下来，然后以每个环上节点 $u$ 为根求一遍它和子树的 $down$。

那么我们对于环上的每个节点 $u$ 记录其与左右的环上节点的距离 $dis_{u,0},dis_{u,1}$。对于环上的每个节点，显然可以顺时针或逆时针走（这两个本质相同），概率各为 $P=\dfrac 1 2$，由于 $u$ 是其子树的根，那么环上左右两个节点都是它的父亲，所以更改的是 $up_u$。

如果是顺时针就一直往右走直到走回来，如果是逆时针就一直往左走直到走回来。按顺序走到 $v$ 时，这一步长度为 $dis_{j,0/1}$。由于不能往回走，也不能走回 $u$。所以得到：

$$up_u=\begin{cases}
  up_u+P\times(dis_{v,0/1}+down_v) & nxt=u \\
  up_u+P\times(dis_{v,0/1}+\dfrac{down_v\times son_v}{son_v+1}) & nxt\neq u
\end{cases}$$

因为我们还要在下个走到的节点加上走在环上对 $up_u$ 的贡献，所以除以的是 $son_v+1$ 不是 $son$。

其中 $nxt$ 为你下一个要走到的点，$son_v+1$ 意义为 $son_v+2-1$（$2$ 是父亲个数）。

继续走在环上的概率变为 $P=\dfrac{P}{son_v+1}$。

然后对于每个环上根节点的子树，求一遍子树的 $up$。由于父亲不只有一个了，所以要对原式进行一些修改（$f_u$ 为 $u$ 的父亲个数）：

$$down_u=\dfrac{\sum_{v~\text{is a son of}~u} (w_{u,v}+down_v)}{son_u}$$

好吧这个不用改。

$$up_v=w_{u,v}+\dfrac{up_u\times f_u+down_u\times son_u-down_v-w
_{u,v}}{son_u+f_u-1}$$

$$ans_u=\dfrac{up_u\times f_u+down_u\times son_u}{son_u+f_u}$$

$$rans=\dfrac{\sum_{i=1}^n ans_i}{n}$$

时间复杂度 $O(m^2+n)$，$m$ 为环上节点数。

代码：

```cpp
#include<bits/stdc++.h>
#define PII pair<int,int>
#define fi first
#define se second
using namespace std;
const int N=1e6+1;
int n,m,u,v,w,f[N],dfn[N],p[N],dis[N][2],sum,pos;
double down[N],up[N],ans[N],rans;
bool vis[N],flag;
vector<PII>G[N];
void get1(int u,int fa){
    for(int i=0;i<G[u].size();i++){
        int v=G[u][i].se,w=G[u][i].fi;
        if(v==fa||vis[v]) continue;
        if(!f[v]) f[v]=1;
        get1(v,u);
        down[u]+=down[v]+w;
    }
    if(G[u].size()-f[u]) down[u]/=(G[u].size()-f[u]);
}
void get2(int u,int fa){
    for(int i=0;i<G[u].size();i++){
        int v=G[u][i].se,w=G[u][i].fi;
        if(v==fa||vis[v]) continue;
        if(G[u].size()-1) up[v]=w+(up[u]*f[u]+down[u]*(G[u].size()-f[u])-down[v]-w)/(G[u].size()-1);
        else up[v]=w;
        get2(v,u);
    }
    ans[u]=(up[u]*f[u]+down[u]*(G[u].size()-f[u]))/G[u].size();
}
void dfs1(int u,int fa){
	vis[u]=1;
	for(int i=0;i<G[u].size();i++){
        int v=G[u][i].se;
        if(v==fa) continue;
        if(vis[v]){
        	pos=v;
        	return;
        }
        dfs1(v,u);
        if(pos){
        	if(flag) vis[u]=0;
	        if(pos==u) flag=1;
        	return;
        }
	}
	vis[u]=0;
}
void dfs2(int u,int fa){
	dfn[u]=++sum;
	p[sum]=u;
	f[u]=2;
	for(int i=0;i<G[u].size();i++){
        int v=G[u][i].se,w=G[u][i].fi;
        if(v!=fa&&vis[v]){
			if(!dfn[v]) dfs2(v,u);
			dis[dfn[u]][1]=dis[dfn[v]][0]=w;
			break;
        }
	}
}
int nxt(int x){
	return x==sum? 1:x+1;
}
int lst(int x){
	return x==1? sum:x-1;
}
signed main(){
    cin>>n>>m;
    for(int i=1;i<=m;i++){
        cin>>u>>v>>w;
        G[u].push_back({w,v});
        G[v].push_back({w,u});
    }
    if(m==n-1){
	    get1(1,0);
	    get2(1,0);
    }
    else{
    	dfs1(1,0);
    	dfs2(pos,0);
    	for(int i=1;i<=sum;i++) get1(p[i],0);
    	for(int i=1;i<=sum;i++){
			int x=p[i];
			double P=0.5;
			for(int j=nxt(i);j!=i;j=nxt(j)){
				int y=p[j];
				if(nxt(j)==i) up[x]+=P*(dis[j][0]+down[y]);
				else up[x]+=P*(dis[j][0]+down[y]*(G[y].size()-2)/(G[y].size()-1));
				P/=(G[y].size()-1);
			}
			P=0.5;
			for(int j=lst(i);j!=i;j=lst(j)){
				int y=p[j];
				if(lst(j)==i) up[x]+=P*(dis[j][1]+down[y]);
				else up[x]+=P*(dis[j][1]+down[y]*(G[y].size()-2)/(G[y].size()-1));
				P/=(G[y].size()-1);
			}
    	}
    	for(int i=1;i<=sum;i++) get2(p[i],0);
    }
    for(int i=1;i<=n;i++) rans+=ans[i];
    printf("%.5f",rans/n);
}
```
