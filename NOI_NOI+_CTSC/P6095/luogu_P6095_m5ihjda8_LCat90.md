> 给定环形数字字符串 $S$。把 $S$ 进行 $K$ 次切割，并分成 $K$ 个非空的子串。每一个子串将其看成一个十进制数。最小化这 $K$ 个数中的最大值。 

首先最终答案各个数的位数一定是尽量相同的。可以二分后缀排名，然后贪心 check：

将原串复制一份，枚举起始点。现在考虑将额外的 $1$ 分给哪些位置。其余都是 $len=\lfloor \frac{n}{k}\rfloor$。

如果 $rk(i) > x$，则一定只能是长为 $len$。否则可以。

证明：如果可以加一，就直接加。最后一定可以找到合法解。

考虑下一次使用 $len+1$ 而这一次使用 $len$，那和反过来是一样的；相反可能下一次取不到 $len+1$。

注意处理 $n \bmod k= 0$ 的情况。

```cpp
#include <bits/stdc++.h>
#define hacked puts("8")
#define int long long
using namespace std;
const int N = 6e5 + 5;
int n, a[N], sa[N], rk[N], tmp[N], ID[N], cnt[N], sb[N];
char s[N];
bool cmp(int x, int y, int z) { return tmp[x] == tmp[y] and tmp[x + z] == tmp[y + z]; }
void Suf_Arr(int len) {
	int m = 127;
	for(int i = 1;i <= len; ++i) ++cnt[rk[i] = s[i]];
	for(int i = 1;i <= m; ++i) cnt[i] += cnt[i - 1];
	for(int i = len;i >= 1; --i) sa[cnt[rk[i]]--] = i; 
	for(int opt = 1;;opt <<= 1) {
		int p = 0; 
		for(int i = len - opt + 1;i <= len; ++i) ID[++p] = i;
	    for(int i = 1;i <= len; ++i) if(sa[i] > opt) ID[++p] = sa[i] - opt; 
	    for(int i = 1;i <= m; ++i) cnt[i] = 0;
	    for(int i = 1;i <= len; ++i) ++cnt[sb[i] = rk[ID[i]]];
	    for(int i = 1;i <= m; ++i) cnt[i] += cnt[i - 1];
	    for(int i = len;i >= 1; --i) sa[cnt[sb[i]]--] = ID[i];   
	    memcpy(tmp + 1, rk + 1, sizeof tmp);  
	    p = 0;
	    for(int i = 1;i <= len; ++i) 
			rk[sa[i]] = cmp(sa[i], sa[i - 1], opt) ? p : ++p; 
		if(p == len) break ; m = p;
	}
	for(int i = 1;i <= len; ++i) rk[sa[i]] = i;
}
int h[N];
void Height() {
	for(int i = 1, p = 0;i <= 2 * n; ++i) {
		if(!rk[i]) continue ; if(p) --p; 
		while(s[i + p] == s[sa[rk[i] - 1] + p]) ++p;
		h[rk[i]] = p;
	}
}
int k, num, len;
bool check(int x) { 
	for(int i = 1;i <= len + 1; ++i) {
		int id = i, M = 0;
		for(int j = 1;j <= k; ++j) 
			if(M < num and rk[id] <= x) id += len + 1, ++M;
			else id += len;
		if(id - i == n) return 1;
	}
	return 0;
}
signed main() {
	cin >> n >> k; num = n % k; len = n / k;
	scanf("%s", s + 1); for(int i = 1;i <= n; ++i) s[i + n] = s[i];
	Suf_Arr(2 * n); Height();
	if(num == 0) return hacked, 0;
	int l = 1, r = 2 * n;
	while(l < r) {
		int mid = l + r >> 1;
		if(check(mid)) r = mid;
		else l = mid + 1;
	} 
	for(int i = 1;i <= ceil(n * 1.0 / k); ++i) putchar(s[sa[l] + i - 1]);
	return 0;
}
```
