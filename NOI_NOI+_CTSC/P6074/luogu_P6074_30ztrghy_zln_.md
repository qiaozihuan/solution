**题目描述：**

一棵 $n$ 个点的树，每个点两个点权 $a_i$ 和 $b_i$，找一条长度为 $m$ 的简单路径，使 $\frac{\sum a_i}{\sum b_i}$ 最小。无解输出 $-1$。

**做法**

先二分答案，

$$\frac{\sum a_i}{\sum b_i}\le x 
\Leftrightarrow \sum (b_i\cdot x-a_i) \ge 0$$

于是，考虑这 $m$ 个点组成的链，我们在 lca 处计算贡献，所以需要知道某点向下延伸若干长度的链的 $\sum (b_i \cdot x-a_i)$ 的最大值。

考虑长链剖分。$f_{u,x}$ 表示从点 $u$ 向下走 $x$ 条边的最大答案。
加入子树时，贡献可行答案的条件是 $f_{v,x}+f_{u,m-x-1}\ge 0$。对 $f_u$ 的贡献是 $f_{u,x+1}\leftarrow f_{v,x}+f_{u,0}$。要先算完对答案可行的贡献，再算对 $f_u$ 的贡献，防止更新后的 $f_u$ 干扰。

考虑一个点如何继承它重儿子的 $f$，实际上需要把它儿子的 $f$ 都加上一个 $b_u\cdot x-a_u$，发现是一个前缀和的形式。于是在 dfs 的时候直接传入 $pre$ 表示当前重链上这部分贡献的和，这样继承的时候就不用把重链全部更新一遍了。dp 的时候注意有些地方要减去这个 $pre$。

时间复杂度 $O(n\log V)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
#define pb push_back

const int N=200009,MAXA=2009;
const double eps=1e-4;
int n,m;
double a[N],b[N];
vector<int> to[N];
int fa[N],d[N],len[N],son[N];
double *f[N],tmp[N],*idf=tmp;
double x;

void dfs1(int u){
	len[u]=1;
	for(int v:to[u]){
		if(v==fa[u])continue;
		fa[v]=u,d[v]=d[u]+1;
		dfs1(v);
		len[u]=max(len[u],len[v]+1);
		if(len[v]+1==len[u])son[u]=v;
	}
}
bool dfs2(int u,double pre){
	f[u][0]=b[u]*x-a[u]+pre;
	bool ans=0;
	if(son[u]){
		f[son[u]]=f[u]+1;
		bool res=dfs2(son[u],f[u][0]);
		ans|=res;
	}
	for(int v:to[u]){
		if(v==fa[u] || v==son[u])continue;
		f[v]=idf;idf+=len[v];
		bool res=dfs2(v,0);
		ans|=res;
		for(int i=0;i<=len[v]-1;i++){
			if(0<=m-i-1 && m-i-1<=len[u]-1){
				if(f[v][i]+(f[u][m-i-1]-pre)>=0)ans=1;
			}
		}
		for(int i=0;i<=len[v]-1;i++){
			f[u][i+1]=max(f[u][i+1],f[v][i]+f[u][0]);
		}
	}
	if(m<=len[u]-1 && (f[u][m]-pre)>=0)ans=1;
	return ans;
}
bool ok(){
	idf=tmp;
	f[1]=idf;idf+=len[1];
	bool ans=dfs2(1,0);
	return ans;
}
int main(){
	cout<<fixed<<setprecision(2);
	cin>>n>>m;
	for(int i=1;i<=n;i++)cin>>a[i];
	for(int i=1;i<=n;i++)cin>>b[i];
	for(int i=1;i<=n-1;i++){
		int u,v;cin>>u>>v;
		to[u].pb(v);
		to[v].pb(u);
	}
	dfs1(1);
	double l=0,r=MAXA,ans=-1;
	while(r-l>eps){
		double mid=l+(r-l)/2;
		x=mid;
		if(ok())ans=mid,r=mid;
		else l=mid;
	}
	if(ans==-1)cout<<-1<<endl;
	else cout<<ans<<endl;
	return 0;
}
```
