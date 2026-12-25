::::info[AI使用说明]
由 Deepseek V4.1-Flash-1017 润色。
::::

清新题，赛时犯了一堆奶龙错误。

条件对任意 $1\le i<j\le N$，$d(1,p_i)\le d(1,p_j)$，等价于：排列 $p$ 必须按节点深度分层，层内任意排列。设点 $1$ 深度为 $1$，深度 $i$ 共有 $tot_i$ 个点，则总方案数为

$$
all=\prod_{i=1}^{n} tot_i!.
$$

考虑 $K$ 如何刻画。对每一层 $i$，把该层节点按 dfs 序排好，求相邻节点距离的最大值，再折半，记为 $dx_i$。令

$$
d=\max_{i=1}^{n} dx_i.
$$

树的性质保证同层任意两点距离不超过 $2d$。再看排列中跨相邻层的两个位置：它们之间的距离最多为 $2d+1$。若超过 $2d+1$，把下层那个点换成它的父亲，就会得到同层距离大于 $2d$，矛盾。因此阈值分界为：

- $K<2d$：答案为 $0$；
- $K\ge 2d+1$：答案为 $all$；
- 只需特殊计算 $K=2d$。

下文称第 $i$ 层与第 $i+1$ 层的**交界距离**为：排列中最后一个第 $i$ 层节点与第一个第 $i+1$ 层节点之间的距离。因为排列按深度分层，每个相邻层对只有一个交界位置。

我们只需统计有多少交界距离会超过 $2d$。由于跨相邻层距离至多 $2d+1$，坏情况就是距离恰为 $2d+1$。称这样的点对为**坏点对**。设第 $i$ 层与第 $i+1$ 层之间的坏点对数为 $cnt_i$。

计数坏点对：设点对 $(u,v)$ 的 LCA 为 $x$，且 $u$ 在第 $i$ 层、$v$ 在第 $i+1$ 层，距离为 $2d+1$。则

$$
dep_x=i-d,
$$

并且 $u,v$ 必须分别来自 $x$ 的两个不同子树，深度分别为 $dep_x+d$ 和 $dep_x+d+1$。于是对每个 $x$，按子树分组统计其子树内深度为 $dep_x+d$ 和 $dep_x+d+1$ 的点数，用“总组合数减去同一子树内部组合数”即可得到跨子树坏点对数，并累加到 $cnt_{dep_x+d}$。这一步用 DSU on tree 维护按深度分桶的计数即可，复杂度 $O(n\log n)$。

得到 $cnt_i$ 后，第 $i$ 层与第 $i+1$ 层的交界不出现坏点对的概率为

$$
pb_i=1-\frac{cnt_i}{tot_i\,tot_{i+1}}.
$$

因此 $K=2d$ 时答案为

$$
all\cdot \prod_{i=1}^{n} pb_i,
$$

其中不存在的层对令 $pb_i=1$。之所以可以直接连乘，是因为坏层对不会相邻：若第 $i$ 与 $i+1$ 层、第 $i+1$ 与 $i+2$ 层同时存在坏点对，会推出同层距离大于 $2d$，矛盾。因此不同坏边界涉及的层不重叠，各层交界的坏事件互不影响。

答案为：

$$
\begin{cases}
0, & K<2d,\\[2mm]
all\cdot \prod_{i=1}^{n} pb_i, & K=2d,\\[2mm]
all, & K>2d.
\end{cases}
$$

实现时注意：`unordered_map` 容易 T，用桶 + 时间戳即可轻松通过。

