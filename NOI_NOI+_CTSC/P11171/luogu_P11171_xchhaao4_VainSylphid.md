好牛好神秘的爆搜题。

大部分内容官方题解已经讲得很清楚了，想学做法先去看官方题解。

但是官方题解优化上界这一部分，这个枚举拆分数也太搞笑了吧，直接用那个 dp 算一下就行了。

具体地，设 $g(i)$ 表示序列长度为 $i$ 时能构造出的最大数，枚举 $0$ 的个数 $j$，显然有：

$$\max((g(i-j)+2^{i-j})\times(2^j-1))\rightarrow g(i)$$

边界条件为 $g(0)=0$。预处理这个东西作为记忆化搜索中的上界，直接拿 $2^{n-1}$ 作为下界卡卡就过了。感觉这样过没啥含金量，官方题解对上下界的分析还是挺牛的。


```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
struct hash_map{
    struct Data{
    	ll u;int v,nxt;
    }e[500005];
    const int tmod = 300009;
    int h[300011],cnt;
    int& operator[](ll u)
	{
   	    int hu = u % tmod;
    	for(int i = h[hu];i;i = e[i].nxt)
        	if(e[i].u == u)
				return e[i].v;
    	return e[++cnt] = {u,0,h[hu]},h[hu] = cnt,e[cnt].v;
    }
    hash_map(){cnt = 0,memset(h,0,sizeof(h));}
}mp[33];
ll T,x,c,lim[33];
int solve(ll n,ll s)
{
	if(!s)
		return 1;
	if(!n)
		return 0;
	if(s < (1LL << (n - 1)) || s > lim[n])
		return 0;
	int& t = mp[n][s];
	if(t)
		return (t != -1);
	for(int i = 1;i <= n;i++)
		if(s % ((1LL << i) - 1) == 0 && solve(n - i,s / ((1LL << i) - 1) - (1LL << (n - i))))
			t = i;
	return t ? 1 : 0;	
}
ll ans[43],pos;
void calc(ll n,ll s)
{
	if(!s)
	{
		for(ll i = 1;i <= n;i++)
			ans[++pos] = 1;
		return;
	}
	int t = mp[n][s];
	calc(n - t,s / ((1LL << t) - 1) - (1LL << (n - t)));
	for(ll i = 1;i <= pos;i++)
		ans[i]++;
	pos += t;
}
int main()
{
	scanf("%lld",&T);
	for(ll i = 1;i <= 31;i++)
		for(ll j = 1;j <= i;j++)
			lim[i] = max(lim[i],(lim[i - j] + (1LL << (i - j))) * ((1LL << j) - 1));
	while(T--)
	{
		scanf("%lld",&x);
		bool f = 0;
		for(ll i = 1;i <= 31;i++)
			if(solve(i,x))
			{
				memset(ans,0,sizeof ans),pos = 0,calc(i,x),f = 1;
				break;
			}
		if(!f)
			printf("-1\n");
		else
		{
			printf("%lld\n",pos);
			for(ll i = 1;i <= pos;i++)
				printf("%lld%c",ans[i]," \n"[i == pos]);
		}
	}
    return 0;
}
```
