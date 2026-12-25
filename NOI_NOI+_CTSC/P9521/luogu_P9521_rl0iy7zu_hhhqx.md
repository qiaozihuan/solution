### [luogu - P9521 [JOISC2022] 京都观光](https://www.luogu.com.cn/problem/P9521)
**超級抽象的贪心题。**

简易题面：https://www.luogu.com.cn/problem/AT_joisc2022_b

考虑三种走法：设 $x<y<z$ 和 $l<r$。

- $(x,l)$ 到 $(z,l)$ 再到 $(z,r)$。
- $(x,l)$ 到 $(x,r)$ 再到 $(z,r)$。
- $(x,l)$ 到 $(y,l)$ 再到 $(y,r)$ 再到 $(z,r)$。

列出每一种走法的代价，一三比较 + 二三比较，可以得到不等式：$\frac{a_y - a_x}{y - x} < \frac{b_r - b_l}{r - l} < \frac{a_z - a_y}{z - y}$。

所以只有 $\frac{a_y - a_x}{y - x} < \frac{a_z - a_y}{z - y}$ 才可能用到第三种走法。对于 $b$ 也是一样的推导。

由于任意最优路径中间的三个 $x,y,z$ 都是第三种走法，上面的结论即：最优路径中斜率递增。

贪心地，我们只维护下凸壳，因为每个凸壳内部的点都可以被替代且更优。

只用维护 $a,b$ 的下凸壳，具体每次是走第一种还是第二种，就需要再推一下式子（直接列出来，然后不等式不断移项），得到：如果 $\frac{b_r - b_l}{r - l} < \frac{a_z - a_x}{z - x}$ 就第二种。

```cpp
#include <bits/stdc++.h>

using namespace std;
using LL = long long;
using ULL = unsigned long long;
using PII = pair<int, int>;

const int MAXN = 1e5 + 3;

int n, m;
int a[MAXN], b[MAXN];
int ha = 1, ta = 0, dqa[MAXN];
int hb = 1, tb = 0, dqb[MAXN];

bool check_a(int x, int y, int z){
	return LL(a[y] - a[x]) * (z - y) < LL(a[z] - a[y]) * (y - x);
}
bool check_b(int x, int y, int z){
	return LL(b[y] - b[x]) * (z - y) < LL(b[z] - b[y]) * (y - x);
}
bool check_ab(int i, int j, int x, int y){
	return LL(a[j] - a[i]) * (y - x) >= LL(b[y] - b[x]) * (j - i);
}

int main(){
	ios::sync_with_stdio(0), cin.tie(0);
	cin >> n >> m;
	for(int i = 1; i <= n; i++){
		cin >> a[i];
	}
	for(int i = 1; i <= m; i++){
		cin >> b[i];
	}
	for(int i = 1; i <= n; i++){
		while(ha < ta && !check_a(dqa[ta - 1], dqa[ta], i)) ta--;
		dqa[++ta] = i;
	}
	for(int i = 1; i <= m; i++){
		while(hb < tb && !check_b(dqb[tb - 1], dqb[tb], i)) tb--;
		dqb[++tb] = i;
	}
	LL ans = 0;
	while(ha < ta || hb < tb){
		if(ha == ta || (hb < tb && check_ab(dqa[ha], dqa[ha + 1], dqb[hb], dqb[hb + 1]))){
			ans += LL(dqb[hb + 1] - dqb[hb]) * a[dqa[ha]];
			hb++;
		}else{
			ans += LL(dqa[ha + 1] - dqa[ha]) * b[dqb[hb]];
			ha++;
		}
	}
	cout << ans;
	return 0;
}
```
参考题解：https://blog.csdn.net/cqbzlydd/article/details/130562472 & https://www.luogu.com.cn/article/ycf2xhx6
