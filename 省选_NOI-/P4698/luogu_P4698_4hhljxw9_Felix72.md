题目有挑选个数限制，先考虑 WQS 二分，若峰值横坐标大于限制则直接取峰值，否则正常 WQS 即可。

二分的内部判断函数可以用反悔贪心实现，用两个小根堆表示新开一间房处理当前订单，以及退掉一单用那间房处理当前订单两种方案。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 500010;
typedef pair < long long, long long > PII;
int n, m, k;
struct node {int opt; long long val, num;} s[2 * N];
inline bool cmp(node u, node v)
{
	if(u.num == v.num) return u.opt < v.opt;
	return u.num > v.num;
}
priority_queue < long long, vector < long long >, greater < long long > > q1, q2;
inline PII pd(long long x)
{
	while(!q1.empty()) q1.pop();
	while(!q2.empty()) q2.pop();
	long long ans = 0, sig = 0;
	for(int i = 1; i <= n + m; ++i)
	{
		if(s[i].opt == 1) q1.push(s[i].val);
		else
		{
			long long n1, n2; n1 = -5e9, n2 = -5e9;
			if(!q1.empty()) n1 = s[i].val + x - q1.top();
			if(!q2.empty()) n2 = s[i].val + x - q2.top();
			if(n1 >= n2 && n1 >= 0)
			{
				ans += n1; ++sig;
				q1.pop();
				q2.push(s[i].val + x);
			}
			else if(n2 >= 0)
			{
				ans += n2;
				q2.pop();
				q2.push(s[i].val + x);
			}
		}
	}
	return {ans, sig};
}
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> m >> k;
	for(int i = 1; i <= n; ++i) cin >> s[i].val >> s[i].num, s[i].opt = 1;
	for(int i = 1; i <= m; ++i) cin >> s[n + i].val >> s[n + i].num, s[n + i].opt = 2;
	sort(s + 1, s + n + m + 1, cmp);
	PII cur = pd(0);
	if(cur.second <= k) {cout << cur.first << '\n'; return 0;}
	long long l = -2e9, r = 2e9, fin;
	while(l <= r)
	{
		long long mid = (l + r) >> 1;
		PII cur = pd(mid);
		if(cur.second >= k) fin = cur.first - k * mid, r = mid - 1;
		else l = mid + 1;
	}
	cout << fin << '\n';
	return 0;
}
```
