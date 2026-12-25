珂朵莉树。

做法是很显然的暴力，我们考虑怎么执行操作。

- 对于 R 操作，考虑维护一个偏移量 offset，每次把旋转的距离加在该偏移量上，进行区间操作时再通过偏移量解密出区间在珂朵莉树中的位置。

- 对于 F 操作，容易发现旋转后 $1\to1,x\to n+2-x$，每次对操作取出树所有节点进行翻转即可，做好之后再赋值回原树。

- 对于 S 操作，把 $i,j$ 两个位置分裂出来直接交换即可。

- 对于 P 操作，等价于区间赋值。

- 对于 C 操作，暴力计数即可，将区间解密后，对是否跨位置 $n$ 进行分类讨论即可。

- 对于 CS 操作，暴力计数即可。

注意颜色段数不能用 `distance`，因为一个连续的颜色段可能会分裂成多个节点。

这题细节其实很少，实现也很简单，数据也很水。未经卡常下最大点跑了 3.37s，~~喜提最劣解~~。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;

using ll=long long;
using pii=pair<ll,ll>;

const ll N=5e5+1;

ll n,q,offset;

string op;
ll l,r,v;

struct node
{
	mutable ll l,r,v;
	node(ll l=0,ll r=0,ll v=0):l(l),r(r),v(v){}
	bool operator<(const node&B)const{return l<B.l;}
};
set<node>odt,tmp;
set<node>::iterator split(ll pos)
{
	set<node>::iterator it=odt.lower_bound(node(pos));
	if(it!=odt.end()&&it->l==pos)return it;
	if((--it)->r<pos)return odt.end();
	ll l=it->l,r=it->r,v=it->v;
	return odt.erase(it),odt.insert(node(l,pos-1,v)),odt.insert(node(pos,r,v)).first;
}
void assign(ll l,ll r,ll v)
{
	set<node>::iterator itr=split(r+1),itl=split(l);
	odt.erase(itl,itr),odt.insert(node(l,r,v));
}
void exchange(ll x,ll y)
{
	if(x>y)swap(x,y);
	split(y+1),split(x+1);
	set<node>::iterator itr=split(y),itl=split(x);
	swap(itl->v,itr->v);
}
#define mov(i)(((i)-1+offset)%n+1)
#define bck(i)(((i)-1-offset+n)%n+1)
ll rev(ll i){return i==1?1:(n-i+2);}
void flip()
{
	tmp.clear();
	for(set<node>::iterator it=odt.begin();it!=odt.end();it++)
	{
		ll l=rev(mov(it->r)),r=rev(mov(it->l));
		if(l<=r)tmp.insert(node(l,r,it->v));
		else tmp.insert(node(l,n,it->v)),tmp.insert(node(1,r,it->v));
	}
	odt=tmp,offset=0;
}
ll cntr()
{
	ll s=0,v=0;
	for(set<node>::iterator it=odt.begin();it!=odt.end();it++)if(it->v!=v)s++,v=it->v;
	return max(s-(odt.begin()->v==v),1ll);
}
ll cnt1(ll l,ll r)
{
	ll s=0,v=0;
	set<node>::iterator itr=split(r+1),itl=split(l);
	while(itl!=itr)
	{
		if(itl->v!=v)s++,v=itl->v;
		itl++;
	}
	return s;
}
ll cnt2(ll l,ll r)
{
	ll s=0,v=0;
	set<node>::iterator itl=split(l);
	while(itl!=odt.end())
	{
		if(itl->v!=v)s++,v=itl->v;
		itl++;
	}
	set<node>::iterator itr=split(r+1);
	for(itl=odt.begin();itl!=itr;itl++)if(itl->v!=v)s++,v=itl->v;
	return s;
}

int main()
{
	ios::sync_with_stdio(false);
	cin>>n>>q;
	for(int i=1;i<=n;i++)cin>>q,odt.insert(node(i,i,q));
	cin>>q;
	while(q--)
	{
		cin>>op;
		if(op=="R")cin>>v,(offset+=v)%=n;
		else if(op=="F")flip();
		else if(op=="S")cin>>l>>r,exchange(bck(l),bck(r));
		else if(op=="P")
		{
			cin>>l>>r>>v,l=bck(l),r=bck(r);
			if(l<=r)assign(l,r,v);
			else assign(l,n,v),assign(1,r,v);
		}
		else if(op=="C")cout<<cntr()<<"\n";
		else
		{
			cin>>l>>r,l=bck(l),r=bck(r);
			if(l<=r)cout<<cnt1(l,r)<<"\n";
			else cout<<cnt2(l,r)<<"\n";
		}
	}
}
```
