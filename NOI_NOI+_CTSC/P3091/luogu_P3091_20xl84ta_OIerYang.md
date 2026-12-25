神秘三角函数做法。

对于半径为 $R$ 的圆 $O$ 外的一点 $P(x，y)$，设 $A$ 和 $B$ 为 $P$ 在圆上的两切点，则有 $OA \perp PA$（后续只讨论 A，B 同理）。

设切线 $PA$ 与连线 $OP$ 夹角为 $\alpha$，则满足：$\cos(\alpha) = \frac{R}{d} \implies \alpha = \arccos\left(\frac{R}{d}\right)$

设 $OP$ 的极角（与 $x$ 轴正半轴的夹角）为 $\theta = \text{atan2}(y, x)$。
那么，两个切点在圆周上的极角分别为 $\theta - \alpha$ 和 $\theta + \alpha$。这两个极角在圆周上确定了一个闭区间 $[\theta - \alpha, \theta + \alpha]$。这个区间就是点 $P$ 投射在圆上的“视线覆盖区间”。

然后通过不严谨的证明和大胆的猜测我们知道，若两点可以不被圆之间遮挡，当且仅当两点的“视线覆盖区间”有交集。即：$[L_A, R_A] \cap [L_B, R_B] \neq \emptyset$

然后做一下区间二分查询即可。

Notice : 对于两个区间 $[0.1,0.5]$ 和 $[6.0,6.5]$，我们发现他们画起来是有交集的，但在计算时会缺漏，所以我们要对这些区间增加上 $[L_i+2\pi, R_i+2\pi]$。

Code：

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const double PI = acos(-1.0), eps = 1e-18;
const int N = 1e5 + 10;
int n, cnt;
double R;
struct node{
	double l, r;
	bool operator < (const node &o) const {
		return l < o.l;
	}
}a[N];
int main() {
    scanf("%d %lf", &n, &R);
    for(int i = 1; i <= n; i++){
    		double x, y;
    		scanf("%lf %lf", &x, &y);
    		double d = sqrt(x * x + y * y);
    		double alp = acos(R / d), xita = atan2(y, x);
    		double l = xita - alp, r = xita + alp;
    		while(l < 0) l += 2 * PI, r += 2 * PI;
    		while(l >= 2 * PI) l -= 2 * PI, r -= 2 * PI;
    		a[++cnt] = {l, r};
    		a[++cnt] = {l + 2 * PI, r + 2 * PI};
    }
    sort(a + 1, a + 1 + cnt);
    ll ans = 0;
    for(int i = 1; i <= n; i++){
    		node now = {a[i].r + eps, 0};
    		int pos = upper_bound(a + 1, a + 1 + cnt, now) - a;
    		ans += (pos - i - 1);
    }
    printf("%lld\n", ans);
    return 0;
}
```

~~彩蛋~~ 其实是有严谨证明 [here](https://www.luogu.com.cn/paste/ckwynr6l)。
