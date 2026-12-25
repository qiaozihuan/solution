这题显然有随机数据的性质，但是我是野人，所以我们把它丢到垃圾桶里去。

来点原教旨主义历史和线段树。

考虑原题这个查询肯定可以拆成四个这样形式的查询：

$$
\sum_{i=1}^L\sum_{j=1}^R  \max_{x\in [L,R]} A_x -\min_{x\in [L,R]} A_x 
$$

考虑把询问挂在所有的 $R$ 上然后扫描线，利用单调栈+历史和线段树维护每个位置到当前的 $R$ 的最大值减去最小值的值。

这样查询 $[1,L]$ 这个区间就行了。

顺便简单说说历史和线段树，历史和线段树其实本质上就是维护了一个“时间过去了多久”的懒标记和一个区间加懒标记的历史和，来维护历史和就行。

时间复杂度显然为 $\mathcal O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define LL long long
#define pLL pair<LL,LL>
#define pb push_back
using namespace std;
int T,n;
const int N=1e5+5;
const int mod = 1e9;
LL A[N],fst = 1023, sec = 1025,Ans[N];
struct Query{LL x,t,Id;};
vector<Query>Qr[N];
inline void Add(int L,int R,int t,int Id){Qr[R].pb({L,t,Id});}
struct Line{LL L,R,x;};
struct Tree{LL S,A,TH,TC,T;}t[N<<2];
#define Ls(x) (x<<1)
#define Rs(x) (x<<1|1)
#define Mid (L+R>>1)
inline void Push(int u,int L,int R,LL x,LL H,LL C)
{
	t[u].A+=C*t[u].S+H*(R-L+1);
	t[u].S+=x*(R-L+1);
	t[u].TH+=H+t[u].T*C;
	t[u].T+=x,t[u].TC+=C;
}
inline void Down(int u,int L,int R)
{
	if(t[u].T||t[u].TH||t[u].TC)
	{
		Push(Ls(u),L,Mid,t[u].T,t[u].TH,t[u].TC);
		Push(Rs(u),Mid+1,R,t[u].T,t[u].TH,t[u].TC);
		t[u].T=t[u].TH=t[u].TC=0;		
	}
}
inline void Up(int u)
{
	t[u].A=t[Ls(u)].A+t[Rs(u)].A;
	t[u].S=t[Ls(u)].S+t[Rs(u)].S;
}
void Upd(int u,int L,int R,int l,int r,LL x)
{
	if(R<l||r<L)return;
	if(l<=L&&R<=r)
	{
		Push(u,L,R,x,0,0);
		return;
	}
	Down(u,L,R);
	Upd(Ls(u),L,Mid,l,r,x),Upd(Rs(u),Mid+1,R,l,r,x);
	Up(u);
}
LL Qry(int u,int L,int R,int l,int r)
{
	if(R<l||r<L)return 0;
	if(l<=L&&R<=r)return t[u].A;	
	Down(u,L,R);
	return Qry(Ls(u),L,Mid,l,r)+Qry(Rs(u),Mid+1,R,l,r);
}
#define All 1,1,n
vector<Line>St1,St2;
int main()
{
	n=100000;
	for(int i=1;i<=n;i++) 
	{
		A[i] = fst ^ sec;
		fst = fst * 1023 % mod;
		sec = sec * 1025 % mod;
	}	
	scanf("%d",&T);
	for(int i=1,l1,l2,r1,r2;i<=T;i++)
	{
		scanf("%d%d%d%d",&l1,&r1,&l2,&r2);
		Add(l1-1,l2-1,1,i);
		Add(l1-1,r2,-1,i);
		Add(r1,l2-1,-1,i);
		Add(r1,r2,1,i);
	}
	
	for(int i=1;i<=n;i++)
	{
		LL L=i;
	
		while(!St1.empty()&&St1.back().x<A[i])
		{
			Upd(All,St1.back().L,St1.back().R,-St1.back().x);
			L=St1.back().L;
			St1.pop_back();
		}
		Upd(All,L,i,A[i]);
		St1.pb({L,i,A[i]});
		L=i;
		while(!St2.empty()&&St2.back().x>A[i])
		{
			Upd(All,St2.back().L,St2.back().R,St2.back().x);
			L=St2.back().L;
			St2.pop_back();
		}
		Upd(All,L,i,-A[i]);
		St2.pb({L,i,A[i]});
		Push(All,0,0,1);
		for(Query j:Qr[i])
		{
			Ans[j.Id]+=j.t*Qry(All,1,j.x);
		}
	}
	for(int i=1;i<=T;i++)
	{
		printf("%lld\n",Ans[i]);
	}
}
```
