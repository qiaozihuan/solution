**注：本篇文章思路参考 [\_\_JR\_飘摇\_\_](https://www.luogu.com.cn/user/49719) 大佬，对其思路进行了较详细的讲解及加入了作者的个人理解，巨佬勿喷。**

数学好题。

可以看出所谓的 $Fight$ 值即为二进制站队状态的十进制数值。

我们发现，巨佬们所在行 $p_i$ 的取值固定为 $0$，其余位则只受到 $a$ 和 $b$ 的限制。所以可以得到一个很神的想法——把巨佬们的所在行全部去掉，组成的新数同样符合大小排列！

举个例子，当巨佬站队状态为 $(10010)_2$、蒟蒻站位状态最大值为 $(01001)_2$ 时，我们可以将其的第 $5$ 位和第 $2$ 位压缩掉，变为 $(101)_2$；那么在此限制下第 $2$ 大的站位方式就是 $(101)_2 - 1 = (100)_2$，补回压缩掉的 $0$ 即为 $(01000)_2$。

这样，只要我们得出了蒟蒻压缩后最大的战力值 $b'$，第 $k$ 大的压缩战力值就是 $b' - k$，填充上压缩掉的 $0$ 即为每次询问的答案。

那么，问题就转变为了求在巨佬的站位限制下蒟蒻的最大战力值 $mf$，这里先将巨佬战力值记为 $f$。

首先由题目可以得到蒟蒻战力值是小于巨佬战力值的，所以先令 $mf \leftarrow \min(b, f - 1)$，再来考虑站位的限制。

贪心地想，我们要使得对于所有站了巨佬的行（也即 $f$ 在二进制表示下值为 $1$ 的位），蒟蒻都不能站（即 $mf$ 对应位为 $0$）；而一旦有一位上的 $1$ 被设为了 $0$，$mf$ 后面的所有位都可以取成 $1$ 来保证 $mf$ 的最大，而后再把后面有巨佬的位设为 $0$ 即可。

还是一个例子，当 $f = (101001)_2$，$mf = (011000)_2$ 时，显然 $mf$ 的第 $4$ 位应变为 $0$，即 $mf \leftarrow (010000)_2$。但明显这是不优的，所以因当将 $mf$ 的第 $1$ 至 $3$ 位全设为 $1$ 变为 $(010111)_2$，最后将限制位处理后得到 $(010110)_2$，可以发现这就是 $mf$ 能取到的最大值。

思路讲完了，接下来考虑如何实现。

首先是如何删除一个数的二进制表示中的特定位。假设删除数 $a$ 从右往左数的第 $i + 1$ 位，容易想到先算出 $\mathord{\sim} 2 ^ i \mathbin{\&} \mathord{\sim} 2 ^ i - 1 \mathbin{\&} a$（其中 $\mathord{\sim}$ 表示二进制按位取反，优先级高于 $\mathbin{\&}$ 低于四则运算及次幂）把 $a$ 的前 $i + 1$ 位设为 $0$，将其右移一位后按位异或上 $a \mathbin{\&} 2 ^ i - 1$ 补回前 $i$ 位即是答案。

其次是如何在一个数二进制表示的特定位中插入 $0$。假设在 $a$ 的第 $i$ 位（和第 $i + 1$ 位之间）插入 $0$，那么与上面的做法差不多，先得到 $a \mathbin{\&} \mathord{\sim} 2 ^ i - 1$，即把前 $i$ 位都填上 $0$，而后将其左移一位后按位异或上 $a \mathbin{\&} 2 ^ i - 1$ 补回前 $i$ 位即是答案。

最后是贪心取 $mf$ 的过程。先从高到低地枚举每一位，若 $mf$ （即 $\min(b, f - 1)$）和 $f$ 的相应位都为 $1$，则将 $mf$ 的这一位设为 $0$ 并将其前面的所有位都设为 $1$（若当前是第 $i + 1$ 位，则令 $mf \leftarrow (mf \mathbin{\&} \mathord{\sim} 2 ^ i) \mathbin{|} 2 ^ i - 1$）。而后再逐位遍历把不符合站位条件的设为 $0$ 即可。

叽里咕噜说了一大堆，下面上代码（注意其中变量名可能不太一样）：

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int mod = 20031102;
int n, m, bo, a, b, now, k, p[70] = {1};
void read(int &x){
    x = 0;
    char ch = getchar_unlocked();
    while (ch < '0' || ch > '9')ch = getchar_unlocked();
    while (ch >= '0' && ch <= '9')
        x = (x << 3) + (x << 1) + (ch ^ 48), ch = getchar_unlocked();
}
void del(int &x, int y){//删去 x 的第 y + 1 位
	int ao = p[y] - 1, az = ~ p[y] & ~ ao;
	x = (x & az) >> 1 ^ (x & ao);
}
void insert(int &x, int y){//在 x 的第 y 位(与第 y + 1 位之间)插入 0
	int ao = p[y] - 1;
	x = (x & ~ ao) << 1 ^ (x & ao);
}
signed main(){
	read(n), read(m);
    for (int i = 1; i <= n; i ++)p[i] = p[i - 1] * 2;
	for (int i = 0; i < n; i ++)
		read(a), bo |= a << i;//巨佬(big_old)的战力值
	while (m --){
		read(a), read(b), read(k), b = min(b, bo - 1);
        if (a >= bo){cout << "POOR AFO!\n";continue;}
		for (int i = n; i >= 1; i --)//贪心取最值
			if ((b & p[i - 1]) && (bo & p[i - 1]))
                {b = (b & ~ p[i - 1]) | p[i - 1] - 1;break;}
		for (int i = n; i >= 1; i --)
			if (bo & p[i - 1])b = b & ~ p[i - 1];
		for (int i = n; i >= 1; i --)//压缩
			if (bo & p[i - 1])del(b, i - 1);
		now = b - k + 1;//理论第 k 大值
		if (now < 0){cout << "POOR AFO!\n";continue;}//不够 k 个
		for (int i = 1; i <= n; i ++)//还原成原数
			if (bo & p[i - 1])insert(now, i - 1);
		if (now < a)cout << "POOR AFO!\n";
		else cout << now % mod << '\n';
	}
	return 0;
}
```

管理大大辛苦了。
