提供一个 $\Theta(n\log n)$ 的方法。

**题意如下**：

给定排列 $T,P(1),P(2),P(3)$，计算满足以下条件的数对 $(a,b)$ 的数量：

1. 在 $T$ 中，$a$ 在 $b$ 前面；

2. $\forall 1\le j\le 3$，要么 $a$ 在所有的 $P(j)$ 中都在 $b$ 前面，要么 $b$ 在所有的 $P(j)$ 中都在 $a$ 前面。

---

本题的关键是：**排列 $T$ 长什么样对答案没有影响**。这是因为如果数对 $(a,b)$ 满足条件 2，那么 $(b,a)$ 也满足条件 2。并且 $(a,b)$ 和 $(b,a)$ 中恰有一者满足条件 1，故 $(a,b),(b,a)$ 恰有一者满足题意。因此，答案等于满足条件 2 的数对 $(a,b)$ 的数量的一半。

那么我们只需计算有多少个数对 $(a,b)$ 满足 $\forall 1\le j\le 3$，$a$ 在所有 $P(j)$ 中排在 $b$ 前面即可。这是三维偏序，可以利用[此处的方法](https://www.cnblogs.com/YunQianQwQ/p/16364951.html)做到 $\Theta(n\log n)$ 求解。

代码如下：


```cpp
#include <cstdio>
#define ll long long
#define lowbit(x) ((x) & (-(x)))
const int Mx = 5e5 + 5;

int Tr[Mx], n;
void Add(int x){ while(x <= n) ++Tr[x], x += lowbit(x);}
int Query(int x){
	int res = 0;
	while(x) res += Tr[x], x -= lowbit(x);
	return res;
}

int TP[Mx];
ll TwoPartial(int A[], int B[], int n){
	for(int i = 0; i <= n; ++i) Tr[i] = 0;
	for(int i = 1; i <= n; ++i) TP[B[i]] = A[i];
	ll res = 0;
	for(int i = 1; i <= n; ++i) res += Query(TP[i]), Add(TP[i]);
	return res;
}

ll ThreePartial(int A[], int B[], int C[], int n){
	ll res = TwoPartial(A, B, n) + TwoPartial(A, C, n) + TwoPartial(B, C, n);
	return (res - 1ll * n * (n - 1) / 2) / 2;
}

int A[Mx], B[Mx], C[Mx];
int main(){
	scanf("%d", &n);
	for(int i = 1, j; i <= n; ++i) scanf("%d", &j);
	for(int i = 1, j; i <= n; ++i) scanf("%d", &j), A[j] = i;
	for(int i = 1, j; i <= n; ++i) scanf("%d", &j), B[j] = i;
	for(int i = 1, j; i <= n; ++i) scanf("%d", &j), C[j] = i;
	printf("%lld", ThreePartial(A, B, C, n));
	return 0;
} 
```
