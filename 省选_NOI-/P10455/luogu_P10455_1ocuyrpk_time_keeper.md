# P10455 Genius Acm

## 贪心部分

显然，对于一个序列 $A$，其 $\text{SPD}$ 值等于前 $m$ 组首尾差。

**举例**

参考 [RainPPR](https://www.luogu.com.cn/article/uh70pgk9)。

若 $a < b < c < d$，则最大的 $\text{SPD}$ 值等于：

$$(d-a)^2+(c-b)^2=d^2-2da+a^2+c^2-2cb+b^2$$

若顺次相减：

$$(b-a)^2+(d-c)^2=b^2-2ba+a^2+d^2-2dc+c^2$$

两式整理得：

$$a^2+b^2+c^2+d^2-2(da+cb)$$
$$a^2+b^2+c^2+d^2-2(ba+dc)$$

作差得：

$$-2(da+cb)+2(ba+dc)$$
$$ = 2(ba+dc-da-cb)$$
$$=2(c-a)(d-b)$$

由 $a < b < c < d$ 易得上式 $>0$。

## 朴素做法

一个想法是从上次满足条件的右端点 $+1$ 开始，找到最长的满足条件的右端点，这样找的次数就是分的段数。

我们每次需要二分右端点，复杂度 $O(\log n)$。

计算 $\text{SPD}$ 值需要 $O(len \log len)$。

复杂度 $O(n^2 \log^2 n)$。

考虑优化。

## 朴素倍增

发现计算 $\text{SPD}$ 值类似于计算最大的 $k$ 满足：

$$\sum_{i=1}^{k}a_i \le T$$

所以可以倍增。

每次从左端点 $last_r + 1$ 开始倍增。

检验区间 $[l,r + 2^p - 1]$ 的 $\text{SPD}$ 值是否合法。

如果合法，则区间长度可以扩展。尝试 $[l,(r + 2^p - 1) + 2^{p-1}-1]$，即 $r=r+2^p-1,p=p-1$。

如果不合法，那么 $p=p+1$。

每次检验的时候排序，然后按上面的方法计算。

复杂度 $O(\log n \times n \log n) = O(n \log^2 n)$。

[提交记录](https://www.luogu.com.cn/record/177330443)

## 归并排序优化

在每次 $r = r + 2^p-1,p=p-1$ 时。

$[l,r+2^p-1]$ 是有序的，所以只需要排序 $[r + 2^p-1,(r + 2^p-1)+2^{p-1}-1]$ 即可。

然后用归并排序的方法合并有序区间。

这样复杂度变成了 $O(n \log n)$

[Jerrycyx](https://www.luogu.com.cn/article/xwxizza8)的文章里提到了 `merge` 函数，确实不知道，但是只和并区间确实好用。

## Code

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 5e5 + 10;
int a[N];
int n,m;
long long k;
int tmp[N];
int b[N];
bool check(int l,int r,int mid){
	if(r > n) return false;
	for(int i = mid;i <= r;i++) tmp[i] = a[i];
	sort(tmp + mid,tmp + r + 1);
	merge(tmp + l,tmp + mid,tmp + mid,tmp + r + 1,b + l);
	long long sum = 0;
	int cnt = 0;
	for(int L = l,R = r;L < R && ++cnt <= m;L++,R--)
		sum += 1ll * (b[L] - b[R]) * (b[L] - b[R]);
	if(sum > k) return false;
	else{
		for(int i = l;i <= r;i++) tmp[i] = b[i];
		return true;
	}
}
void solve(){
	cin >> n >> m >> k;
	for(int i = 1;i <= n;i++)
		cin >> a[i];
	int l = 1,r = 1;
	int ans = 0,base = 1;
	tmp[1] = a[1];
	while(r <= n){
		if(!base) ans++,l = r + 1,r = l;
		if(check(l,r + (1 << base) - 1,r + 1))
			r = r + (1 << base) - 1,base++;
		else base--;
	}
	cout << ans << '\n';
	for(int i = 1;i <= n;i++) tmp[i] = a[i] = 0;
	n = m = k = 0;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr),cout.tie(nullptr);
	int T;
	cin >> T;
	while(T--){
		solve();
	}
}
```

[提交记录](https://www.luogu.com.cn/record/177331589)
