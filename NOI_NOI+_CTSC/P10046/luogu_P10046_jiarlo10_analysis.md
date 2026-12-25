首先是绝对值，显然要去掉绝对值。

由于原题要求一个最优解（最大值），我们不妨将绝对值转化成最大值。

即 $|a-b| = \max(a-b,b-a)$。

（说人话就是要给 $a,b$ 加上正负号）

显然，路径上 $u \to v$ 的边可以表示为 $F(a_u)=-F(b_v)$，$F$ 表示符号。

所以，合法的路径方案（不一定联通，但每个点都经过且仅经过一次）至少要求 $a,b$ 间相反符号的数量相等。

在这的基础上，我们还要思考怎样的路径是哈密顿路径。

- 你的路线要联通（不能散成几块）

那我们讨论怎么样是“散成几块”的方案。

显然，`(-,+)` 和 `(+,-)` 之间无法联通。

如何让他们联通呢？使用 `(+,+)` 和 `(-,-)` 即可（注意 `(+,+)` 和 `(-,-)` 必须成对出现）。

所以总结下来就是这样的：

- `(+,+)` 和 `(-,-)` 必须成对出现

- 当 `(-,+)` 和 `(+,-)` 同时出现时，必须有 `(+,+)` 和 `(-,-)`

在满足上述规则的情况下，尽可能使答案最大。

具体来说，我们可以应用贡献的思想，一开始先让所有点为 `(-,+)` 或 `(+,-)`。若 $a > b$ 为 `(+,-)`，否则为 `(-,+)`。

然后，如果 `(-,+)` 和 `(+,-)` 同时出现，我们根据贡献大小把一部分 `(-,+)` 和 `(+,-)` 改为 `(+,+)` 和 `(-,-)`。

显然，把点 $i$ 改为 `(+,+)` 的贡献为 $2\min(a_i,b_i)$，改为 `(-,-)` 的贡献为 $-2\max(a_i,b_i)$。 用两个大根堆维护即可。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
struct st{
	int id;
	int v;
	st(int id,int v):id(id),v(v){}
};
bool operator<(st a,st b)
{
	if(a.v != b.v)return a.v < b.v;
	else return a.id < b.id;
}
bool vis[100005];
priority_queue<st> s1,s2;
int n,ans;
int lnum;
bool func(bool must=false) //改一对
{
	while(!s1.empty() && vis[s1.top().id])s1.pop();
	while(!s2.empty() && vis[s2.top().id])s2.pop();
	if(s1.empty() || s2.empty())return false;
	st a = s1.top(),b = s2.top();
	s1.pop();
	s2.pop();
	if(a.id != b.id)
	{
		if(must || a.v + b.v > 0)return ans += a.v + b.v,1;
		else return false;
	}
	else
	{
		if(!must)return false;
		else
		{
			while(!s1.empty() && vis[s1.top().id])s1.pop();
			while(!s2.empty() && vis[s2.top().id])s2.pop();
			if(s1.empty() && s2.empty())return false;
			else if(s1.empty())
			{
				st d = s2.top();
				s2.pop();
				ans += a.v + d.v;
				return true;
			}
			else if(s2.empty())
			{
				st c = s1.top();
				s1.pop();
				ans += b.v + c.v;
				return true;
			}
			else
			{
				st c = s1.top();
				st d = s2.top();
				if(a.v + d.v > b.v + c.v)
				{
					s2.pop();
					ans += a.v + d.v;
				}
				else
				{
					s1.pop();
					ans += b.v + c.v;
				}
				return true;
			}
		}
	}
}
int ts1,ts2;//特殊的，全为 (-,+) 或 (+,-)
signed main()
{
	cin>>n;
	for(int i=1;i<=n;i++)
	{
		int a,b;
		cin>>a>>b;
		ts1 += a-b;
		ts2 += b-a;
		if(a >= b)lnum++;
		ans += abs(a - b);
		int v1 = 2 * min(a,b);
		int v2 = 2 * max(a,b);
		v2 = -v2;
		s1.push(st(i,v1));
		s2.push(st(i,v2));
	}
	if(lnum != n && lnum != 0)
	{
		func(true);
	}
	while(func());
	cout<<max(ans,max(ts1,ts2));
}

```
