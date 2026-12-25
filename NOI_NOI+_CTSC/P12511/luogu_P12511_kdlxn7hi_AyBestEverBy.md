### 题意

给定两棵共用点权的树，有初始点权 $a_i$，$q$ 次操作，每次在第一棵树上 $u,v$ 之间路径的点权加上 $x$，并查询第二棵树上 $u,v$ 之间路径的点权和。

$1 \le n,q \le 2 \times 10^5$

### 思路

这题的思路还是比较好想的。

第一棵树上使用树链剖分套 dfn 序列分块，修改的时候散块直接修改权值，整块打上标记。

第二棵树上同样使用树链剖分套 dfn 序列分块，查询的时候直接查询权值即可，但是不难发现我们样无法加上第一棵树的整块的标记。

加上第一棵树上的标记，我们只需要在每次查询的时候扫一遍第一棵树的分块的每一块，然后加上标记乘上第二棵树上路径中该块有多少个点即可。

统计树上路径有多少个在块中的点，可以使用树上差分维护。记录 $cnt_{u,i}$ 为第二棵树上 $u$ 到根节点的路径上有多少个点在第一棵树的分块中的块 $i$ 中，那么 $u$ 到 $v$ 之间路径在块 $i$ 中的节点的个数即为 $cnt_{u,i} + cnt_{v,i} - cnt_{lca,i} \times 2\ + (bel_{lca} = i)$ 。

其中，$lca$ 表示节点 $u$ 和节点 $v$ 在第二棵树上的最近公共祖先，$bel_{u}$ 表示节点 $u$ 在第一棵树上所处的块编号。

题目到这就做完了，我们分析一下时空复杂度。

时间复杂度：$O(n\sqrt n \log n)$

空间复杂度：$O(n\sqrt n)$

理论上来说，块长取 $\sqrt{\dfrac{n}{\log n}}$ 是最优且平衡的，这个时候时间复杂度为 $O(n\sqrt{n \log n})$ 但是空间复杂度也会变为 $O(n\sqrt{n \log n})$，会炸。不过原本的时间复杂度足以通过本题。

### AC code