```cpp
#include<bits/stdc++.h>
#define int  long long
using namespace std;
const int mod=1e9+7;
int ksm(int a,int p){
	if(p==0)return 1;
	int tmp=ksm(a,p/2);
	if(p&1)return tmp*tmp%mod*a%mod;
	else return tmp*tmp%mod;
}
int T,n,q,mxd,d;
vector<int>g[500005];
int dfn[500005],dep[500005],siz[500005],son[500005],dcnt;
vector<int>lis[500005];
int euler[1000005],ecnt,id[500005],st[20][1000005];
void dfs(int u,int fa){
	dep[u]=dep[fa]+1;
	lis[dep[u]].push_back(u);
	mxd=max(mxd,dep[u]);
	dfn[u]=++dcnt;
	euler[++ecnt]=u;
	st[0][ecnt]=u;
	id[u]=ecnt;
	siz[u]=1,son[u]=0;
	for(auto v:g[u]){
		if(v==fa)continue;
		dfs(v,u);
		euler[++ecnt]=u;
		st[0][ecnt]=u;
		siz[u]+=siz[v];
		if(!son[u]||siz[son[u]]<siz[v])son[u]=v;
	}
}
int lg[1000005];
int fac[500005];
int LCA(int u,int v){
	if(id[u]>id[v])swap(u,v);
	int k=lg[id[v]-id[u]+1];
	int x=st[k][id[u]],y=st[k][id[v]-(1<<k)+1];
	return (dfn[x]<dfn[y]?x:y);
}
int dist(int u,int v){
	int l=LCA(u,v);
	return dep[u]+dep[v]-dep[l]*2;
}
int cnt[500005];
int mp[500005],tim[500005],cur;
void calc(int u,int fa,int rt){
	if(dep[u]==dep[rt]+d)cnt[dep[u]]+=(tim[dep[u]+1]!=cur?0:mp[dep[u]+1]);
	if(dep[u]==dep[rt]+d+1)cnt[dep[u]-1]+=(tim[dep[u]-1]!=cur?0:mp[dep[u]-1]);
	if(dep[u]>dep[rt]+d+1)return;
	for(auto v:g[u]){
		if(v==fa)continue;
		calc(v,u,rt);
	}
}
void add(int u,int fa){
	if(tim[dep[u]]==cur)mp[dep[u]]++;
	else mp[dep[u]]=1,tim[dep[u]]=cur;
	for(auto v:g[u]){
		if(v==fa)continue;
		add(v,u);
	}
}
void solve(int u,int fa,bool op){
	for(auto v:g[u]){
		if(v==fa||v==son[u])continue;
		solve(v,u,false);
	}
	if(son[u])solve(son[u],u,true);
	for(auto v:g[u]){
		if(v==fa||v==son[u])continue;
		calc(v,u,u);
		add(v,u);
	}
	if(tim[dep[u]]==cur)mp[dep[u]]++;
	else mp[dep[u]]=1,tim[dep[u]]=cur;
	if(!op)cur++;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	fac[0]=1;
	for(int i=1;i<=500000;i++)fac[i]=fac[i-1]*i%mod;
	for(int i=2;i<=1000000;i++)lg[i]=lg[i/2]+1;
	cin>>T;
	while(T--){
		cin>>n>>q;
		for(int i=1,u,v;i<n;i++){
			cin>>u>>v;
			g[u].push_back(v);
			g[v].push_back(u);
		}
		mxd=0;
		dfs(1,0);
		for(int j=1;j<20;j++){
			for(int i=1;i+(1<<j)-1<=ecnt;i++){
				int x=st[j-1][i],y=st[j-1][i+(1<<(j-1))];
				st[j][i]=(dfn[x]<dfn[y]?x:y);
			}
		}
		d=0;
		for(int i=1;i<=mxd;i++){
			for(int j=1;j<lis[i].size();j++){
				int x=lis[i][j-1],y=lis[i][j];
				d=max(d,dist(x,y)/2);
			}
		}
		solve(1,0,false);
		int all=1,pb=1;
		for(int i=1;i<=mxd;i++){
			all*=fac[lis[i].size()],all%=mod;
			if(i<mxd&&cnt[i]){
				int total=(int)lis[i].size()*(int)lis[i+1].size()%mod,sub=cnt[i]%mod;
				pb*=(total-sub+mod),pb%=mod;
				pb*=ksm(total,mod-2),pb%=mod;
			}
		}
		while(q--){
			int k;
			cin>>k;
			if(k<2*d)cout<<"0 ";
			else if(k==2*d)cout<<pb*all%mod<<" ";
			else cout<<all<<" ";
		}
		cout<<"\n";
		for(int i=1;i<=n;i++)g[i].clear();
		for(int i=1;i<=mxd;i++)lis[i].clear(),cnt[i]=0;
		dcnt=ecnt=0;
	}
	return 0;
}
```
