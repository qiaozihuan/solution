题解区好像没有提到珂朵莉树做法，我来补充一个。

~~当然，由于这里没有 Split 操作，所以与其说是珂朵莉树，不如说是 `set` 维护区间的 Trick。~~

注意到我们可以把外星人来的过程反过来做，这样每个点只有第一次染色的时候是需要计算贡献的，所以我们每次只需要统计每一行有多少个点第一次被染色。

对于一次外星人降临，每一行被染色的部分必然是一段连续的区间，所以我们现在咋维护这一过程呢？考虑到线段问题的利器是珂朵莉树，所以我们直接每次用珂朵莉树合并这些被染色的区间，同时统计出当前区间与被合并区间的交集之和即可。


目前来看，这份实现是洛谷和 LOJ 两边的最快解，理论上能优化的地方非常多。

而在 LOJ 我发现了一份[思路类似但是代码极短的实现](https://loj.ac/s/1446488)，大家可以参考一下这份。

```cpp
#include<bits/stdc++.h>
#define LL long long
#define pb push_back
using namespace std;
const int N=1e5+5;
int n,m,k;
LL X[N],Y[N],R[N],Ans;
inline LL P(LL x){return x*x;}
struct Line
{
	int L,R;
	inline bool operator<(const Line &X)const
	{
		if(L!=X.L)return L<X.L;
		return R<X.R;
	}
};
int Hav(Line A,Line B){return max(0,min(A.R,B.R)-max(A.L,B.L)+1);}
struct ODT
{
	set<Line>S;
	inline int Upd(int L,int R)
	{
		if(S.empty())return  S.insert({L,R}),0;
		vector<Line>V;
		auto t=S.upper_bound({L,0});
		if(t!=S.begin())
		{
			t--;
			while(Hav(*t,{L,R})>0)
			{
				V.pb(*t);
				if(t==S.begin())break;
				t--;
			}
		}
		t=S.upper_bound({L,0});
		while(t!=S.end()&&Hav(*t,{L,R})>0)
		{
			V.pb(*t),t++;
		}
		int Ans=0,l=L,r=R;
		for(Line i:V)
		{
			S.erase(S.lower_bound(i));
			l=min(l,i.L),r=max(r,i.R),Ans+=Hav(i,{L,R});
		}
		S.insert({l,r});
		return Ans;
	}
}T[N];
int main()
{
	scanf("%d%d%d",&n,&m,&k);
	for(int i=1;i<=k;i++)scanf("%lld%lld%lld",&X[i],&Y[i],&R[i]);
	X[0]=1,Y[0]=1,R[0]=1e6;
	for(int i=k;i>=0;i--)
	{
		LL x=X[i],y=Y[i],r=R[i]*R[i];
		for(LL A=1;A<=n;A++)
		{
			if(P(x-A)>r)continue;
			LL t=sqrt(r-P(x-A));
			LL BL=max(1ll,y-t),BR=min(m*1ll,y+t);
			LL Cnt=BR-BL+1-T[A].Upd(BL,BR);
			Ans+=Cnt*(k-i);
		}
	}
	printf("%lld\n",Ans);
}
```
