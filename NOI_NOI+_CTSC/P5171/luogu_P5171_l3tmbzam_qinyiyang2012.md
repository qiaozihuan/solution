### 思路分析

求方程 $ax+by \leqslant c$ 的非负整数解个数。

考虑 $x$ 的范围：

- 最大值显然在 $y = 0$ 时取到，为 $\lfloor \frac{c}{a} \rfloor$
- 最小值显然为 $0$

当我们确定好 $x$ 的值后，$y$ 的范围也就求出来了。

由 $ax+by \leqslant c$，得 $by \leqslant c-ax$，结合题目要求得 $0 \leqslant y \leqslant \frac{c - ax}{b}$。所以在 $x$ 确定时，$y$ 有 $\frac{c - ax}{b} + 1$ 个可能取值。

那么式子也就出来了，即

$$\sum_{x = 0}^{\lfloor \frac{c}{a} \rfloor} \lfloor \frac{c - ax}{b} \rfloor + 1$$

把加一放在外面，变成

$$(\sum_{x = 0}^{\lfloor \frac{c}{a} \rfloor} \lfloor \frac{c - ax}{b} \rfloor) + \lfloor \frac{c}{a} \rfloor + 1$$

注意到 $-a$ 是负数，无法使用类欧，我们考虑在分子上加上 $bx$，在外面减去 $x$，这里我们默认 $b > a$，于是有

$$(\sum_{x = 0}^{\lfloor \frac{c}{a} \rfloor} \lfloor \frac{c + (b - a)x}{b} \rfloor - x) + \lfloor \frac{c}{a} \rfloor + 1$$

把 $-x$ 也提出去，得

$$(\sum_{x = 0}^{\lfloor \frac{c}{a} \rfloor} \lfloor \frac{c + (b - a)x}{b} \rfloor) - \lfloor \frac{c}{a} \rfloor \times (\lfloor \frac{c}{a} \rfloor + 1) / 2 + \lfloor \frac{c}{a} \rfloor + 1$$

前面的用类欧解决即可。

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int f(int a,int b,int c,int n){
	if(a>=c||b>=c)return a/c*n*(n+1)/2+b/c*(n+1)+f(a%c,b%c,c,n);
	int m=(a*n+b)/c;
	if(!m)return 0;
	return n*m-f(c,c-b-1,a,m-1);
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	int a,b,c;
	cin>>a>>b>>c;
	if(b<a)swap(a,b);
	cout<<f(b-a,c,b,c/a)+c/a+1-(c/a)*(c/a+1)/2;
	return 0;
}
```
