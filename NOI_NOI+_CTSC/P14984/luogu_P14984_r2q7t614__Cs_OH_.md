找规律题，不难。建议先做一下[银组](https://www.luogu.com.cn/problem/P14977)。

银组第二问有一种做法，就是把查询的这个数移到位置 $0$，然后倒着推回去（找到它上一次出现在位置 $0$ 的时刻）。

那么我们继承这个做法。先把大于 $\frac{t}{2}$ 的处理掉，于是 $l,r\le \frac{t}{2}$ 在时刻 $t$ 的 $[l,r]$ 这一段中，对应它们在 $[t+l,t+r]$ 中在位置 $0$。

由于回溯的时候连续的的一段结果还是连续的一段，那么我们只需要判断回溯完是那一段，以及中间哪些点到了最初的位置。

发现如果时刻 $t=3k-1,k\in\mathbb{Z}$，那么回溯时就直接到了 $k$ 这个位置，不会再动了。因此回到最初位置的点也是连续的，简单计算即可。

每次回溯会减少大概 $\frac{1}{3}$ 的长度和时间，于是复杂度就是 $O(\log_{\frac{2}{3}} t)$。$0$ 特判一下。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
ll q,l,r,t,le,ri,ans;
ll mv(ll x,bool tp)
{
	if(x<=1&&!tp) return 0;
	if(x%3==0) return x/3*2-1;
	if(x%3==1) return (x-1)/3*2;
	if(x%3==2)
	{
		if(tp) return mv(x+1,true);
		else return mv(x-1,false);
	}
	return -1;
}
void getlst()
{
	ll pl=le,pr=ri;
	le=mv(le,true);
	ri=mv(ri,false);
	while(pl%3!=2) pl++;
	while(pr>=pl&&pr%3!=2) pr--;
	if(pl>pr) return;
	pl=(pl+1)/3,pr=(pr+1)/3;
	ans+=max(0ll,min(pr,r)-max(pl,l)+1);
}
int main()
{
	scanf("%lld",&q);
	while(q--)
	{
		ans=0;
		scanf("%lld%lld%lld%lld%lld",&l,&r,&le,&ri,&t);
		if(le>t/2&&ri>t/2){printf("%lld\n",max(0ll,min(ri,r)-max(le,l)+1));continue;}
		if(ri>t/2)
		{ 
			ans+=max(0ll,min(ri,r)-max(t/2+1,l)+1);
			ri=t/2; 
		}
		le+=t,ri+=t;
		while(le<=ri&&ri!=0) getlst();
		if(le==0&&ri==0&&l==0) ans++;
		printf("%lld\n",ans);
	}
	return 0;
}
```
