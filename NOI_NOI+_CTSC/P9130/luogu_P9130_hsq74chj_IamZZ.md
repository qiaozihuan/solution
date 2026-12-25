**P组练习总结#2**

### 题目大意

奶牛 Bessie 总是饿，她需要每天吃干草堆，FJ 在特定的几天会给她送来干草堆。

如果仓库里还有干草堆，Bessie 会毫不犹豫选择吃掉一个，剩下的存着，如果仓库空了，那她也没有办法只能选择饿自己了。

当然啦，尽管 Bessie ~~的生命活动极其微弱~~可以 $10^{14}$ 天连续不吃东西，FJ 仍不想她挨饿。

一开始没有一天会送来干草，FJ 会给你 $U(U\leq10^5)$ 个修改操作，具体来说，将第 $d$ 天送来的干草修改为 $b$ 堆，对，是修改，不是增加。

$1\leq d\leq10^{14},0\leq b\leq10^9$。

### 题解思路

数学？一段段的，又不连续，等差数列求和很难实现，很难快速求。

其实，不需要想远，我们用最简单的思想，试着去**模拟**它！

当然需要点技巧，这个过程我们可以用线段树优化，这可真的是一道线段树好题~

建树，我们选择动态开点，直接把整个时间轴建好，注意，最大的时间可以达到近 $2\times10^{14}$，要开大一点。

线段树记录以下信息：

$l,r$：左儿子右儿子，这个正常；

$o(out)$：从这个区间可以剩下多少干草堆贡献给后面的区间；

$s(size)$：记录这个区间已经有几天吃上饭了，反之也知道有几天吃不上饭了；

$w$：左儿子贡献给右儿子干草堆后，右儿子的答案；

$v$：答案。

有了这些关键信息，我们已经可以尝试去解决这道题目啦~

### 具体实现

通过实现线段树的左右儿子信息合并，我们可以快速查询答案。

$s$：左儿子的天数（不受影响的）不变，而右儿子的天数包括自己原本的，还要加上左边可以贡献给右边的，但是要和右区间的大小取 min，两个相加；

$o$：右儿子往后贡献的（不受影响）不变，而左儿子往后贡献的如果把右边填满了还可以剩下一点也能贡献给后面，所以要减去右边空的天数，且不能负，相加；

$w$：最复杂的操作，稍后专讲；

$v$：左儿子的 $v$ 加上当前区间的 $w$；

细讲 $w$ 的处理方式，思维难度都堆在这里了……

设现在我们向后面的区间贡献了 $a$ 个干草堆：

A：如果 $a$ 比左儿子区间空的天数大，我们是不是可以填满它？

这里面的答案可以用等差数列求和解决，而我们只需要递归右区间继续处理，$a$ 会消耗填满左区间的天数，但也会增加左区间向右区间贡献的干草堆数。

B：如果小于呢？

那我们肯定填不满左区间，递归左区间，$a$ 不变，而整个区间的答案还要加上当前区间的 $w$，也就是没有递归的右区间的答案。

如此看来，我们每次肯定只会递归一边的区间，只会增加一个 $\log_2 n$ 的复杂度，可以接受。

$w$ 的处理方式就解决啦~

总复杂度 $\Theta(U\log_2^2N),(N=2\times10^{14})$。

足以通过这题，完结撒花 (●'◡'●)！

### 参考代码

```c++
#include<bits/stdc++.h>
#define fre(x) freopen(#x".in","r",stdin),freopen(#x".out","w",stdout);
typedef long long ll;
using namespace std;
const ll N=2e14;
const int mod=1e9+7,od=5e8+4;
int q,v,c=1,s;
ll x;
struct tree
{
	ll v,s,o,w;//s:size;o:out;w:val;v:ans;
	int l,r;
}t[20000001];
int calc(ll l,ll r)
{
	int v=1ll*(l+r)%mod*((r-l+1)%mod)%mod*od%mod;
	return v;
}
int find(ll l,ll r,int p,ll v)
{
	if(!v)
	  return t[p].v;
	if(l==r)
	  return l%mod;
	ll d=l+r>>1;
	if(v<=d-l+1-t[t[p].l].s)
	  return (find(l,d,t[p].l,v)+t[p].w)%mod;
	return (calc(l,d)+find(d+1,r,t[p].r,v-d+l-1+t[t[p].l].s+t[t[p].l].o))%mod;
}
ll max(ll a,ll b)
{
	return a>b?a:b;
}
ll min(ll a,ll b)
{
	return a<b?a:b;
}
void pushup(ll l,ll r,int p)
{
	int a=t[p].l,b=t[p].r;
	ll d=l+r>>1;
	t[p].s=t[a].s+min(t[b].s+t[a].o,r-d);
	t[p].o=t[b].o+max(t[a].o-r+d+t[b].s,0);
	t[p].w=find(d+1,r,b,t[a].o);
	t[p].v=(t[a].v+t[p].w)%mod;
	return ;
}
int modify(ll l,ll r,int p,ll x,int v)
{
	if(l>x||r<x)
	  return p;
	if(!p)
	  ++c,p=c;
	if(l==r)
	{
		if(!v)
		{
			t[p].s=t[p].v=t[p].o=0;
			return p;
		}
		t[p].s=1,t[p].v=l%mod,t[p].o=v-1;
		return p;
	}
	ll d=l+r>>1;
	t[p].l=modify(l,d,t[p].l,x,v);
	t[p].r=modify(d+1,r,t[p].r,x,v);
	pushup(l,r,p);
	return p;
}
int main()
{
	int i;
	scanf("%d",&q);
	while(q)
	{
		--q;
		scanf("%lld%d",&x,&v);
		modify(1,N,1,x,v);
		printf("%d\n",t[1].v);
	}
	return 0;
}

```
