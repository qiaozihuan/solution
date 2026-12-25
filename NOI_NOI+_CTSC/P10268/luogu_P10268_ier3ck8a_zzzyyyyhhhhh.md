想了很久只会 $O(n\sqrt n\log n)$，没想到~~真是这个~~这个能过。

期望计算直接选择结果除概率。选择并查集维护连通性，否则连通性维护十分困难，合并两个并查集时对结果产生的新贡献为两集合权值之积。设当前结果为 $now$，答案为 $\frac{now}{\frac{n\times(n-1)}{2}}=\frac{now\times 2}{n\times (n-1)}$。


发现并没有强制在线，而可撤销并查集常数极小，考虑莫队。但是需要栈序撤销，因此使用回滚莫队维护。不太需要注意常数，但注意块长是 $\frac{\sqrt m}{\sqrt {\log m}}$，不是 $\frac{\sqrt n}{\sqrt {\log n}}$。

代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N = 2e5+100,mod=1e9+7;
int blo;
int n,m,qq;
int f[N],siz[N],w[N];
inline int qpow(int x,int y)
{
	int res=1;
	while(y)
	{
		if(y&1)res=res*x%mod;
		x=x*x%mod;
		y>>=1;
	}
	return res;
}
int now;
namespace dsu
{
	int find(int x){return f[x]!=x?find(f[x]):f[x];}
	vector<pair<int,int> > vv;
	bool un(int x,int y)
	{
		x=find(x),y=find(y);
		if(x==y){vv.push_back({0,0});return 0;}
		if(siz[x]<siz[y])swap(x,y);
		vv.push_back({y,x});
		f[y]=x,siz[x]+=siz[y],now=(now+w[x]*w[y]%mod)%mod,w[x]+=w[y],w[x]%=mod;
		return 1;
	}
	void roll()
	{
		int x=vv.back().first,y=vv.back().second;
		vv.pop_back();
		f[x]=x;
		siz[y]-=siz[x];
		w[y]-=w[x];
		w[y]=(w[y]+mod)%mod;
		now=(now-w[x]*w[y]%mod+mod)%mod;
	}
}
using namespace dsu;
int lll[N],rrr[N];
struct qes
{
	int l,r,pos;
	inline bool operator<(const qes q)const
	{
		if(q.l/blo==l/blo)return r<q.r;
		return l<q.l;
	}
}q[N];
inline void add(const int x)
{
	un(lll[x],rrr[x]);
}
vector<qes> qw[N];
int blocnt;
int ans[N];
signed main()
{
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m>>qq;
	blo=sqrt(m)+1;
	for(int i=1;i<=n;i++)cin>>w[i],f[i]=i,siz[i]=1;
	for(int i=1;i<=m;i++)cin>>lll[i]>>rrr[i];
	int l,r;
	for(int i=1;i<=qq;i++)
	{
		cin>>l>>r;
		q[i]={l,r,i};
	}
	sort(q+1,q+1+qq);
	int tmp=qpow(n*(n-1)%mod,mod-2)*2%mod;
	for(int i=1;i<=qq;i++)qw[q[i].l/blo+1].push_back(q[i]);
	blocnt=q[qq].l/blo+1;
	for(int i=1;i<=blocnt;i++)
	{
		int l=i*blo,r=i*blo;
		while(!vv.empty())roll();
		for(auto j:qw[i])
		{
			while(r<j.r)add(++r);
			if(l<=j.r)for(int p=l;p>=j.l;p--)add(p);
			else for(int p=j.l;p<=j.r;p++)add(p);
			ans[j.pos]=now*tmp%mod;
			if(l<=j.r)for(int p=l;p>=j.l;p--)roll();
			else for(int p=j.l;p<=j.r;p++)roll();
		}
	}
	for(int i=1;i<=qq;i++)cout<<ans[i]<<'\n';
}
```
