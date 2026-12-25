[题目传送门](https://www.luogu.com.cn/problem/P3248)

### 题目大意

初始一棵树，复制子树接入，求最终树上任意两点的距离。

### 分析与做法

注意到数据范围 $N,M,Q\le10^5$，不能直接建树。

考虑树套树（物理），把模板树看做节点 $1$，每操作一次就认为是新建了一个节点 $i$，其代表复制的子树，从而得到一棵有 $M+1$ 个节点的大树。

于是，我们需要实现：对于每个询问给出的 $x,y$，得到 $x,y$ 属于的大节点编号，在大树上跳 $lca(x,y)$ 并计算距离，最后在 $lca$ 所代表的子树内加上最后的距离。

也就是说，$dis(x,y)$ 分为：$x,y$ 分别到大节点内子树根的距离，大树距离，$lca$ 中小树距离。

注意到最终树的每一个节点都是从模板树得到的，所以需要映射关系指向模板树。

为了达到目的，我们需要求以下内容：

- 对于点 $x$，其属于的大节点编号。
- 小节点 $x$ 到其小树根的距离。
- 大、小树上 LCA。

于是考虑维护：

- $Pre_i$，大节点 $i$ 对应模板树上以 $Pre_i$ 为根的子树。
- $Link_i$，大节点 $i$ 为最终树上节点 $Link_i$ 的子树。
- $S_i,T_i$，大节点 $i$ 内的小树编号范围为 $S_i\rightarrow T_i$。
- vector 存大树、模板树的连边。
- 模板树、大树上 dfs 与 LCA 的相关数组。
- $Bdis_{u,i}$，帮助我们在大树上计算距离（因为我们相当于把最终树的一个个部分缩成的大节点，所以大节点内部的距离也要算）。

这样一来，我们就可以：

- $get\_root(x)$，使用数组 $S_i,T_i$ 二分得到小节点 $x$ 对应的大节点编号。
- $find(Bx,x)$，求大节点 $Bx$ 中的节点 $x$ 在模板树上对应的节点，注意到编号规则是按大小顺序，所以模板树的 dfs 序用主席树维护即可。
- 在求 LCA 的过程中计算距离。

思路简单，代码需要注意细节，注意开 **long long**。

### code

```cpp
#include<bits/stdc++.h>
#define int long long
#define ll long long
using namespace std;
const int N=2e5+5;
int n,m,q,id,tim,cnt,ans;
vector<int> Mg[N],Bg[N];
int rt[N]; 
int Mdep[N],Mfa[N][25],Msiz[N],Min[N],Mout[N],Ref[N];
int Pre[N],Link[N],S[N],T[N],Bdep[N],Bfa[N][25],Bvis[N],Bdis[N][25];
int get_root(int x) // 求构造树的节点x属于的大树节点 
{
	int l=1,r=m,pos=0;
	while(l<=r)
	{
		int mid=(l+r)>>1;
		if(S[mid]<=x&&x<=T[mid]){ pos=mid; break;}
		if(S[mid]>x) r=mid-1;
		if(T[mid]<x) l=mid+1;
	}
	return pos;
}
struct tree{
	int ls,rs,num;
}tr[N*24];
int update(int p,int l,int r,int x)
{
	int k=++cnt; tr[k]=tr[p];
	if(l==r) { tr[k].num++; return k; }
	int mid=(l+r)>>1;
	if(x<=mid) tr[k].ls=update(tr[p].ls,l,mid,x);
	else tr[k].rs=update(tr[p].rs,mid+1,r,x);
	tr[k].num=tr[tr[k].ls].num+tr[tr[k].rs].num;
	return k;
}
int query(int x,int y,int l,int r,int k)
{
	if(l==r) return l;
	int num=tr[tr[y].ls].num-tr[tr[x].ls].num;
	int mid=(l+r)>>1;
	if(num>=k) return query(tr[x].ls,tr[y].ls,l,mid,k);
	else return query(tr[x].rs,tr[y].rs,mid+1,r,k-num);
}
int find(int Brx,int x)
	{ return query(rt[Min[Pre[Brx]]-1],rt[Mout[Pre[Brx]]],1,n,x-S[Brx]+1); }
void Mode_dfs(int u,int las) //模板树上dfs 
{
	Mfa[u][0]=las;
	for(int i=1;i<=19;i++) Mfa[u][i]=Mfa[Mfa[u][i-1]][i-1];
	Mdep[u]=Mdep[las]+1;
	Msiz[u]=1; 
	Min[u]=++tim; Ref[tim]=u; 
	for(int i=0;i<Mg[u].size();i++)
	{
		int v=Mg[u][i];
		if(v==las) continue;
		Mode_dfs(v,u);
		Msiz[u]+=Msiz[v];
	}
	Mout[u]=tim;
}
void Big_dfs(int u,int las) // 大树上dfs 
{
	Bfa[u][0]=las; Bvis[u]=1; 
	Bdis[u][0]=Mdep[find(las,Link[u])]-Mdep[Pre[las]]; 
	for(int i=1;i<=19;i++) 
		Bfa[u][i]=Bfa[Bfa[u][i-1]][i-1],
		Bdis[u][i]=Bdis[u][i-1]+Bdis[Bfa[u][i-1]][i-1];
	Bdep[u]=Bdep[las]+1;
	for(int i=0;i<Bg[u].size();i++)
	{	
		int v=Bg[u][i];
		if(Bvis[v]) continue;
		Big_dfs(v,u);
	}
}
int B_dist(int x,int y) // LCA求大树上距离 
{
	if(Bdep[x]<Bdep[y]) swap(x,y);
	for(int i=19;i>=0;i--)
		if(Bdep[Bfa[x][i]]>=Bdep[y]) 
			ans+=(1<<i),x=Bfa[x][i];
	if(x==y) return x;
	for(int i=19;i>=0;i--)
		if(Bfa[x][i]!=Bfa[y][i])
			ans+=(1<<i+1),x=Bfa[x][i],y=Bfa[y][i];
	ans+=2;
	return Bfa[x][0];
}
int M_dist(int x,int y) // LCA求小树内距离 
{
	if(Mdep[x]<Mdep[y]) swap(x,y);
	for(int i=19;i>=0;i--)
		if(Mdep[Mfa[x][i]]>=Mdep[y])
			ans+=(1<<i),x=Mfa[x][i];
	if(x==y) return ans;
	for(int i=19;i>=0;i--)
		if(Mfa[x][i]!=Mfa[y][i])
			ans+=(1<<i+1),x=Mfa[x][i],y=Mfa[y][i];
	ans+=2; 
	return ans;
}
signed main()
{
	scanf("%lld%lld%lld",&n,&m,&q);
	int x,y;
	for(int i=1;i<n;i++)
	{
		scanf("%lld%lld",&x,&y);
		Mg[x].push_back(y);
		Mg[y].push_back(x);
	}
	Mode_dfs(1,0); id=n+1;
	for(int i=1;i<=n;i++)
		rt[i]=update(rt[i-1],1,n,Ref[i]); //dfs序第i个作为版本插入对应节点 
	for(int i=1;i<=m;i++)
	{
		scanf("%lld%lld",&x,&y);
		Pre[i+1]=x; Link[i+1]=y;
		S[i+1]=id; id+=Msiz[x]; T[i+1]=id-1;
	}
	Pre[1]=Link[1]=1; S[1]=1; T[1]=n; m++;
	for(int i=1;i<=m;i++)
	{
		int rt=get_root(Link[i]); 
		Bg[rt].push_back(i);
	}
	Big_dfs(1,0);
	int Brx,rx,Bry,ry,tx,ty,lca;
	for(int i=1;i<=q;i++)
	{
		scanf("%lld%lld",&x,&y); ans=0; 
		Brx=get_root(x); Bry=get_root(y);
		if(Bdep[Brx]<Bdep[Bry]) swap(Brx,Bry),swap(x,y); // 保证x为更低的节点 
		rx=find(Brx,x); ry=find(Bry,y); // 求对应节点 
		if(Brx==Bry) { printf("%lld\n",M_dist(rx,ry)); continue; } // 在同一大节点内 
		lca=B_dist(Brx,Bry); // 求大树上的LCA ，顺便计算距离 
		ans+=Mdep[rx]-Mdep[Pre[Brx]]; // 低节点x到对应根的距离一定算入答案 
		if(lca!=Bry) ans+=Mdep[ry]-Mdep[Pre[Bry]];
		for(int i=19;i>=0;i--) // 倍增跳Link，转移到同一个大节点内 
		{
			if(Bdep[Bfa[Brx][i]]>Bdep[lca]) ans+=Bdis[Brx][i],Brx=Bfa[Brx][i];
			if(Bdep[Bfa[Bry][i]]>Bdep[lca]) ans+=Bdis[Bry][i],Bry=Bfa[Bry][i];
		}
		rx=find(lca,Link[Brx]); ry=find(lca,y);
		if(lca!=Bry) ry=find(lca,Link[Bry]); // 在同一大节点内对应的节点（特判链） 
		ans=M_dist(rx,ry);
		printf("%lld\n",ans);
	}
	return 0;
}
```
