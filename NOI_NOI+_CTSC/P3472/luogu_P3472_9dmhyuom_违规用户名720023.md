# P3472 [POI 2008] MAF-Mafia

前情懒得写了。

## 思路

先一步转换，转换为求最多和最少活多少个人。

注意到原图是一个基环森林状物，并且对于每一个根向树，其叶子一定不会被人刀掉，因为没人指。于是考虑拓扑。

对于死不掉的人，他们指向的人必死。注意他们指向的人指向的人不一定会不会死，但是可以被打死，先记录一下待用。

这部分代码：

```cpp
while(!q.empty()) {
	int t = q.front();
	q.pop();
	if(isd[nxt[t]]) continue; // 细节如果被别人打死了就不再打了
	isd[nxt[t]] = 1; // 标记必死
	d[nxt[nxt[t]]]--;
	iscd[nxt[nxt[t]]] = 1; // 标记可以死
	if(d[nxt[nxt[t]]] == 0) mx++, q.push(nxt[nxt[t]]);
}
```

于是就处理完了树的部分。

对于环的部分，每个环如果没有在树情况中可以死的点且不是自环，那么一定剩下一个人死不掉。最多可以有人数一半下取整的人死不掉。

这部分代码：

```cpp
for(int i = 1; i <= n; i++) {
	if(d[i] && !isd[i]) {
		int np = i, len = 0;
		bool f = 1; // 记录有没有可以死的点
		while(!isd[np]) {
			len++;
			isd[np] = 1;
			if(iscd[np]) f = 0;
			np = nxt[np];
		}
		if(f && len > 1) mi++;
		mx += len / 2;
	}
}
```

于是做完了。

## Code

```cpp
#include <iostream>
#include <queue>
#define int long long
using namespace std;
int n, nxt[1000010], d[1000010];
int mx, mi;
bool isd[1000010], iscd[1000010];
signed main() {
	cin >> n;
	for(int i = 1; i <= n; i++) cin >> nxt[i], d[nxt[i]]++;
	queue<int> q;
	for(int i = 1; i <= n; i++) {
		if(d[i] == 0) q.push(i), mx++, mi++;
	}
	while(!q.empty()) {
		int t = q.front();
		q.pop();
		if(isd[nxt[t]]) continue;
		isd[nxt[t]] = 1;
		d[nxt[nxt[t]]]--;
		iscd[nxt[nxt[t]]] = 1;
		if(d[nxt[nxt[t]]] == 0) mx++, q.push(nxt[nxt[t]]);
	}
	for(int i = 1; i <= n; i++) {
		if(d[i] && !isd[i]) {
			int np = i, len = 0;
			bool f = 1;
			while(!isd[np]) {
				len++;
				isd[np] = 1;
				if(iscd[np]) f = 0;
				np = nxt[np];
			}
			if(f && len > 1) mi++;
			mx += len / 2;
		}
	}
	cout << n - mx << ' ' << n - mi;
	return 0;
}
```
