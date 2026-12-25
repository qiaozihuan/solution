### 题意
有一条线段，上面有一些定时出现的点，你有两个机器人（最大速度相等），求让所有点都及时被至少一个机器人到达的最小速度（整数）。
### 分析
妙题。

想到可以二分最小速度，然后检验可行性。

设两个机器人当前可能在的位置范围分别为 $[l_1,r_1]$ 和 $[l_2,r_2]$，初始显然是所有位置。那么 $\Delta t=t_i-t_{i-1}$ 秒后，最多走 $d=v \Delta t$，可以出现在 $[l_1 - d,r_1 + d]$ 和 $[l_2 -d,r_2 + d]$。如果出现的点都不在这两个范围中，那么该速度下无法实现；如果在其中一个范围，那么当前这个范围就有 $l = r = c_i$；如果同时处于两个范围中，那么必定有一个机器人 $l = r = c_i$，另一个只可能出现在这两个范围中，所以将它们并起来就是另一个机器人可能出现的位置（另外显然它们相交，所以可以直接取两端）。
### 实现
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long LL;
const int N = 1e6 + 10;
LL t[N],c[N],n;
bool check(LL v)
{
	LL l1 = 0,r1 = 1e9,l2 = 0,r2 = 1e9;
	for(int i = 1; i <= n; i ++)
	{
		LL d = (t[i] - t[i - 1]) * v;
		l1 -= d,r1 += d,l2 -= d,r2 += d;
		if(l1 <= c[i] && c[i] <= r1 && l2 <= c[i] && c[i] <= r2) l1 = min(l1,l2),r1 = max(r1,r2),l2 = r2 = c[i];
		else if(l1 <= c[i] && c[i] <= r1) l1 = r1 = c[i];
		else if(l2 <= c[i] && c[i] <= r2) l2 = r2 = c[i];
		else return 0;
	}
	return 1;
}
int main()
{
	int tt;
	cin>>tt;
	while(tt --)
	{
		cin>>n;
		for(int i = 1; i <= n; i ++) cin>>t[i]>>c[i];
		LL l = 0,r = 1e9 + 1;
		while(l < r)
		{
			LL mid = l + r >> 1;
			if(check(mid)) r = mid;
			else l = mid + 1;
		}
		if(l > 1e9) puts("-1");
		else cout<<l<<'\n';
	}
	return 0;
}
```
