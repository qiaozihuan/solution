PS：校内模拟赛 T2。

显然只需要考虑每次修改的点 $x$ 对答案的影响，那么首先得到不修改时有多少个点满足条件，这是简单的。

考虑二叉搜索树的性质，发现若一棵树是二叉搜索树，那么其中序遍历应当不降。于是中序遍历树得到点 $u$ 为根的子树的区间 $[L_u,R_u]$。用树状数组维护中序遍历序列 $a$，把所有 $a_i> a_{i+1}$ 的位置 $i$ 加入树状数组。那么查询某点 $u$ 是否合法，只需要看 $[L_u,R_u]$ 的值是否等于 $0$。而且点权只会影响该点到根的路径，合法的点一定连续，于是树上倍增即可。

具体的对于每次修改 $x,v$，撤销 $x$ 的影响，修改树状数组，加入新的点权的影响。时间复杂度 $O(n\log^2n)$。

```
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5;
int n,m,tim,ans;
struct Treearray
{
	int val[N];
	void Add(int x,int v) { for(;x<=n;x+=x&-x) val[x]+=v; }
	int Query(int x) 
	{
		int ret=0;
		for(;x;x-=x&-x) ret+=val[x];
		return ret;
	}
} T;
struct node { int val,ls,rs; } tr[N];
int L[N],R[N],ok[N],mx[N],mn[N],dfn[N],val[N];
int fa[25][N];
void Dfs(int u)
{
	if(!u) return ;
	L[u]=tim+1; Dfs(tr[u].ls); 
	dfn[u]=++tim; val[tim]=tr[u].val;
	Dfs(tr[u].rs); R[u]=tim; 
	mx[u]=mn[u]=tr[u].val;
	ok[u]=1;
	if(tr[u].ls)
	{
		ok[u]&=ok[tr[u].ls];
		if(mx[tr[u].ls]>tr[u].val) ok[u]=0;
		mx[u]=max(mx[u],mx[tr[u].ls]);
		mn[u]=min(mn[u],mn[tr[u].ls]);
		fa[0][tr[u].ls]=u;
	}
	if(tr[u].rs)
	{
		ok[u]&=ok[tr[u].rs];
		if(mn[tr[u].rs]<tr[u].val) ok[u]=0;
		mx[u]=max(mx[u],mx[tr[u].rs]);
		mn[u]=min(mn[u],mn[tr[u].rs]);
		fa[0][tr[u].rs]=u;
	}
	ans+=ok[u];
}
bool Check(int x) { return T.Query(R[x]-1)-T.Query(L[x]-1)==0; }
int Calc(int x)
{
	if(!Check(x)) return 0;
	int ret=1;
	for(int i=20;i>=0;i--)
		if(fa[i][x]&&Check(fa[i][x]))
			x=fa[i][x],ret+=1<<i;
	return ret;
}
int main()
{
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++) scanf("%d%d",&tr[i].ls,&tr[i].rs);
	for(int i=1;i<=n;i++) scanf("%d",&tr[i].val);
	Dfs(1);
	for(int i=1;i<n;i++) if(val[i]>val[i+1]) T.Add(i,1);
	for(int i=1;i<=20;i++)
		for(int j=1;j<=n;j++)
			fa[i][j]=fa[i-1][fa[i-1][j]];
	for(int x,v;m>=1;m--)
	{
		scanf("%d%d",&x,&v); int p=dfn[x];
		ans-=Calc(x);
		if(p<n&&val[p]>val[p+1]) T.Add(p,-1);
		if(p>1&&val[p]<val[p-1]) T.Add(p-1,-1);
		val[p]=v;
		if(p<n&&val[p]>val[p+1]) T.Add(p,1);
		if(p>1&&val[p]<val[p-1]) T.Add(p-1,1);
		ans+=Calc(x);
		printf("%d\n",ans);
	}
	return 0;
}
```
