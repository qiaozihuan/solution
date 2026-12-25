鉴定为语文题。

我们来强调几个题面容易看漏和难以理解的部分。

1. 题目要你判断的是能否加一条给定边集中的一条边后每个点都恰好处于一个环内（笔者看成一个大环了）。

2. 题目保证了每次操作**所有**涉及到的边状态都会被翻转（笔者没读到这个一直认为不可做）！！！

~~好的你应该会做了。~~

第一个条件直接考虑这种图每个点出入度均为 $1$，直接变成随机哈希赋一个点出入值求和，把出入拆开，开 `map` 记录出/入少一个点的哈希和即可。

操作直接变成了加减 $[l,r]$ 中 $d$ 倍数边出入哈希值，调和级数预处理前缀和即可快速加减。

最后通过 `map` 看是否当前缺出入度的点恰好各有一个，有再判它们构成的有向边是否存在即可。

时间复杂度 $O(TS\log S)$。

代码：

```cpp
#include<bits/stdc++.h>
#define ll long long
#define un unsigned
#define INF 4214748364719260817ll
using namespace std;
ll t,n,m,q;
un ll inr[30005],our[30005];
random_device my;
mt19937_64 rd(my());
struct ed
{
	ll u,v;
}e[300005];
vector<ll>is[300005],os[300005];
int main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>t;
	for(ll sb=1;sb<=t;++sb)
	{
		cout<<"Case #"<<sb<<": ";
		cin>>n>>m>>q;
		un ll si=0,so=0;
		unordered_map<un ll,ll>it,ot;
		map<pair<ll,ll>,ll>to;
		for(ll i=1;i<=n;++i)inr[i]=rd(),our[i]=rd(),si+=inr[i],so+=our[i];
		for(ll i=1;i<=n;++i)it[si-inr[i]]=i,ot[so-our[i]]=i;
		for(ll i=1;i<=m;++i)cin>>e[i].u>>e[i].v,is[i].clear(),os[i].clear(),to[make_pair(e[i].u,e[i].v)]=i;
		un ll iv=0,ov=0;
		for(ll i=1;i<=m;++i)
		{
			is[i].emplace_back(0);os[i].emplace_back(0);
			un ll pi=0,po=0;
			for(ll j=i;j<=m;j+=i)
			pi+=inr[e[j].v],po+=our[e[j].u],is[i].emplace_back(pi),os[i].emplace_back(po);
		}
		char opt;
		while(q--)
		{
			ll l,r,d;
			cin>>opt>>l>>r>>d;
			r/=d;
			l=(l-1)/d;
			if(opt=='E')iv+=is[d][r]-is[d][l],ov+=os[d][r]-os[d][l];
			else iv-=is[d][r]-is[d][l],ov-=os[d][r]-os[d][l];
			if(!it.count(iv)||!ot.count(ov))cout<<"X ";
			else if(!to.count(make_pair(ot[ov],it[iv])))cout<<"X ";
			else cout<<to[make_pair(ot[ov],it[iv])]<<' ';
		}
		cout<<'\n';
	}
}//考虑出入度随机赋值哈希
//sb 题面  
```
