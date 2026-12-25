求 $x$ 在遍历序列中的位置，等价于求有多少个点在 $x$ 前被遍历。

考虑一下哪些情况下 $y$ 会比 $x$ 早遍历。

分别用 $lson(x)$ 和 $rson(x)$ 表示 $x$ 的左右子树，用 $sub(x)$ 表示 $x$ 的子树，$op_x\in\{-1,0,1\}$ 表示 $x$ 的遍历方式，不难发现只有以下几种情况：

- $y\in lson(x)，op_x=-1$。

- 存在 $z$，使得 $y\in lson(z),x\in rson(z)$。

- $x\in sub(y),op_y=-1$。

- $x\in rson(y),op_y=0$。

考虑把这四类分开计算贡献。

首先，前两类可以直接预处理。

对于后两类，考虑按编号分块，处理每个 $y$ 对 $x$ 的贡献。

由于只有区间赋值操作，所以可以把所有块分为两类：第一类为整个块所有点的遍历方式相同的块，第二类为其它块。

分别考虑两类块对 $x$ 的贡献。

可以发现，第一类块对 $x$ 的贡献只需要知道这个块内有多少 $y$，满足 $y$ 是 $x$ 的祖先，和有多少 $y$，满足 $x$ 在 $y$ 的右子树内。

考虑枚举 $y$，然后就相当于若干次子树加，直接差分前缀和即可 $O(n\sqrt n)$。

设 $f_x$ 为所有第二类块内的点对 $x$ 的贡献之和。

如果只有单点修改，可以发现修改一个点会对这个点的子树或右子树的 $f_x$ 产生影响。

由于只存在区间赋值操作，所以每次操作最多新增 
$2$ 个二类块，在修改的时候如果遇到二类块就直接遍历这个块，然后把这个块变成一类块。

这样总共会有 $O(n\sqrt n)$ 次单点修改，$O(n)$ 次查询，写个 $O(1)-O(\sqrt n)$ 的分块平衡一下，总复杂度 $O(n\sqrt n)$。

```c++
#include <bits/stdc++.h>
using namespace std;
const int N=1e5+5,T=350,M=N/T+5;
int n,m,son[N][2],idx,dfn[N],em[N],eds[N],dy[N],siz[N],bh[N],st[N],ed[N],smk[N],smz[N],g1[M][N],g2[M][N],mk[N];
void dfs(int x){
	siz[x]=1;
	dfn[x]=++idx;
	if(son[x][0])dfs(son[x][0]),siz[x]+=siz[son[x][0]];
	em[x]=idx;
	if(son[x][1])dfs(son[x][1]),siz[x]+=siz[son[x][1]];
	eds[x]=idx;
}
void add(int x,int sm){
	smk[bh[x]]+=sm;
	smz[x]+=sm;
}
void add(int l,int r,int sm){
	add(l,sm);
	add(r+1,-sm);
}
int gets(int x){
	int res=0;
	for(int i=1;i<bh[x];i++)res+=smk[i];
	for(int i=st[bh[x]];i<=x;i++)res+=smz[i];
	return res;
}
int solve(int x){
	int res=1+gets(dfn[x]);
	int k=dy[x];
	if(mk[bh[x]]!=2)k=mk[bh[x]];
	if(k==0)res+=siz[son[x][0]];
	if(k==1)res+=siz[son[x][0]]+siz[son[x][1]];
	for(int i=1;i<=bh[n];i++){
		if(mk[i]==2)continue;
		if(mk[i]==-1)res+=g1[i][dfn[x]];
		if(mk[i]==0)res+=g2[i][dfn[x]];
	}
	return res;
}
void upt(int x,int op){
	if(dy[x]==-1)add(dfn[x]+1,eds[x],op);
	if(dy[x]==0)add(em[x]+1,eds[x],op);
}
void Sets(int l,int r,int x){
	int y=bh[l];
	if(mk[y]!=2){
		for(int i=st[y];i<=ed[y];i++)dy[i]=mk[y];
		for(int i=l;i<=r;i++)dy[i]=x;
		for(int i=st[y];i<=ed[y];i++)upt(i,1);
		mk[y]=2;
	}else{
		for(int i=l;i<=r;i++){
			upt(i,-1);
			dy[i]=x;
			upt(i,1);
		}
	}
}
void sets(int l,int r,int x){
	if(bh[l]==bh[r]){
		Sets(l,r,x);
		return;
	}
	int ll=bh[l]+1,rr=bh[r]-1;
	Sets(l,st[ll]-1,x);
	Sets(ed[rr]+1,r,x);
	for(int i=ll;i<=rr;i++){
		if(mk[i]==2)for(int j=st[i];j<=ed[i];j++)upt(j,-1);
		mk[i]=x;
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		cin>>son[i][0]>>son[i][1];
		dy[i]=-1;
		bh[i]=(i-1)/T+1;
	}
	for(int i=1;i<=bh[n];i++)mk[i]=2,st[i]=ed[i-1]+1,ed[i]=min(i*T,n);
	dfs(1);
	for(int i=1;i<=n;i++){
		upt(i,1);
		add(em[i]+1,eds[i],siz[son[i][0]]);
		g1[bh[i]][dfn[i]+1]++;
		g1[bh[i]][eds[i]+1]--;
		g2[bh[i]][em[i]+1]++;
		g2[bh[i]][eds[i]+1]--;
	}
	for(int i=1;i<=bh[n];i++){
		for(int j=1;j<=n;j++)g1[i][j]+=g1[i][j-1],g2[i][j]+=g2[i][j-1];
	}
	while(m--){
		int op,l,r,x;
		cin>>op;
		if(op==1){
			cin>>l>>r>>x;
			sets(l,r,x);
		}else{
			cin>>x;
			cout<<solve(x)<<"\n";
		}
	}
}
```
