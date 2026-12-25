[题目传送门](https://www.luogu.com.cn/problem/P14404)
## 思路
很明显对于当前数据范围 $2\le N \le 2 \times 10^5$，费用流会超时。

所以我们考虑 $O(N\log N)$ 的解法。

显然这题可以贪心处理，即反悔贪心。

那我们将选手从小到大排完序后，从分数最高的选手开始处理，因为高分选手更容易满足，选择范围更小。

**选择思路**

- 先匹配同国未使用的位置。
- 抢同国已使用的位置，并将原来的主人赶到新位置，即反悔贪心。
- 最后修改国籍，让费用增加。

### 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define pii pair<int,int>
#define fi first
#define se second
const int N=1e6+10;
int n,pos1,pos2;
int ans,u;
pii a[N],b[N];
int fr[N];
set<pii>s1[N];//同国可用
set<pii>s2;//总体
set<pii>s3[N];//同国可抢
bool cmp(pii x,pii y)
{
	return x.se<y.se;
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++)
	{
		cin>>a[i].fi>>a[i].se;
	}
	for(int i=1;i<=n;i++)
	{
		cin>>b[i].fi>>b[i].se;
	}
	sort(a+1,a+n+1,cmp);
	sort(b+1,b+n+1,cmp);
	for (int i = 1; i <= n; i++) 
	{
	    s1[b[i].fi].insert({b[i].se,i}); 
	    s2.insert({b[i].se,i}); 
	}
	for(int i=n;i>=1;i--)
	{
		pos1=n+1;
		pos2=n+1;
		auto it=s1[a[i].fi].lower_bound({a[i].se,0});
		if(it!=s1[a[i].fi].end())
		{
			pos1=it->se;//策略1
		}
		it=s3[a[i].fi].lower_bound({a[i].se,0});
		if(it!=s3[a[i].fi].end())
		{
			pos2=it->se;//策略2
			u=fr[pos2];
			if(s2.lower_bound({a[u].se,0})==s2.end())
			{
				pos2=n+1;//抢不了
			}
		}
		if(pos1!=n+1 || pos2!=n+1)
		{
			if(pos1<pos2)//优先策略一
			{
				fr[pos1]=i;
				s2.erase({b[pos1].se,pos1});
				s1[a[i].fi].erase({b[pos1].se,pos1});
			}
			else//其次策略2
			{
				u=fr[pos2];
				it=s2.lower_bound({a[u].se,0});
				pii x=*it;
				fr[x.se]=u;
				s2.erase(x);
    	        s1[b[x.se].fi].erase({b[x.se].se,x.se});
				if (b[x.se].fi != a[u].fi)//完美匹配不可抢
				{
				  s3[b[x.se].fi].insert({b[x.se].se, x.se});
				}
				s3[a[i].fi].erase({b[pos2].se,pos2});
				fr[pos2]=i;
			}
			continue;
		}
    //策略3
		ans++;
		it=s2.lower_bound({a[i].se,0});
		pii x=*it;
		fr[x.se]=i;
		s2.erase(x);
		s1[b[x.se].fi].erase({b[x.se].se,x.se});
		s3[b[x.se].fi].insert({b[x.se].se,x.se});
	}
	cout<<ans;
	return 0; 
}
```
