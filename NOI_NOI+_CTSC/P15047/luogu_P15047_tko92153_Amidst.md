简单题，但是有点细节。

## 思路

考虑对颜色数量分类讨论。

当 $k=1$ 时，显然无解。

当 $k=2$ 时，我们发现只有形如下图才会有解：

![](https://pic1.imgdb.cn/item/697ab570e6c1ecde597e5efa.png)

图中黄色表示颜色 $1$，绿色表示颜色 $2$。

所以 $k=2$ 时，如果两种颜色数量相差 $1$ 则有解，否则无解。

当 $k\ge 3$ 时，考虑推广 $k=2$ 的做法。不妨将数量最多的颜色记为 $mx$，根据 $k=2$ 的那张图可以发现，如果不将 $mx$ 放在交叉口位置，则可以放至多 $\lceil \frac{n}{2} \rceil$ 个，如果 $cnt_{mx}$ 超过这个值，无解。

考虑贪心。每次选取数量最多和最少的一对放置到上半部分，直到剩下 $\le 2$ 种颜色。

考虑剩下两种颜色怎么做。不妨记数量较多、较少的两种颜色为 $a,b$。我们发现此时 $a-b \le 2$，于是答案分为三种情况，简单讨论得到如下结果：

$$\begin{cases}
\{\{a,b,\dots,a,b\},\{a,b,\dots,a,b\}\}, & a-b=0 \\
\{\{a,b,\dots,a,b,a\},\{a,b,\dots,a,b\}\}, & a-b=1 \\
\{\{a,b,\dots,a,b,a\},\{a,b,\dots,a,b,a\}\}, & a-b=2 \\
\end{cases}$$

考虑剩下一种颜色怎么做。发现如果剩下一种颜色，该颜色只会留下至多两个，全部塞入下半部分即可，如果有两个，将上半部分的最后一个塞入下半部分。

发现不会有不剩余颜色的情况，然后就做完了。

一种更简洁的思路是剩余颜色等于 $2$ 的时候继续做贪心，做到剩余颜色为 $0$ 或 $1$，$1$ 已经讨论了，下面看一下 $0$ 的情况。

如果没有剩余颜色，将上半部分的最后两个放到下半部分即可。但是这种好像被剩下 $2$ 种颜色讨论掉了，但是可能如果只讨论剩下 $0$ 种和 $1$ 种也是能做的。

## 代码

`q.size()==2` 和 `q.size()==0` 的讨论任意选取其一即可。

```cpp
#include <bits/stdc++.h>
//#include <bits/extc++.h>
//#define int long long
#define INLINE inline __attribute__((always_inline))
#define __BEGIN_MULTITEST__ \
	signed T; \
	cin>>T; \
	while(T--) \
	{
#define __END_MULTITEST__ }
using ll=long long;
using ull=unsigned long long;
using i128=__int128;
using namespace std;
//using namespace __gnu_cxx;
//using namespace __gnu_pbds;
const int N=2e5+5;
int n,k,c,cr_lyl;
int cnt[N];
set<pair<int,int>> q;
basic_string<int> up,down;
signed main()
{
	cin.tie(nullptr)->sync_with_stdio(false);
//	__BEGIN_MULTITEST__
	cin>>n>>k>>c;
	for(int i=1;i<=n;i++)
	{
		int x;
		cin>>x;
		cnt[x]++;
	}
	for(int i=1;i<=k;i++)
		q.emplace(cnt[i],i);
	if(k==1) return cout<<-1<<'\n',0;
	if(k==2)
	{
		auto [cntmn,mn]=*q.begin(); q.erase(q.begin());
		auto [cntmx,mx]=*q.begin(); q.erase(q.begin());
		if(n>=7&&abs(cntmn-cntmx)==1)
		{
			cout<<n-4<<' '<<3<<'\n';
			for(int i=1;i<=n-4;i++)
				cout<<(i&1?mx:mn)<<" \n"[i==n-4];
			cout<<mn<<'\n';
			for(int i=1;i<=3;i++)
				cout<<(i&1?mx:mn)<<" \n"[i==3];
		}
		else
			cout<<-1<<'\n';
	}
	else
	{
		auto [mxcnt,mx]=*q.rbegin();
		if(mxcnt>n-mxcnt+1)
			return cout<<-1<<'\n',0;
		auto it=q.begin();
		cr_lyl=it->second;
		int tmp=(it->first)-1;
		q.erase(it);
		if(tmp) q.emplace(tmp,cr_lyl);
		while(q.size()>=2)
		{
			auto [mncnt,mn]=*q.begin();
			auto [mxcnt,mx]=*prev(q.end());
			up.push_back(mx),up.push_back(mn);
			q.erase(q.begin());
			q.erase(prev(q.end()));
			if(mncnt>1) q.emplace(mncnt-1,mn);
			if(mxcnt>1) q.emplace(mxcnt-1,mx);
		}
//		if(q.size()==2)
//		{
//			auto [cnt,c]=*q.begin();
//			auto [cntb,cb]=*prev(q.end());
//			while(cnt>1)
//			{
//				up.push_back(cb),up.push_back(c);
//				cnt--,cntb--;
//			}
//			down.push_back(cb),down.push_back(c);
//			cntb--,cnt--;
//			if(cntb) up.push_back(cb),cntb--;
//			if(cntb) down.push_back(cb),cntb--;
//			goto label;
//		}
		tmp=up.back();
		if(q.size()==1)
		{
			int c=q.begin()->second;
			down.push_back(c),down.push_back(tmp);
			if(q.begin()->first==2) down.push_back(c);
			up.pop_back();
		}
		else
		{
			down.push_back(up.back());
			up.pop_back();
			down.push_back(up.back());
			up.pop_back();
		}
//		label:
		cout<<up.size()<<' '<<down.size()<<'\n';
		for(auto i:up) cout<<i<<' ';
		cout<<'\n'<<cr_lyl<<'\n';
		for(auto i:down) cout<<i<<' ';
		cout<<'\n';
	}
//	__END_MULTITEST__
	return 0;
}
```