事实上，该题目的代码细节非常多，写的时候最好别太快，一步步想好了再写，不然调代码调死你。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int unsigned long long
const int maxn=2e5+5;
const int maxB=5e2+5;
int n,B,b,q,a[maxn];
int dfc1,dfn1[maxn],rdfn1[maxn],dep1[maxn],wc1[maxn],fa1[maxn],sz1[maxn],tp1[maxn],tag[maxn];
int dfc2,dfn2[maxn],rdfn2[maxn],dep2[maxn],wc2[maxn],fa2[maxn],sz2[maxn],tp2[maxn],sum[maxn];
short cnt[maxn][maxB];
int L[maxB],R[maxB],bel[maxn];
vector<int> e1[maxn],e2[maxn];
void dfs11(int u,int fa){
	dep1[u]=dep1[fa]+1;fa1[u]=fa;sz1[u]=1;
	for(auto v:e1[u]){
		if(v==fa)continue;
		dfs11(v,u);
		sz1[u]+=sz1[v];
		if(sz1[v]>sz1[wc1[u]])wc1[u]=v;
	}
}
void dfs12(int u,int tp){
	tp1[u]=tp;dfn1[u]=++dfc1;rdfn1[dfc1]=u;
	if(wc1[u])dfs12(wc1[u],tp);
	for(auto v:e1[u]){
		if(v==wc1[u]||v==fa1[u])continue;
		dfs12(v,v);
	}
}
void dfs21(int u,int fa){
	dep2[u]=dep2[fa]+1;fa2[u]=fa;sz2[u]=1;
	for(auto v:e2[u]){
		if(v==fa)continue;
		dfs21(v,u);
		sz2[u]+=sz2[v];
		if(sz2[v]>sz2[wc2[u]])wc2[u]=v;
	}
}
void dfs22(int u,int tp){
	tp2[u]=tp;dfn2[u]=++dfc2;rdfn2[dfc2]=u;
	sum[bel[dfn2[u]]]+=a[u];
	for(int i=1;i<=b;i++){
		cnt[u][i]=cnt[fa2[u]][i]+(bel[dfn1[u]]==i);
	}
	if(wc2[u])dfs22(wc2[u],tp);
	for(auto v:e2[u]){
		if(v==wc2[u]||v==fa2[u])continue;
		dfs22(v,v);
	}
}
void upd(int u,int v,int x){
	while(tp1[u]!=tp1[v]){
		if(dep1[tp1[u]]<dep1[tp1[v]])swap(u,v);
		if(bel[dfn1[u]]==bel[dfn1[tp1[u]]]){
			for(int i=dfn1[tp1[u]];i<=dfn1[u];i++)a[rdfn1[i]]+=x,sum[bel[dfn2[rdfn1[i]]]]+=x;
		}else{
			for(int i=dfn1[tp1[u]];i<=R[bel[dfn1[tp1[u]]]];i++)a[rdfn1[i]]+=x,sum[bel[dfn2[rdfn1[i]]]]+=x;
			for(int i=bel[dfn1[tp1[u]]]+1;i<bel[dfn1[u]];i++)tag[i]+=x;
			for(int i=L[bel[dfn1[u]]];i<=dfn1[u];i++)a[rdfn1[i]]+=x,sum[bel[dfn2[rdfn1[i]]]]+=x;
		}
		u=fa1[tp1[u]];
	}
	if(dep1[u]<dep1[v])swap(u,v);
	if(bel[dfn1[u]]==bel[dfn1[v]]){
		for(int i=dfn1[v];i<=dfn1[u];i++)a[rdfn1[i]]+=x,sum[bel[dfn2[rdfn1[i]]]]+=x;
	}else{
		for(int i=dfn1[v];i<=R[bel[dfn1[v]]];i++)a[rdfn1[i]]+=x,sum[bel[dfn2[rdfn1[i]]]]+=x;
		for(int i=bel[dfn1[v]]+1;i<bel[dfn1[u]];i++)tag[i]+=x;
		for(int i=L[bel[dfn1[u]]];i<=dfn1[u];i++)a[rdfn1[i]]+=x,sum[bel[dfn2[rdfn1[i]]]]+=x;
	}
}
int qry(int u,int v){
	int res=0;int uu=u,vv=v;
	while(tp2[u]!=tp2[v]){
		if(dep2[tp2[u]]<dep2[tp2[v]])swap(u,v);
		if(bel[dfn2[u]]==bel[dfn2[tp2[u]]]){
			for(int i=dfn2[tp2[u]];i<=dfn2[u];i++)res+=a[rdfn2[i]];
		}else{
			for(int i=dfn2[tp2[u]];i<=R[bel[dfn2[tp2[u]]]];i++)res+=a[rdfn2[i]];
			for(int i=bel[dfn2[tp2[u]]]+1;i<bel[dfn2[u]];i++)res+=sum[i];
			for(int i=L[bel[dfn2[u]]];i<=dfn2[u];i++)res+=a[rdfn2[i]];
		}
		u=fa2[tp2[u]];
	}
	if(dep2[u]<dep2[v])swap(u,v);
	if(bel[dfn2[u]]==bel[dfn2[v]]){
		for(int i=dfn2[v];i<=dfn2[u];i++)res+=a[rdfn2[i]];
	}else{
		for(int i=dfn2[v];i<=R[bel[dfn2[v]]];i++)res+=a[rdfn2[i]];
		for(int i=bel[dfn2[v]]+1;i<bel[dfn2[u]];i++)res+=sum[i];
		for(int i=L[bel[dfn2[u]]];i<=dfn2[u];i++)res+=a[rdfn2[i]];
	}
	for(int i=1;i<=b;i++){
		int c=cnt[uu][i]+cnt[vv][i]-cnt[v][i]*2+(bel[dfn1[v]]==i);
		res+=c*tag[i];
	}
	return res;
}
signed main(){
	cin>>n>>q;B=sqrt(n),b=(n+B-1)/B;
	for(int i=1;i<=n;i++)cin>>a[i];
	for(int i=1;i<n;i++){
		int u,v;cin>>u>>v;
		e1[u].push_back(v);e1[v].push_back(u);
	}
	for(int i=1;i<n;i++){
		int u,v;cin>>u>>v;
		e2[u].push_back(v);e2[v].push_back(u);
	}
	for(int i=1;i<=n;i++)bel[i]=(i-1)/B+1;
	for(int i=1;i<=b;i++)L[i]=(i-1)*B+1,R[i]=min(n,i*B);
	dfs11(1,0);dfs12(1,1);dfs21(1,0);dfs22(1,1);
	while(q--){
		int u,v,x;
		cin>>u>>v>>x;	
		upd(u,v,x);
		cout<<qry(u,v)<<endl;
	}
	return 0;
}
```
