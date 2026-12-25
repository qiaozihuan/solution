## 分析

这题在一长串东西里搜索子串就感觉非常哈希。所以我们考虑将那些随机数中的一个子串的哈希值求出来，但是这样会很麻烦，不好维护。我们将一个原排列给转换为它的逆，即 $b_{i,a_{i,j}}=j$，这样就不需要考虑随机数间的相对大小关系，只需要管位置就行了。初始时，把前 $k$ 个随机数加进 sgt 里面，然后对于后面的每一个 $i$，把 $N_{i-k}$ 从 sgt 中移除，传一个标记下去表示位置有变化（因为可能删的是一个位于 $(1,k)$ 中间的位置的数），加入 $N_i$，然后直接做全局求哈希。关于两个已知哈希的集合 $S_1,S_2$ 如何合并：$hash_0=hash_1\cdot base^{|S_2|}+hash_2$，其中 $hash$ 是哈希值，$base$ 是哈希底数。这里使用 unsigned long long 自然溢出作为取模。

## AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
#define ull unsigned long long
const ull base=924877;
const int N=1e6+10;
int n,k,m;
ull hs[N<<2],num[N<<2],pw[N],tag[N<<2],sum[N];
inline void pushtag(int p,int c)
{
	tag[p]+=c;
	if(num[p]) hs[p]-=sum[num[p]-1]*c;
}
inline void pushdown(int p)
{
	if(!tag[p]) return;
	pushtag(p<<1,tag[p]);pushtag(p<<1|1,tag[p]);
	tag[p]=0;
}
inline void pushup(int p)
{
	hs[p]=hs[p<<1]*pw[num[p<<1|1]]+hs[p<<1|1];
	num[p]=num[p<<1]+num[p<<1|1];
}
void upd(int k,int c,int s=1,int t=n,int p=1)
{
	if(s==t)
	{
		hs[p]=c;
		num[p]=(c>0);
		return;
	}
	int m=s+t>>1;
	pushdown(p);
	if(k<=m) upd(k,c,s,m,p<<1);
	else upd(k,c,m+1,t,p<<1|1);
	pushup(p);
}
vector<int> a[1010],p[1010];
unordered_map<ull,int> mp;
int r[N],nr[N];
inline void print(int id)
{
	for(int j=1;j<=k;j++) cout<<a[id][j]<<' ';
	exit(0);
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>k>>m>>n;
	pw[0]=1;
	sum[0]=1;
	for(int i=1;i<=n;i++) pw[i]=pw[i-1]*base,sum[i]=sum[i-1]+pw[i];
	for(int i=1;i<=m;i++)
	{
		for(int j=0;j<=k;j++) a[i].push_back(0),p[i].push_back(0);
		for(int j=1;j<=k;j++)
		{
			int x;
			cin>>x;
			a[i][j]=x;
			p[i][x]=j;
		}
		ull nhs=0;
		for(int j=1;j<=k;j++) nhs=nhs*base+p[i][j];
		mp[nhs]=i;
	}
	for(int i=1;i<=n;i++) cin>>r[i];
	memcpy(nr,r,sizeof r);
	sort(nr+1,nr+n+1);
	int len=unique(nr+1,nr+n+1)-nr-1;
	for(int i=1;i<=n;i++) r[i]=lower_bound(nr+1,nr+len+1,r[i])-nr;
	for(int i=1;i<=k;i++) upd(r[i],i);
	if(mp[hs[1]]) print(mp[hs[1]]);
	for(int i=k+1;i<=n;i++)
	{
		upd(r[i-k],0);
		pushtag(1,1);
		upd(r[i],k);
		if(mp[hs[1]]) print(mp[hs[1]]);
	}
	cout<<0;
}
