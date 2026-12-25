势能线段树板子题。

每次 $\gcd$ 后 $a_i$ 的值至少除以 $2$，最多 $\log$ 次就会变成 $1$。所以每次只操作在更新后会被变化作的 $a_i$ 总的操作次数均摊是 $\log$ 的。下面考虑用势能线段树去维护。

令 $\text{lcm}_{i=l}^r a_i=A$，则一段区间内任意 $a_i$ 都不会被修改当且仅当 $x \equiv 0\pmod A$。

可是 $A$ 显然已经超出了我们能存储的范围。但由于 $x\not=0$，则当 $A$ 足够大时上式不可能成立，直接将 $A$ 设为一个极大的值即可。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int NN=2e5+4;
typedef long long ll;
typedef unsigned int ui;
ll a[NN];
struct segment_tree
{
	int l,r;
	ui v;
	ll lcm;
}tr[NN<<2];
void pushup(int u)
{
	tr[u].v=tr[u<<1].v+tr[u<<1|1].v;
	tr[u].lcm=min((__int128)2e18,(__int128)tr[u<<1].lcm*tr[u<<1|1].lcm/__gcd(tr[u<<1].lcm,tr[u<<1|1].lcm));
}
void build(int u,int l,int r)
{
	tr[u]={l,r,0,0};
	if(tr[u].l==tr[u].r)
	{
		tr[u].v=tr[u].lcm=a[l];
		return;
	}
	int mid=l+(r-l)/2;
	build(u<<1,l,mid);
	build(u<<1|1,mid+1,r);
	pushup(u);
}
void modify(int u,int l,int r,ll v)
{
	if(!(v%tr[u].lcm))
		return;
	if(tr[u].l==tr[u].r)
	{
		tr[u].v=tr[u].lcm=__gcd(tr[u].lcm,v);
		return;
	}
	int mid=tr[u].l+(tr[u].r-tr[u].l)/2;
	if(l<=mid)
		modify(u<<1,l,r,v);
	if(r>mid)
		modify(u<<1|1,l,r,v);
	pushup(u);
}
ui query(int u,int l,int r)
{
	if(tr[u].l>=l&&tr[u].r<=r)
		return tr[u].v;
	ui res=0;
	int mid=tr[u].l+(tr[u].r-tr[u].l)/2;
	if(l<=mid)
		res+=query(u<<1,l,r);
	if(r>mid)
		res+=query(u<<1|1,l,r);
	return res;
}
int main()
{
	int n,m;
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++)
		scanf("%lld",&a[i]);
	build(1,1,n);
	while(m--)
	{
		int opt;
		scanf("%d",&opt);
		if(opt==1)
		{
			int l,r;
			ll v;
			scanf("%d%d%lld",&l,&r,&v);
			modify(1,l,r,v);
		}
		else
		{
			int l,r;
			scanf("%d%d",&l,&r);
			printf("%u\n",query(1,l,r));
		}
	}
	return 0;
}
```
