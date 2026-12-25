不用推式子的题解。

显然操作次数最少就是问最少多少次操作使得序列所有元素奇偶性相同，由于我们只关心奇偶，可以看成一个 01 序列。考虑一个 01 序列全部变成 1 的最少操作次数（$n\equiv3\pmod 4$ 时我们将奇数视作 0，偶数视作 1，否则反之），答案只需要乘上 $\left\lfloor\frac{n}{2}\right\rfloor!\left\lceil\frac{n}{2}\right\rceil!$ 即可。

容易发现，从左到右依次考虑，如果当前数不为 1 就进行操作一定不劣。然后可以 $O(n2^n)$ 了，~~不过和暴力一个分~~。这个东西想对所有排列算看起来不太好算，我们需要找到一个对于每个部分比较独立的方式去算这个操作次数。

从左到右考虑这个序列所有极长的 0 的连续段，如果长度是偶数直接答案直接加上长度除二，直到我们遇到第一个长度为奇数的连续段，手玩几个会发现此时我们会一直操作直到操作完下一个 0 的长度为奇数的连续段（显然下一个一定存在），我们称上述两个长度为奇数的连续段和他们之间的所有数构成了一个**极长段**。

下图红框标出了序列中的 3 个极长段。


![图片挂了](https://cdn.luogu.com.cn/upload/image_hosting/8hozreqa.png)

显然所有 1 中，只有极长段内的每个 1 会对答案有 1 的贡献，手玩发现无论 0 是否在极长段内，对答案的贡献都是 $\frac{1}{2}$（可以认为极长段开头的连续段的最后一个 0 和结尾的连续段的第一个 0 共同造成 1 的贡献，其余都是相邻的两个 0 一共造成 1 的贡献）。这样，我们就知道了一个序列的最小操作次数就是 0 的个数的一半加上所有极长段中 1 的个数，这些极长段显然是无交的。

显然无论序列怎么排，0 的个数都是固定的，设共有 $x$ 个 0，那么 0 对所有 01 序列的贡献就是 $A=\frac{x}{2}\binom{n}{x}$，接下来只需要考虑 1 的贡献了。我们拆贡献，考虑每个位置如果填 1，这个位置能在多少个不同的 01 序列中产生贡献，可以得到 $B=\sum_{i=1}^n \sum_{j=0}^{\min(i-1,x)} f(i-1,j)\binom{n-i}{x-j}$（如果你看不懂这个式子先往下看），其中 $f(n,m)$ 表示将 $m$ 个 0 填到 $n$ 个位置中，有奇数个长度为奇数的连续段的方案数量。然后我被这个 $f$ 怎么算卡了好久，绷不住了。显然 $m$ 是偶数的时候无解，易得 $m$ 是奇数的时候怎么放都合法，所以 $m$ 为奇数时 $f(n,m)=\binom{n}{m}$，于是这个式子就可以改写成  $\sum_{i=1}^n \sum_{j=0}^{\min(i-1,x)/2} \binom{i-1}{2j+1}\binom{n-i}{x-2j-1}$，规定不合法的组合数都是 0，于是我们可以忽略 $j$ 的上界，得到 $B=\sum_{i=1}^n \sum_{j\ge 0} \binom{i-1}{2j+1}\binom{n-i}{x-2j-1}$。然后就是推式子了。

但是推式子真是太不牛了，我们有组合意义！

再想一想这个式子是在干什么，第一维枚举的是 1 的位置，第二维枚举左边有多少个 0。我们求的 $B$ 也就是：

> 所有的有序对 $(i,T)$ 的个数，其中 $i\in\{1,\dots,n\}$，$T\subset\{1,\dots,n\}\setminus\{i\}$，$|T|=x$，并且 $|T\cap\{1,\dots,i-1\}|$ 为奇数。

现在换一种计数方法：先选一个大小为 $x+1$ 的子集 $U\subset\{1,\dots,n\}$，然后从 $U$ 中选择一个元素作为 $i$，令 $T=U\setminus\{i\}$。这样得到的 $(i,T)$ 恰好是上面那类对。于是可以把 $B$ 看成：

$$B = \sum_{U \subset \{1,2,\dots,n\},\, |U| = x + 1}
\#\{\, i \in U : |(U \setminus \{i\}) \cap \{1,2,\dots,i-1\}| \text{ 为奇数} \,\}$$

显然不同的 $U$ 后面是相同的，有 $\binom{n}{x+1}$ 种，为保证前后都是奇数个，$i$ 只有 $\left\lfloor\frac{x+1}{2}\right\rfloor$ 个是合法的，不过因为 $x$ 一定是偶数，其实就是 $\frac{x}{2}$。因此 $B=\left\lfloor\frac{x+1}{2}\right\rfloor\binom{n}{x+1}$。

答案就是 $(A+B)\left\lfloor\frac{n}{2}\right\rfloor!\left\lceil\frac{n}{2}\right\rceil!$。

::::success[code]

```cpp
#include <bits/stdc++.h>
using namespace std;

namespace z {

#define int long long
const int N = 1e7 + 5, mod = 1e9 + 7;
int fac[N], inv[N], T, p;
int C(int n, int m) {
	return fac[n] * inv[m] % p * inv[n - m] % p;
}
void main() {

    ios::sync_with_stdio(false);
    cin.tie(nullptr);cout.tie(nullptr);
	cin >> T >> p;	
	inv[0] = inv[1] = fac[0] = fac[1] = 1;
	for(int i = 2; i < N; i++) {
		fac[i] = fac[i - 1] * i % p;
		inv[i] = (p - p / i) * inv[p % i] % p;
	}
	for(int i = 1; i < N; i++) inv[i] = inv[i] * inv[i - 1] % p;
	while(T--) {
		int n; cin >> n;
		int x, y;
		if(n % 4 == 1) x = n / 2, y = n - x;
		else x = n / 2 + 1, y = n - x;
		int ans = (x + 1) / 2 * C(n, x + 1) % p;
		ans += x / 2 * C(n, x);
		ans %= p;
		cout << ans * fac[x] % p * fac[y] % p << '\n'; 
	}


}

#undef int

}


int main()
{
    z::main();
    return 0;
}
```
::::
