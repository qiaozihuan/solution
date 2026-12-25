推平操作容易想到用 ODT，但是这题选中的线段是一个区间，咋做呢？

显然考虑离线，右端点依次加入线段，但是覆盖操作显然没有可减性，所以很难处理左端点。

怎么办呢？

显然区间覆盖有一个性质是，就是所有在我上面的都是比我晚出现的。


那么我们不难发现，对于一个固定的右端点，贡献要么是 $0$（没出现） 要么是一个定值，因为后面的线段覆盖我的长度是固定的，我们用树状数组维护这个定值即可。

显然，查询时答案就是 $[L,R]$ 这一部分线段的贡献之和。

时间复杂度为 $\mathcal O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define LL long long
#define LF long double
#define pLL pair<LL,LL>
#define pb push_back
#define LowBound lower_bound
#define UpBound upper_bound
#define Fi first
#define Se second
//#define Ls(x) (x<<1)
//#define Rs(x) (x<<1|1)
//#define Ls(x) t[x].Lson
//#define Rs(x) t[x].Rson
using namespace std;
//const LL Inf;
const LL N=5e5+5;
//const LL M;
//const LL Mod;
//const LF eps;
//const LL P;
LL n,m,q;
struct BIT
{
	LL t[N];
	LL LB(LL x){return x&-x;}
	LL Qry(LL x)
	{
		LL Ans=0;
		for(LL i=x;i;i-=LB(i))Ans+=t[i];
		return Ans;
	}
	void Upd(LL x,LL k)
	{
		if(!x)return;
		for(LL i=x;i<=n;i+=LB(i))t[i]+=k;
	}
}T;
struct Seg
{
	LL L,R;
	mutable LL V,T;
	Seg(LL l,LL r=0,LL v=0,LL t=0):L(l),R(r),V(v),T(t){}
	bool operator<(const Seg&A)const{return L<A.L;}
};
set<Seg>S;
auto Fd(LL p)
{
	auto it=S.LowBound(Seg(p));
	if(it!=S.end()&&it->L==p)return it;
	return --it;
}
auto Spl(LL p)
{
	auto it=Fd(p);
	if(it->L==p)return it;
	LL L=it->L,R=it->R,V=it->V,T=it->T;
	S.erase(it),S.insert(Seg(L,p-1,V,T));
	return S.insert(Seg(p,R,V,T)).Fi;
}
void Upd(LL L,LL R,LL x,LL t)
{
	auto TR=Spl(R+1),TL=Spl(L);
	for(auto t=TL;t!=TR;t++)T.Upd(t->T,-1*(t->R-t->L+1)*t->V);
	S.erase(TL,TR);
	T.Upd(t,(R-L+1)*x),S.insert(Seg(L,R,x,t));
}

LL L[N],R[N],W[N],Ans[N];
struct Query
{
	LL l,id;
};
vector<Query>Q[N];
int main()
{
	scanf("%lld%lld%lld",&n,&m,&q);
	for(int i=1;i<=n;i++)
	{
		scanf("%lld%lld%lld",&L[i],&R[i],&W[i]);
	}
	for(int i=1;i<=q;i++)
	{
		LL L,R;
		scanf("%lld%lld",&L,&R);
		Q[R].pb({L,i});
	}
	S.insert(Seg(1,m,0,0));
	for(LL i=1;i<=n;i++)
	{
		Upd(L[i],R[i],W[i],i);
		for(auto j:Q[i])Ans[j.id]=T.Qry(i)-T.Qry(j.l-1);
	}
	for(int i=1;i<=q;i++)printf("%lld\n",Ans[i]);
	return 0;
}
//RP++
```
