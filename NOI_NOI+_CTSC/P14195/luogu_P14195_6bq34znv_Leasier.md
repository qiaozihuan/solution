~~感觉这题很 hard。~~

-----

注意到任意一条劣弧的长度的上确界为 $\lfloor \dfrac{n}{2} \rfloor$。

为了获取所求弦的信息，考虑构造一个劣弧尽可能长的点对 $(u, v)$，然后让它对应的最短路**一定**经过所求弦。

注意到不经过所求弦的情况仅可能是所求弦“近乎”被 $(u, v)$ 垂直平分，不妨初始令 $(u, v) = (1, \lfloor \dfrac{n}{2} \rfloor + 1)$，然后在环上旋转即可。

接下来询问 $(u, v - 1), (u, v + 1)$ 的最短路，获取离 $v$ 较近的一个端点在哪个方向。具体地：

- 若 $\text{dis}_{u, v - 1} = \text{dis}_{u, v} - 1$，存在一个 $[u, v]$ 中的端点。
- 若 $\text{dis}_{u, v + 1} = \text{dis}_{u, v} - 1$，存在一个 $[v, v + \text{dis}_{u, v})$ 中的端点。
- 否则，$v$ 为端点之一。

对于上面两种情况，可以通过二分求出离 $v$ 较近的端点的位置。

接下来，考虑询问 $(v, v + \lfloor \dfrac{n}{2} \rfloor)$ 的最短路 $d$，则答案可能为 $v + (\lfloor \dfrac{n}{2} \rfloor - d + 1)$ 和 $v + (\lfloor \dfrac{n}{2} \rfloor + d + 1)$ 之一。在 $\lfloor \dfrac{n}{2} \rfloor - d + 1 \neq 1$ 时再问一次即可。

询问次数为 $\log n + O(1)$。~~常数懒得算了，反正能过（~~

代码：
```cpp
#include <stdio.h>

int n;

int cycle(int x){
	if (x <= 0) return x + ((-x) / n + 1) * n;
	return (x - 1) % n + 1;
}

int ask(int x, int y){
	int ans;
	printf("? %d %d\n", cycle(x), cycle(y));
	fflush(stdout);
	scanf("%d", &ans);
	return ans;
}

void answer(int u, int v){
	printf("! %d %d\n", cycle(u), cycle(v));
	fflush(stdout);
	scanf("%*d");
}

void solve(){
	int half, u, v, base, ru, dis;
	scanf("%d", &n);
	if (n % 2 == 0){
		half = n / 2;
		u = 1;
		v = half + 1;
		while (ask(u, v) == half){
			u++;
			v++;
		}
	} else {
		half = (n - 1) / 2;
		u = 1;
		v = half + 1;
		while (true){
			if (ask(u, v) < half) break;
			v++;
			if (ask(u, v) < half) break;
			u++;
		}
	}
	base = ask(u, v);
	if (ask(u, v - 1) == base - 1){
		int l = u, r = v;
		while (l <= r){
			int mid = (l + r) >> 1;
			if (ask(u, mid) + (v - mid) == base){
				r = mid - 1;
				ru = mid;
			} else {
				l = mid + 1;
			}
		}
	} else if (ask(u, v + 1) == base - 1){
		int l = v, r = v + base - 1;
		while (l <= r){
			int mid = (l + r) >> 1;
			if ((mid - v) + ask(mid, u) == base){
				l = mid + 1;
				ru = mid;
			} else {
				r = mid - 1;
			}
		}
	} else {
		ru = v;
	}
	dis = ask(ru, ru + half);
	if (half - dis + 1 != 1 && ask(ru, ru + (half - dis + 1)) == 1){
		answer(ru, ru + (half - dis + 1));
	} else {
		answer(ru, ru + (half + dis - 1));
	}
}

int main(){
	int t;
	scanf("%d", &t);
	for (int i = 1; i <= t; i++){
		solve();
	}
	return 0;
}
```
