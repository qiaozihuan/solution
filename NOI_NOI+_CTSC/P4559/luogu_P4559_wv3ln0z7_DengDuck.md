显然最优情况下排序之后顺序不会变化。

首先我们把整个数轴建成线段树，考虑到每次只关心 $[l,r]$ 的人，所以我们考虑每次加入一个人作为一个版本来可持久化，然后通过作差就可以得到只包含 $[l,r]$ 的数轴了。

我一开始的想法是：找出这样一个位置，使得这个位置左边的人都是向右走的，这个位置向左的人都是向右走的。

但是这个还是复杂了。

我们可以直接考虑递归求解，一直向下拆分直到所有人都向左/右走，这时我们可以直接在线段树上维护出位置的区间和，再结合一个等差数列算算就做完了。

时间复杂度为 $\mathcal O((n+m)\log n)$。

```cpp
#include<bits/stdc++.h>
#define LL long long
#define Mid (L+R>>1)
using namespace std;
const int N=5e5+5;
const int Inf=1e6;
int n,Q,Rt[N],Ls[N*30],Rs[N*30],Sz[N*30],TOT;
LL S[N*30];
void Upd(int &u,int L,int R,int x)
{
	Ls[++TOT]=Ls[u],Rs[TOT]=Rs[u];
	Sz[TOT]=Sz[u]+1,S[TOT]=S[u]+x;u=TOT;
	if(L==R)return;
	if(x<=Mid)Upd(Ls[u],L,Mid,x);
	else Upd(Rs[u],Mid+1,R,x);
}
LL Qry(int u1,int u2,int L,int R,int k)
{
	if(Sz[u1]==Sz[u2])return 0;
	LL Siz=Sz[u1]-Sz[u2],Sum=S[u1]-S[u2];
	if(k<=L)return Sum-(2*k+Siz-1)*Siz/2;
	if(R<=k+Siz-1)return (2*k+Siz-1)*Siz/2-Sum;
	int K=Sz[Ls[u1]]-Sz[Ls[u2]];
	return Qry(Ls[u1],Ls[u2],L,Mid,k)+Qry(Rs[u1],Rs[u2],Mid+1,R,k+K);
}
int main()
{
	scanf("%d%d",&n,&Q);
	for(int i=1,x;i<=n;i++)
	{
		scanf("%d",&x);
		Upd(Rt[i]=Rt[i-1],1,Inf,x);
	}
	while(Q--)
	{
		int L,R,K;
		scanf("%d%d%d",&L,&R,&K);
		printf("%lld\n",Qry(Rt[R],Rt[L-1],1,Inf,K));
	}
}
```
