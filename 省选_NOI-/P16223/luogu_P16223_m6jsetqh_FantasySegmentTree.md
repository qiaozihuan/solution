我们充分发扬人类智慧，将所有点按照 $x^2+y^2$ 排序，这样不需要旋转，而且根据之前的平面最远点对不断加强的经验，对称式更能充分考虑两种坐标之间的关系，且 $x^2+y^2$ 不会受到正负的影响，因此 $x^2+y^2$ 是绝佳的选择。

接着，根据我们的直觉，最远的点在平面内一定不会离得太近，因此枚举 $i$ 到 $n$ 之间的数，如果 $n - i \geq 2000$，那么只枚举 $i + 1$ 到 $i+1000$ 之间的数以及 $n-1000$ 到 $n$ 之间的数，然后你就过了！

```
#include <iostream>
#include <algorithm>
#include <cmath>
using namespace std;

long long n, maxk1, maxk2;

double maxn;

struct node {
	double x, y;
	long long id;
}a[500005];

bool cmp(node p, node q) {
	return p.x * p.x + p.y * p.y < q.x * q.x + q.y * q.y;
}

int main() {
	long long T;
	cin >> T; 
	while(T--) {
		cin >> n;
		for(long long i = 1; i <= n; i++) {
			cin >> a[i].x >> a[i].y;
			a[i].id = i;
		}
		sort(a + 1, a + n + 1, cmp);
		for(long long i = 1; i <= n; i++) {
			for(long long j = i + 1; j <= min(n, i + 1000); j++) {
				if(i == j) continue;
				if((a[i].x - a[j].x) * (a[i].x - a[j].x) + (a[i].y - a[j].y) * (a[i].y - a[j].y) >= maxn) {
					maxn = (a[i].x - a[j].x) * (a[i].x - a[j].x) + (a[i].y - a[j].y) * (a[i].y - a[j].y);
					maxk1 = a[i].id, maxk2 = a[j].id;
				}
			}
			for(long long j = max(i + 1, n - 1000); j <= n; j++) {
				if(i == j) continue;
				if((a[i].x - a[j].x) * (a[i].x - a[j].x) + (a[i].y - a[j].y) * (a[i].y - a[j].y) >= maxn) {
					maxn = (a[i].x - a[j].x) * (a[i].x - a[j].x) + (a[i].y - a[j].y) * (a[i].y - a[j].y);
					maxk1 = a[i].id, maxk2 = a[j].id;
				}
			}
		}
		printf("%lld %lld\n", maxk1 - 1, maxk2 - 1);
		maxn = 0;
	}
}
```

PS：原思路中枚举 $i$ 到 $i+1000$ 的部分来自 hhx8824 的灵感，因为预估出题人一定会把看似离得很近的点放的很远，因此添加了这个部分的枚举。
