Update on 2025.12.4：感谢 [liaoz123](/user/914961)。

------

对于这种数据范围巨大的背包，我们往往都可以通过贪心进行一些优化。

注意到当体积很大时，很多时候我们都会用一些性价比很高的物品去填充。这里我们设性价比最高的项为 $k$，则在幻想中，我们会先用 $\lfloor \frac{V}{v_k} \rfloor$ 个 $k$ 填满绝大部分，再用一些小的填满 $r = V \bmod v_k$。

但事实上有时候我们不能填满 $r$，而此时却有解——则我们有时是要抛弃一些 $k$ 的，但个数并不确定……

考虑做 $\bmod \ v_k$ 的同余最短路，并用走过一条边表示加入新的元素，以及超过 $v_k$ 后所必要的把原来的 $k$ 扔掉的操作。

具体地，对于在取模后为 $i$ 的基础上加上物品 $j$，我们连边 $i \to^{c_j - c_k \lfloor \frac{i + v_j}{v_k} \rfloor} (i + v_j) \bmod v_k$。

直接跑 SPFA 即可。时间复杂度为 $O(\operatorname{SPFA}(\max v_i, n \max v_i) + q)$。

------------

SPFA 被卡了，但注意到 [Alex_Wei 的题解](https://www.luogu.com.cn/blog/AlexWei/tong-yu-zui-duan-lu-de-zhuan-quan-ji-qiao) 里有更优的做法！！！

考虑回归本源：$\bmod \ m$ 意义下的完全背包。

首先我们有与 SPFA 建图相同的递推式：$\operatorname{chkmax}(dis_{(i + v_j) \bmod m}, dis_i + c'_j)$，其中 $m = v_k, c'_j = c_j - c_k \lfloor \frac{i + v_j}{v_k} \rfloor$。

考虑一个一个加入物品，此时可以转移的项在 $\bmod \ m$ 意义下形成了 $\gcd(v_j, m)$ 个**环**。

类似于 [[模拟赛 2022.11.18] 风信子](https://www.luogu.com.cn/blog/Leasier/solution-simulation-2022-11-18-hyacinth)，注意到我们只需要在每个环上转两圈就可以求出答案——要不然原图存在正环，而本题选出性价比最高的元素的体积作为模数事实上保证了这一点。

时间复杂度为 $O(n \max v_i + q)$。

代码：
```cpp
#include <stdio.h>

typedef long long ll;

int v[57], c[57];
ll dis[100007];

int gcd(int a, int b){
	return b == 0 ? a : gcd(b, a % b);
}

inline ll max(ll a, ll b){
	return a > b ? a : b;
}

int main(){
	int n, q, base = -1;
	scanf("%d %d", &n, &q);
	for (register int i = 1; i <= n; i++){
		scanf("%d %d", &v[i], &c[i]);
		if (base == -1 || (ll)c[base] * v[i] < (ll)c[i] * v[base]) base = i;
	}
	for (register int i = 1; i < v[base]; i++){
		dis[i] = 0x8000000000000000ll;
	}
	for (register int i = 1; i <= n; i++){
		if (i == base) continue;
		int d = gcd(v[i], v[base]), len = v[base] / d * 2;
		for (register int j = 0; j < d; j++){
			for (register int k = j, l = 1; l <= len; l++){
				int newv = k + v[i], nxt = newv % v[base];
				if (dis[k] != 0x8000000000000000ll) dis[nxt] = max(dis[nxt], dis[k] + c[i] - (ll)newv / v[base] * c[base]);
				k = nxt;
			}
		}
	}
	for (register int i = 1; i <= q; i++){
		ll V, rem;
		scanf("%lld", &V);
		rem = V % v[base];
		if (dis[rem] == 0x8000000000000000ll){
			printf("-1\n");
		} else {
			printf("%lld\n", V / v[base] * c[base] + dis[rem]);
		}
	}
	return 0;
}
```
