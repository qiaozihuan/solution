比较有趣的一道贪心。首先容易看出这是一个基环内向森林。

首先考虑将问题转化为最大和最小的存活人数。

然后找一下性质。发现入度为 0 的点一定会存活。若是最小存活人数，容易发现存活的就只有这些点和环上的一个点（或者没有）。

然后考虑如何求最大存活。对于某一条链，按照奇偶性（遍历深度）分类，容易发现使奇数层存活，偶数层死亡时存活人数最多。当然多条链时要拓扑排序处理一下。

其实这时问题几乎完成了，但还有一种情况就是对于每一条链，环的节点都处在偶数层的时候。此时拓扑排序不会处理到他们。此时只剩下的是一些环。贪心的保留他们的一半即可。

```cpp
#include <cstdio>
#include <cstring>
#include <iostream>
#include <algorithm>
using namespace std;

const int N = 1000005;
int n, minn, maxn, h, to[N], d[N], q[N], die[N], lv[N];

int main(){
	scanf("%d", &n); for(int i = 1; i <= n; i ++) scanf("%d", &to[i]), d[to[i]] ++;
	for(int i = 1; i <= n; i ++) if(! d[i]){
		q[++ maxn] = i; ++ minn;
	}
	h = 1;
	while(h <= maxn){
		int x = q[h ++]; if(die[to[x]]) continue;
		die[to[x]] = true; int y = to[to[x]]; lv[y] = true; d[y] --;
		if(d[y] == 0) q[++ maxn] = y;
	}
	for(int i = 1; i <= n; i ++) if((! die[i]) && d[i]){
		int cnt = 0, flag = 0;
		for(int x = i; ! die[x]; x = to[x]){cnt ++; flag |= lv[x]; die[x] = true; if(to[x] == i) break;}
		maxn += cnt / 2; if(cnt > 1 && (! flag)) minn ++;
	}
	printf("%d %d\n", n - maxn, n - minn); return 0;
}
```
