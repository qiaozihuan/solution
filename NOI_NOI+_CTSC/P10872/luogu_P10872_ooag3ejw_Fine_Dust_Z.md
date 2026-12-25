### 思路

看到题的思路：神秘分讨。

我们 $a$ 序列的构造是 $111 \dots 0$ 或 $111\dots1$ 的形式。

第二个序列构造为：

当 $n$ 为偶数，序列为 $1010\dots1010$ 如果 $1$ 的数量多了就进行多次修改：第一次将所有第偶数个 $1$ 变为 $0$，第二次将所有奇数 $1$ 变为 $0$。

反之，我们忽略最后一个 $0$ 进行多次修改：第一次将所有第奇数个 $0$ 变为 $1$，第二次将所有偶数个 $0$ 变为 $1$。

当 $n$ 为奇数，序列为 $01010\dots1010$ 如果 $1$ 的数量多了就进行多次修改：第一次将所有第偶数个 $1$ 变为 $0$，第二次将所有奇数 $1$ 变为 $0$。

反之，我们忽略最后一个 $0$ 进行多次修改：第一次将所有第奇数个 $0$ 变为 $1$，第二次将所有偶数个 $0$ 变为 $1$。

但是他似乎并没有使 $b$ 序列的 $1$ 分配的很均匀。

这很糟糕，但是我想到了让 $b$ 序列的 $1$ 均匀分布。

事后想到如果让他均匀分布那么平均 $\frac{l}{n}$ 个位置就会有一个 $1$，也就是说前 $i$ 个位置将会有 $\lfloor \frac{i \times l}{n} \rfloor$ 个 $1$，也就是说在对于存在 $i$ 使 $\lfloor \frac{i \times l}{n} \rfloor - \lfloor \frac{(i-1) \times l}{n} \rfloor = 1$ 也就是说在前 $i$ 个位置的 $1$ 比前 $i-1$ 个位置的 $1$ 数量多 $1$，换句话来说 $i$ 这个位置应该是 $1$。

鸽笼原理有人说过了，所以就不细讲了。

有了以上思路就可以写代码了。

:::success[code]
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

template<typename T>static inline void read(T&x) {
    x = 0;
    char c;
    int sgin = 1;
    do {
        c = getchar();
        if (c == '-')sgin = -1;
    } while (!isdigit(c));
    do {
        x = (x << 3) + (x << 1) + (c & 15);
        c = getchar();
    } while (isdigit(c));
    x *= sgin;
}

static inline void write(int x) {
    static int sta[40];
    int top = 0;
    do {
        sta[top++] = x % 10;
        x /= 10;
    } while (x);
    while (top) putchar('0' + sta[--top]);
    putchar('\n');
}

int n,a,b;

signed main(){
	read(n);read(a);read(b);
	
	write(((a*b+n-1)/n));
	
	for(int i=1;i<=a;i++)putchar('1');
	for(int i=a+1;i<=n;i++)putchar('0');
	putchar('\n');
	
	for(int i=1;i<=n;i++)putchar((char)(((i*b)/n)-(((i-1)*b)/n)+48));
	
	return 0;
}
```
:::
