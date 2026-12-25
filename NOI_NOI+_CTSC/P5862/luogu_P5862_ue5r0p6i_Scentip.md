神秘构造题。显然答案具有可二分性，所以二分答案。假设当前需要 check 的是二分出的 $x$。然后根据 Ermek 的操作，进行前 $x$ 次操作。由序列 $S$ 得到序列 $A$。考虑证明一个结论：Ermek 做完所有操作，Aizhan 再做操作毫无影响。考虑两个点 $a,b$ 是 Aizhan 需要交换的，设他们在 Ermek 结束操作后的位置分别是 $c,d$，那么 Aizhan 只需要交换 $c,d$ 即可，并且再还原一下原操作序列即可。对于一个二分出来的 $x$，让 $i\to A_i$ 连边的置换环数，令 $C$ 为置换环数。则 Aizhan 所需操作数是 $n-C$。然后根据二分出来的最终确定答案 $R$ 进行阶段性的操作序列还原即可。大概就是假设当前是交换 $a,b$，这个操作序列是在 Ermek 进行完前 $R$ 次操作得到的置换为基础的，那么就需要找到这两个元素在当前阶段的真实位置。需要简单处理一下 0-based 和 1-based 的区别。

```c++
#include <bits/stdc++.h>
using namespace std;
const int N = 2e5+5, M = 6e5+5;
int n, s[N], m, p[M], q[M], pos[N], a[N], x[M], y[M], t;
bool vis[N];
bool check(int x, int cnt) {
	for(int i=1; i<=n; i++) 
		a[i] = s[i], vis[i] = 0, pos[s[i]] = i;
	for(int i=1; i<=x; i++)
		swap(pos[a[p[i]]], pos[a[q[i]]]),
		swap(a[p[i]], a[q[i]]);
	for(int i=1; i<=n; i++) if(!vis[i]) {
		cnt++, vis[i] = 1; int j = i;
		while(!vis[a[j]+1])
			j = a[j]+1, vis[j] = 1;
	} return n-cnt <= x;
} int main() {
	scanf("%d", &n);
	for(int i=1; i<=n; i++)
		scanf("%d", &s[i]), pos[s[i]] = i;
	scanf("%d", &m);
	for(int i=1; i<=m; i++)
		scanf("%d %d", &p[i], &q[i]),
		p[i]++, q[i]++;
	int l = 0, r = m;
	while(l<r) {
		int mid = l+r>>1;
		if(check(mid, 0)) r = mid;
		else l = mid+1;
	} printf("%d\n", r);
	for(int i=1; i<=n; i++)
		a[i] = s[i], pos[s[i]] = i;
	for(int i=1; i<=r; i++)
		swap(pos[a[p[i]]], pos[a[q[i]]]),
		swap(a[p[i]], a[q[i]]);
	for(int i=1; i<=n; i++) if(a[i]!=i-1) {
		x[++t] = a[i], y[t] = i-1;
		int j = pos[i-1];
		swap(pos[a[i]], pos[a[j]]), swap(a[i], a[j]);
	} while(t<r) t++, x[t] = y[t] = 0;
	for(int i=1; i<=n; i++)
		a[i] = s[i], pos[s[i]] = i;
	for(int i=1; i<=r; i++)
		swap(pos[a[p[i]]], pos[a[q[i]]]),
		swap(a[p[i]], a[q[i]]),
		printf("%d %d\n", pos[x[i]]-1, pos[y[i]]-1),
		swap(a[pos[x[i]]], a[pos[y[i]]]),
		swap(pos[x[i]], pos[y[i]]);
	return 0;
}
```
