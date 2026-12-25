## P1861 星之器
> 神秘 $300B$ 题目。

发现获得的魔力与移动方式无关，只与初、末状态有关。

考虑对每一颗星星 $(x,y)$ 设一个势能函数 $f(x,y)$。

使得每移动一次，势能的减少量等于答案的增加量。（神仙思路！！！）

这种思路常用于鞅的停时问题中，可以看[@houzhiyuan的这篇博客](https://www.cnblogs.com/houzhiyuan/p/17991053)。

发现总势能是每颗星的势能的加和，每一维上的势能是独立且等价的。

于是简化为 $f(x)$ 表示某一维位于 $x$ 坐标上的星星的势能。

假设 $x_1 + 1 < x_2$，那么根据坐标变化方式我们有 $f(x_1) + f(x_2) - f(x_1+1) -f(x_2-1)=x_2-x_1-1$。

相当于两个不相邻的点 $x_1,x_2$，各移动一步产生的贡献。

移项可得 $f(x_1) - f(x_1+1) + (x_1+1)= f(x_2-1) - f(x_2) + x_2$，这时两边形式相同。

都形如 $f(x-1) - f(x) + x$，因此我们只要满足前式是个定值 $c$ 即可。

相当于 $f(x)=f(x-1)+x-c$ 说明 $x$ 每增加 $1$，$f(x)$ 就增加 $x-c$，增加量是一个一次函数，那么原函数是一个二次函数。

设 $c$ 与 $f(0)$ 均为 $0$，则有 $f(0)-f(1)+1=c=0$。

解得 $f(1)=1$，类似的递推求解，得到 $f(2)=3,f(3)=6$，简单地解出 $f(x)=\dfrac {x^2+x}{2}$。

如果~~你不想当 $0$~~，你把 $c$ 和 $f(0)$ 设为 $1$ 的话，你可以得到 $f_1(x)=\dfrac {x^2-x} {2}+1$。

最简单的形式是 $f_2(x)= \dfrac{x^2}{2}$，此时 $c=\dfrac 1 2$，$f(0)=0$。

答案就是每一维每一颗星星势能变化量 $-\sum \limits _{x,y} \Delta f(x,y)$。

代码是简单的。

:::success[AC Code]
```cpp
#include<bits/stdc++.h>
#define ll long long
#define ld long double
//#define int long long
#define ull unsigned long long
#define fo(i, a, b) for(register int i = a; i <= b; i ++)
#define fd(i, a, b) for(register int i = a; i >= b; i --)
#define fu(i, a, b) for(register int i = a; i < b; i ++)
#define fi first
#define se second
#define pii pair<int, int>
#define pb push_back

using namespace std;

const int N = 2e6 + 5;

namespace __To_the_Dim_Star__ {
//	那是 摇曳星海 不灭不休 数光年以外

	int n, m;
	ll pre;
	ll cur;
	void solve() {

		cin >> n >> m;

		int s;
		fu(i, 0, n) fu(j, 0, m) {
			cin >> s;
			pre += (i * i + j * j) * s;
		}
		pre = pre / 2;

		fu(i, 0, n) fu(j, 0, m) {
			cin >> s;
			cur += (i * i + j * j) * s;
		}
		cur = cur / 2;

		cout << pre - cur << "\n";

		return;
	}
	void main() {
		int T = 1;
//		cin >> T;
		while(T --)	solve();
		return;
	}
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);

//	__QingHyun_StarCollapse__::main();
	__To_the_Dim_Star__::main();

	return 0;
}

```
:::
