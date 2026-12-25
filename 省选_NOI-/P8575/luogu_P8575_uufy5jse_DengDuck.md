看到求子树内满足条件的节点数，立刻想到利用 DFS 序转成数组。

那么式子可以看成：

$$
\begin{aligned}
R_j&\leq R_i\\
B_j&\leq B_i\\
Dfn_i<Dfn_j&\leq Dfn_i+Sz_i-1
\end{aligned}
$$

那这个就是一个很显然的三维偏序。

注意到第三维是一个区间，这个要求我们维护区间和（大部分三维偏序是前缀和），实现上前缀和作差一下就行。

时间复杂度为 $\mathcal O(n\log ^2n)$。

```cpp
#include<bits/stdc++.h>
#define LL long long
#define LF long double
#define pLL pair<LL,LL>
#define pb push_back
//#define Fi first
//#define Se second
//#define Ls(x) (x<<1)
//#define Rs(x) (x<<1|1)
//#define Ls(x) t[x].Lson
//#define Rs(x) t[x].Rson
using namespace std;
//const LL Inf;
const LL N=2e5+10;
//const LL M;
//const LL Mod;
//const LF eps;
//const LL P;
LL n,Ans[N];
vector<LL>G[N];
struct Nd
{
	LL A,B,L,R,id;
}A[N];
struct BIT
{
	LL t[N];
	LL LB(LL x){return x&-x;};
	LL Qry(LL x)
	{
		LL Ans=0;
		
		for(int i=x;i;i-=LB(i))Ans+=t[i];
		return Ans;
	}
	void Upd(LL x,LL k)
	{
	//	cout<<x<<endl;
		for(int i=x;i<=n;i+=LB(i))t[i]+=k;
	}
}T;
LL tot;
void Dfs(LL x,LL f)
{
	A[x].L=++tot;
	for(LL i:G[x])
	{
		if(i==f)continue;
		Dfs(i,x);
	}
	A[x].R=tot;
}
void CDQ(LL L,LL R)
{
	if(L>=R)return;
	LL Mid=L+R>>1;
	CDQ(L,Mid),CDQ(Mid+1,R);
	sort(A+L,A+Mid+1,[](Nd x,Nd y)
		{
			if(x.B!=y.B)return x.B<y.B;
			return x.L>y.L;
		});
	sort(A+Mid+1,A+R+1,[](Nd x,Nd y)
		{
			if(x.B!=y.B)return x.B<y.B;
			return x.L>y.L;
		});
	LL t=L;
	for(int i=Mid+1;i<=R;i++)
	{
		while(t<=Mid&&A[t].B<=A[i].B)T.Upd(A[t].L,1),t++;
		Ans[A[i].id]+=T.Qry(A[i].R)-T.Qry(A[i].L);
	}
	for(int i=L;i<t;i++)T.Upd(A[i].L,-1);
}
int main()
{
	scanf("%lld",&n);
	for(int i=1;i<=n;i++)A[i].id=i;
	for(int i=1;i<n;i++)
	{
		LL x,y;
		scanf("%lld%lld",&x,&y);
		G[x].pb(y),G[y].pb(x);
	}
	for(int i=1;i<=n;i++)scanf("%lld%lld",&A[i].A,&A[i].B);
	Dfs(1,0);
	sort(A+1,A+n+1,[](Nd x,Nd y)
		{
			if(x.A!=y.A)return x.A<y.A;
			if(x.B!=y.B)return x.B<y.B;
			return x.L>y.L;
		});
	CDQ(1,n);
	for(int i=1;i<=n;i++)if(Ans[i])printf("%lld\n",Ans[i]);
	return 0;
}
//RP++
```
