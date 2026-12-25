这种题该怎么训。

显然先思考整个序列怎么做，然后套个 ds 扔区间上。

观察：固定 $y$ 时，$x$ 取前缀最大值，$z$ 取后缀最大值。

首先这样如果合法将取到最大答案，其次如果这个不合法稍微讨论一下可知其他情况不可能合法。

然后你就可以写一个 $O(nq)$ 暴力拍上去并获得 25pts 的高分。

当然这个分数没有任何竞争力，继续瞪眼。

观察到 $x,z$ 中必然有一个取到最大值，上面的结论可以证。

以及 $y$ 取到最大值时，$x,z$ 必然同时取到最大值，不然条件的不等式不可能成立。

假如说 $z$ 取到了最大值，然后往前找 $x,y$，暴力往前跳那些是前缀最大值的点。

假如说 $y$ 跳到了一个前缀最大值的点，那 $x$ 必然是她前一个前缀最大值的点，这是可以根据最开始的性质推出的。

如果 $y$ 不取某个前缀最大值，那 $x$ 仍然取她前面第一个作为前缀最大值的点，同时稍加思考一定合法，直接查区间最大的 $y$ 就行。

那么这样跳为什么对呢？把题目限制的不等式稍加移项，发现如果不合法值域必然减半，并且如果已经找到解再往前跳一定不优，所以跳的次数是 $O(\log V)$ 的。

对于 $x$ 取到最大值，反着做一遍。

时间复杂度：$O(q\log n\log V)$。

```cpp
#include<bits/stdc++.h>
#define itn int
#define tin int
#define nit int
#define tni int
#define nti int
#define scnaf scanf
#define ptrinf printf
#define icn cin
#define cni cin
#define inc cin
#define nci cin
#define nic cin
#define cuot cout
#define ocut cout
#define fro for
#define int long long
using namespace std;
const int N=1e6+5,inf=1e18;
int n,q,a[N],tag[N<<2];
pair<int,int>val[N<<2];
void pushup(int x){val[x]=max(val[x<<1],val[x<<1|1]);}
void build(int rt,int l,int r)
{
	if(l==r)return void(val[rt]={a[l],l});
	int mid=l+r>>1;
	build(rt<<1,l,mid);build(rt<<1|1,mid+1,r);
	pushup(rt);
}
void pushdown(int rt)
{
	if(tag[rt])
	{
		tag[rt<<1]+=tag[rt],tag[rt<<1|1]+=tag[rt];
		val[rt<<1].first+=tag[rt],val[rt<<1|1].first+=tag[rt];
		tag[rt]=0;
	}
}
void modify(int rt,int l,int r,int a,int b,int k)
{
	if(a<=l&&r<=b){tag[rt]+=k;val[rt].first+=k;return;}
	pushdown(rt);
	int mid=l+r>>1;
	if(a<=mid)modify(rt<<1,l,mid,a,b,k);
	if(b>mid)modify(rt<<1|1,mid+1,r,a,b,k);
	pushup(rt);
}
auto query(int rt,int l,int r,int a,int b)
{
	if(a<=l&&r<=b)return val[rt];
	pushdown(rt);
	int mid=l+r>>1;
	if(b<=mid)return query(rt<<1,l,mid,a,b);
	if(a>mid)return query(rt<<1|1,mid+1,r,a,b);
	return max(query(rt<<1,l,mid,a,b),query(rt<<1|1,mid+1,r,a,b));
}
signed main()
{
	clock_t c1=clock();
#ifdef LOCAL
 	freopen("1.in","r",stdin);
 	freopen("1.out","w",stdout);
#endif
    ios::sync_with_stdio(0);
 	cin.tie(0);cout.tie(0);
	cin>>n>>q;
	for(int i=1;i<=n;i++)cin>>a[i];
	build(1,1,n);
	while(q--)
	{
		int op,l,r;
		cin>>op>>l>>r;
		if(op==1)
		{
			long long ans=-1ll*inf;
			auto z=query(1,1,n,l,r);
			auto y=make_pair(inf,z.second);
			while(y.second>l)
			{
				auto x=query(1,1,n,l,y.second-1);
				if(x.first+z.first>=2*y.first)
				{
					ans=max(ans,1ll*x.first+y.first+z.first);
					break;
				}
				if(x.second+1<=y.second-1)
				ans=max(ans,1ll*x.first+z.first+query(1,1,n,x.second+1,y.second-1).first);
				y=x;
			}
			y=make_pair(inf,z.second);
			while(y.second<r)
			{
				auto x=query(1,1,n,y.second+1,r);
				if(x.first+z.first>=2*y.first)
				{
					ans=max(ans,1ll*x.first+y.first+z.first);
					break;
				}
				if(y.second+1<=x.second-1)
				ans=max(ans,1ll*x.first+z.first+query(1,1,n,y.second+1,x.second-1).first);
				y=x;
			}
			if(ans==-1ll*inf)cout<<"No\n";
			else cout<<ans<<"\n";
		}
		else
		{
			int x;cin>>x;
			modify(1,1,n,l,r,x);
		}
	}
#ifdef LOCAL
	cerr<<"Time used:"<<clock()-c1<<"ms";
#endif
 	return 0;
}
```
