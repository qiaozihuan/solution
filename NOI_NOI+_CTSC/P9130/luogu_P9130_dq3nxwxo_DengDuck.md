神仙题，收获很大。

首先容易想到用动态开点线段树维护每个区间的答案，但是很快实现上就有许多的问题，比如：左儿子溢出给右儿子的贡献怎么处理？

如果直接对于右儿子进行区间修改，那么修改左儿子的时候，怎么撤销贡献？不好弄。

然后有一个比较天才的想法，我不把对右儿子的贡献下传，但是我把他算下来保存在根节点，这样修改左儿子的时候就只需要修改这个保存的值，整个过程不会修改右儿子。

这样我们发现合并的问题也解决了，只要向上合并的时候以保存在根节点的这个值和左儿子合并即可。

每次修改都要重新计算右儿子受到贡献之后的值，发现单次计算是 $\mathcal O(\log n)$ 的，那么一次修改操作就是 $\mathcal O(\log^2n)$，总的时间复杂度就是 $\mathcal O(q\log^2n)$。

```cpp
#include<bits/stdc++.h>
#define LL long long
#define LF long double
#define pLL pair<LL,LL>
#define pb push_back
//#define fir first
//#define sec second
using namespace std;
//const LL inf;
const LL mod=1e9+7;
const LL inv=5e8+4;
//const LF eps;
//const LL P;
const LL M=2e7+5;
const LL inf=2e14;

struct node
{
	LL l,r,val,sz,ans,out;
}t[M];
LL tot;
LL cal(LL l,LL r)
{
	return (l+r)%mod*((r-l+1)%mod)%mod*inv%mod;
}
LL supply(LL rt,LL l,LL r,LL x)
{
	if(!x)return t[rt].ans;
	if(l==r)return l%mod;
	LL mid=l+r>>1;
	if(x<=mid-l+1-t[t[rt].l].sz)return (supply(t[rt].l,l,mid,x)+t[rt].val)%mod;
	return (cal(l,mid)+supply(t[rt].r,mid+1,r,x-(mid-l+1-t[t[rt].l].sz)+t[t[rt].l].out));
}
void pushup(LL rt,LL l,LL r)
{
	LL mid=l+r>>1;
	t[rt].sz=t[t[rt].l].sz+min(t[t[rt].r].sz+t[t[rt].l].out,r-mid);
	t[rt].out=t[t[rt].r].out+max(t[t[rt].l].out+t[t[rt].r].sz-(r-mid),0ll);
	t[rt].val=supply(t[rt].r,mid+1,r,t[t[rt].l].out);
	t[rt].ans=(t[rt].val+t[t[rt].l].ans)%mod;
}
void upd(LL &rt,LL l,LL r,LL x,LL k)
{
	if(x<l||r<x)return;
	if(!rt)rt=++tot;
	if(l==r)
	{
		if(!k)
		{
			t[rt].sz=t[rt].ans=t[rt].out=0;
			return;
		}
		t[rt].sz=1,t[rt].ans=l%mod,t[rt].out=k-1;
		return;
	}
	LL mid=l+r>>1;
	upd(t[rt].l,l,mid,x,k);
	upd(t[rt].r,mid+1,r,x,k);
	pushup(rt,l,r);
}
LL q,rt;
int main()
{
	scanf("%lld",&q);
	while(q--)
	{
		LL x,y;
		scanf("%lld%lld",&x,&y);
		upd(rt,1,inf,x,y);
		printf("%lld\n",t[rt].ans);
	}
	return 0;
}
//RP++
```
