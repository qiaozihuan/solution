感觉是目前题解区最详细的。

## Solution

一个比较显然的做法是 01-Trie 上插数，然后暴力跳 $\log V$ 次找异或和小的配对。但是时间和空间复杂度都是 $O(n\log V)$，炸飞了。

看到这种二进制比大小可以直接开始考虑最高位，记 $m$ 最高位是第 $k$ 位。

- 若 $x\oplus y$ 的最高位严格低于 $k$，那么显然可以配对。
- 若 $x\oplus y$ 的最高位等于 $k$，那么需要多判一下是否满足 $x\oplus y < m$。
- 若 $x\oplus y$ 的最高位严格高于 $k$，不可能配对。

考虑如何刻画这个异或后的最高位，发现上面第一个条件相当于 $\lfloor \frac{x}{2^k}\rfloor=\lfloor \frac{y}{2^k}\rfloor$，所以可以开一个下标为 $\lfloor \frac{a_i}{2^k}\rfloor$ 的桶 $mp$。

每次配对成功后需要把桶清空，因为配对区间被限定在后面的元素了。

第二个条件相当于 $\lfloor \frac{x}{2^k}\rfloor=\lfloor \frac{y}{2^k}\rfloor\oplus 1$。因为两个 $\lfloor \frac{a_i}{2^k}\rfloor$ 相同的值会直接配对，所以桶里面一个下标只会对应一个元素。直接判断 $mp_{\lfloor \frac{a_i}{2^k}\rfloor\oplus 1}\oplus a_i<m$ 是否成立即可。

每个点只会进一次桶出一次桶，时间复杂度 $O(n)$，空间复杂度 $O(V)$。事实上桶只有 $O(n)$ 个值会用到。

关于卡常，需要开快读，然后不用开 `long long`。

## Code

```cpp
// Code By CommandSR (uid 844860)
#include <bits/stdc++.h>
#define F(i,a,b) for (int i=(a);i<=(b);++i)
#define D(i,a,b) for (int i=(a);i>=(b);--i)
using namespace std;
void rd(int &x) {x=0;bool f=0;char ch=getchar();while(ch<'0'||ch>'9'){if(ch=='-')f=1;ch=getchar();}while(ch>='0'&&ch<='9')x=(x<<1)+(x<<3)+(ch^48),ch=getchar();if(f)x=~x+1;}
// Main Code ↓
int mp[100000005], n, m, a[5000005];
signed main() {
	rd(n), rd(m);
	int y = __lg(m), l = 1;
	F(i, 1, n) {
		rd(a[i]);
		if (mp[a[i]>>y] || (mp[(a[i]>>y)^1] && (a[mp[(a[i]>>y)^1]]^a[i]) < m)) {
			while (l < i) mp[a[l]>>y] = 0, ++l;
			putchar('Y');
		} else mp[a[i]>>y] = i, putchar('N');
	}
	return 0;
}
```
