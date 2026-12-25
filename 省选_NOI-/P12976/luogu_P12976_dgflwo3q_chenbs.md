数学题。

考虑 $x_a$ 和 $x_b$ 需要满足的条件：

$$\forall i, l_{a,i} \le x_a + y_i \le r_{a,i}, l_{b,i} \le x_b + y_i \le r_{b,i}$$

移项得，

$$\forall i, l_{a,i} - x_a \le y_i \le r_{a,i} - x_a, l_{b,i} - x_b \le y_i \le r_{b,i} - x_b$$

所以，

$$\forall i, l_{b,i} - x_b \le r_{a,i} - x_a, l_{a,i} - x_a \le r_{b,i} - x_b$$

再移项，

$$\forall i, l_{b,i} - r_{a,i} + x_a \le x_b, l_{a,i} - r_{b,i} + x_b \le x_a$$

由数学知识，前面的 $\forall i$ 可以进一步转换为 $x_a +\max\{l_{b,i} - r_{a,i}\} \le x_b$，符合差分约束的形式。

另外，题目中还有一个条件 $x_a \ge 0$。这个也很好处理，一种实现方法是：建立一个节点 $0$，从节点 $0$ 向所有的点连权值为 $0$ 的边即可。（相当于 $x_a \ge x_0 + 0$）

差分约束得到了最小的 $x$ 之后，容易证明一定存在 $y$ 符合条件，贪心取最小即可。

时间复杂度 $O(n^3)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n, l[505][505], r[505][505], mp[505][505], vis[505], cnt[505];
queue<int> q;
long long x[505]; // 这里用 long long 防止加的时候爆炸
void spfa() {
	memset(x, -1, sizeof x);
	q.push(0), vis[0]=1, x[0]=0;
	while(!q.empty()) {
		int cur=q.front();
		q.pop();
		vis[cur]=0;
		for(int i=1; i<=n; i++) {
			if(i!=cur && x[cur]+mp[cur][i] > x[i]) {
				x[i] = x[cur]+mp[cur][i];
				if(++cnt[i] > n) cout<<-1, exit(0); // 判无解
				if(!vis[i]) vis[i]=1, q.push(i);
			}
		}
	}
}
int main() {
	scanf("%d", &n);
	for(int i=1; i<=n; i++)
		for(int j=1; j<=n; j++)
			scanf("%d", &l[i][j]);
	for(int i=1; i<=n; i++)
		for(int j=1; j<=n; j++)
			scanf("%d", &r[i][j]);
	for(int a=1; a<=n; a++)
		for(int b=1; b<=n; b++) {
			int t=-1e9;
			for(int i=1; i<=n; i++) t=max(t, l[b][i]-r[a][i]);
			mp[a][b]=t;
		}
	spfa();
	for(int i=1; i<=n; i++) cout<<x[i]<<" ";
	cout<<'\n';
	for(int i=1; i<=n; i++) {
		long long t=0;
		for(int j=1; j<=n; j++) t=max(t, l[j][i]-x[j]);
		cout<<t<<" ";
	}
	return 0;
}
```
