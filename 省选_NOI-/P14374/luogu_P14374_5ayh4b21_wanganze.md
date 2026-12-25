## 背景 & 题意
有一个序列 $v$，求选不相邻的 $k$ 项的最大和。

[双倍经验](https://www.luogu.com.cn/problem/P1484)，其实不止双倍，就挂了一个最像的。

注意上面这题是至多选 $k$ 个，本题是选 $k$ 个，其他条件均相同。
## 分析
反悔贪心经典题。

首先建立一个优先队列，把所有点入队，每有效出队一次就是选中一个数。

先取队首出队，作为当前选的数，然后标记相邻的两项不能取。

但是这样是错误的，有可能取与队首 $t$ 相邻的两项（显然一定同时选择）会比取 $t$ 优 $\Delta = v_{pre_t} + v_{ne_t} - v_{t}$。

所以可以用双向链表实现反悔操作：将 $v_t$ 设为 $\Delta$，然后删除相邻两项，将 $t$ 再次入队。如果取相邻两项更优的话，$t$ 会再次出队（相当于没取 $t$，而是相邻两项都选了），答案正好就是原来相邻两项的和。同时再次选 $t$ 时，相邻两项已经变成了和原来的 $t$ 隔开的最近两项，正好约束了再次选 $t$ 时不能相邻。
## 实现
复杂度 $O(n\log n)$。

注意把首尾设为负无穷，不然会获得 $0$ 分。
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long LL;
const int N = 2e5 + 10;
LL pre[N],ne[N],v[N];
struct dis
{
	LL v,pos;
	bool operator < (const dis &w) const
	{
		return v < w.v;
	}
};
LL n,ans;
bool st[N];
priority_queue<dis> q;
void del(int x)
{
	st[x] = 1;
	pre[ne[x]] = pre[x];
	ne[pre[x]] = ne[x];
}
int main()
{
	cin>>n;
	for(int i = 1; i <= n; i ++)
	{
		cin>>v[i];
		pre[i] = i - 1,ne[i] = i + 1;
		q.push({v[i],i});
	}
	v[0] = v[n + 1] = -1e18;
	for(int i = 1; i <= (n + 1) / 2; i ++)
	{
		auto t = q.top();
		while(!q.empty() && st[t.pos]) q.pop(),t = q.top();
		q.pop();
		ans += t.v;
		v[t.pos] = v[ne[t.pos]] + v[pre[t.pos]] - v[t.pos];
		q.push({v[t.pos],t.pos});
		del(pre[t.pos]),del(ne[t.pos]);
		printf("%lld\n",ans);
	}
	return 0;
}
```
