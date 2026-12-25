### 题意
有一排糖果，每颗糖有一定价值，现在让你从 $1$ 到 $\lfloor \frac{n}{2} \rfloor $ 选出 $i$ 颗两两不相邻糖果，求最大价值。
### 思路
显然，$n$ 颗糖果中，选出最多两两不相邻的糖果最多也只有 $\lceil \frac{n}{2} \rceil $ 颗了，所以只用考虑合法情况。注意到正常贪最大值肯定假，所以要考虑消除贪心后效性（也就是反悔贪心）。考虑三颗连续糖价值为 $x,y,z$：先选第二颗，然后把第二颗价值设为 $x+z-y$，并把左右两颗糖标记为不能选。当选第一三颗糖更优，我们就会重复选两次第二颗糖，价值变为为 $$y+x+z-y=x+z$$，相当于直接选第一三颗。实现时注意由于没有第 $0$ 和第 $n+1$ 颗，所以将它们的价值设为设为负无穷，以保证不会选。以上思路很容易用优先队列实现。
### Code
```cpp
#include <bits/stdc++.h>
#define int long long
const int N=5e5+5;
using namespace std;
struct candy {
	int val, l, r;
} p[N];
struct Node {
	int val, id;
	bool operator <(Node b) const {
		return val < b.val;
	}
};
priority_queue<Node> q;
int n, m, ans;
bool vis[N];
void Delete(int x) {
	p[x].l = p[p[x].l].l;
	p[x].r = p[p[x].r].r;
	p[p[x].l].r = x;
	p[p[x].r].l = x;
}
signed main() {
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for (int i = 1; i <= n; ++i) {
		cin>>p[i].val;
		p[i].l = i - 1;
		p[i].r = i + 1;
		q.push({p[i].val, i});
	}
	p[0]={-N*N,0,1};p[n+1]={-N*N,n,n+1};
	if(n&1)m=n/2+1;else m=n/2;
	for (int i = 1; i <= m; ++i) {
		while (vis[q.top().id])	q.pop();
		Node now = q.top();
		q.pop();
		ans += now.val;
		vis[p[now.id].l] = vis[p[now.id].r] = 1;
		p[now.id].val = p[p[now.id].l].val + p[p[now.id].r].val - p[now.id].val;
		q.push({p[now.id].val, now.id});
		Delete(now.id);
		cout<<ans<<endl;
	}
	return 0;
}

```
