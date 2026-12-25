~~（不是哥们？学校模拟赛赛时切过了，当时随口一说这是黄，结果是个紫？！）~~

咳咳咳，传送门：[P5980 \[PA 2019\] Herbata](https://www.luogu.com.cn/problem/P5980)。

## 思路

首先我们知道：热量不能自发地从低温物体传向高温物体 —— [热力学第二定律](https://baike.baidu.com/item/%E7%83%AD%E5%8A%9B%E5%AD%A6%E7%AC%AC%E4%BA%8C%E5%AE%9A%E5%BE%8B/473407)。在本题的体现上就是热量不可能上升。

很显然的，由于一杯水可以分为任意多任意小的部分，那我们一定可以将其**冷却**至一个任意一个更低的温度。

那我们只需要把初始状态和目标状态排个序，计算热量差即可，如果热量差出现负数或最终热量差不为 $0$（因为 $l$ 一样，所以最终热量差不为 $0$ 即为 $\sum a_i \ne \sum b_i$） 那么就不可能转化指目标状态。

（定义第 $i$ 杯水的热量为 $l_i\times a_i$。）

非常良心的是本题的热量差最大不会到 $10^6\times 10^6=10^{12}$，仅需使用 `long long`，不需使用高精度，模拟即可。

## code

```cpp
#include<bits/stdc++.h>
#define N 100010
using namespace std;
typedef long long LL;
//十年OI一场空，不开long long见祖宗
int T;
struct water{
	int l , t;
}a[N] , b[N];
bool cmp(water a , water b){
	return a.t > b.t;
}
int main() {
	//freopen(".in", "r", stdin);
	//freopen(".out", "w", stdout);
	scanf("%d", &T);
	while(T--){
		int n;
		scanf("%d", &n);
		for(int i = 1 ; i <= n ; ++i){
			int l;
			scanf("%d%d%d", &l , &a[i].t , &b[i].t);
			a[i].l = b[i].l = l;
		}
		sort(a + 1 , a + 1 + n , cmp);
		sort(b + 1 , b + 1 + n , cmp);
		LL cnt = 0;
		for(int l = 1 , l_ = 1 ; l <= n && l_ <= n ;){
			int num = min(a[l].l , b[l_].l);
			a[l].l -= num,
			b[l_].l -= num;
			cnt += 1LL * num * (a[l].t - b[l_].t);
			if(cnt < 0)
				break;
			if(!a[l].l)
				l += 1;
			if(!b[l_].l)
				l_ += 1;
		}
		if(cnt != 0)
			printf("NIE\n");
		else
			printf("TAK\n");
	}
}
```
