断环为链，对 $[1,n]$ 的左端点分别考虑可行的右端点的数量。

注意到对于每一种左端点，只考虑每一种颜色下可选的右端点是两个区间的并，满足条件的右端点是所有颜色的可选右端点集合的交。\
可以发现，当左端点向右移动时，只会有一种颜色的可选集合改变。\
可以用线段树区间修改、区间查询最大值及最大值的数量，对每种颜色可选的集合加 $1$，查询区间最大值是否等于 $C$。移动时将旧的集合减 $1$，再在新的可选集合加 $1$ 即可。集合可以用两个区间表示，注意当 $A=0$ 时，两个区间可能有相交。

:::success[code]
```cpp
#include<bits/stdc++.h>
//#include<ext/pb_ds/assoc_container.hpp>
//#include<ext/pb_ds/hash_policy.hpp>
#define int long long
#define un unsigned
using namespace std;
//using namespace __gnu_pbds;
const int maxn=4e5+5,maxk=5e1+5,inf=1e16,mod=998244353;
const long double eps=1e-12;
//const un int P1=837052955885033,P2=942496228041367;
int n,C;
int lay[maxn<<3];
struct ss
{
	int mx,sum;
}_[maxn<<3];
ss merge(ss A,ss B)
{
	ss O;O.mx=max(A.mx,B.mx);O.sum=0;
	if(A.mx==O.mx)O.sum+=A.sum;
	if(B.mx==O.mx)O.sum+=B.sum;
	return O;
}
void pushup(int x)
{
	_[x]=merge(_[x<<1],_[(x<<1)|1]);
}
void push(int x,int v)
{
	lay[x]+=v;
	_[x].mx+=v;
}
void pushdown(int x)
{
	push(x<<1,lay[x]);
	push((x<<1)|1,lay[x]);
	lay[x]=0;
}
void init(int l,int r,int x)
{
	lay[x]=0;
	if(l==r)
	{
		_[x].sum=1,_[x].mx=0;
		return;
	}
	int mid=l+r>>1;
	init(l,mid,x<<1);
	init(mid+1,r,(x<<1)|1);
	pushup(x);
}
void add(int l,int r,int x,int L,int R,int v)
{
	if(L<=l && r<=R)
	{
		push(x,v);
		return;
	}
	pushdown(x);
	int mid=l+r>>1;
	if(L<=mid)add(l,mid,x<<1,L,R,v);
	if(R>mid)add(mid+1,r,(x<<1)|1,L,R,v);
	pushup(x);
}
ss ask(int l,int r,int x,int L,int R)
{
	if(L<=l && r<=R)return _[x];
	int mid=l+r>>1;
	ss O={0,0};
	pushdown(x);
	if(L<=mid)O=merge(O,ask(l,mid,x<<1,L,R));
	if(R>mid)O=merge(O,ask(mid+1,r,(x<<1)|1,L,R));
	return O;
}
int A[maxn],B[maxn],b[maxn],a[maxn];
vector<int>aa[maxn];
pair<int,int> make(int x,int y,int l,int r)
{
	if(aa[y].size()-1<=b[x]+l)return {1,0};
	int L=aa[y][b[x]+l];
	if(L==x)L++;
	int R=2*n;
	if(b[x]+r+1<aa[y].size())R=aa[y][b[x]+r+1]-1;
	return {L,R};
}
pair<int,int>q[maxn],p[maxn];
void solve(int Case)
{
	cin>>n>>C;
	for(int i=1;i<=C;i++)aa[i].resize(0);
	for(int i=1;i<=C;i++)
	{
		cin>>A[i]>>B[i];
	}
	for(int i=1;i<=n;i++)
	{
		cin>>a[i];
		a[i+n]=a[i];
	}
	for(int i=1;i<=C;i++)aa[i].push_back(0);
	for(int i=1;i<=n*2;i++)aa[a[i]].push_back(i),b[i]=aa[a[i]].size()-1;
	for(int i=1;i<=C;i++)aa[i].push_back(2*n+1);
	init(1,2*n,1);
	for(int i=1;i<=C;i++)
	{
		q[i]=make(0,i,0,0);
		p[i]=make(0,i,A[i],B[i]);
		p[i].first=max(p[i].first,q[i].second+1);
		if(q[i].first<=q[i].second)add(1,2*n,1,q[i].first,q[i].second,1);
		if(p[i].first<=p[i].second)add(1,2*n,1,p[i].first,p[i].second,1);
	}
	int ans=0;
	for(int i=1;i<=n;i++)
	{
		if(i+1<=i+n-2)
		{
			ss O=ask(1,2*n,1,i+1,i+n-2);
			if(O.mx==C)ans+=O.sum;
		}
		int j=a[i];
		if(q[j].first<=q[j].second)add(1,2*n,1,q[j].first,q[j].second,-1);
		if(p[j].first<=p[j].second)add(1,2*n,1,p[j].first,p[j].second,-1);
		q[j]=make(i,j,0,0);
		p[j]=make(i,j,A[j],B[j]);
		p[j].first=max(p[j].first,q[j].second+1);
		if(q[j].first<=q[j].second)add(1,2*n,1,q[j].first,q[j].second,1);
		if(p[j].first<=p[j].second)add(1,2*n,1,p[j].first,p[j].second,1);
	}
	cout<<"Case #"<<Case<<": ";
	cout<<ans<<'\n';
	for(int i=1;i<=C;i++)aa[i].resize(0);
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int T;
	cin>>T;
	for(int i=1;i<=T;i++)solve(i);
	return 0;
}
/*
*/
```

:::
