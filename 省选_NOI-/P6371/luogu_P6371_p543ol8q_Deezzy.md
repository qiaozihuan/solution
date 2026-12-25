~~从[这道题](https://www.luogu.com.cn/problem/AT_arc052_d)来的，发现也没有折半搜索的题解，赶紧写一篇。~~
 
$10^{11}$ 的数据范围提示我们的复杂度在 $O(\sqrt{n})$ 左右。考虑对于一个数 $x$，设 $p = 10^5,x = ap+b$。此时发现 $a < 10^6,b < 10^5$，于是考虑预处理所有合法的小于 $10^6$ 的数。预处理所有的 $b$ 存入桶中，枚举 $a$ 并计算 $ap$。又有 $ap+b \equiv 0\pmod{X}$，所以对于一个 $a$，可以在桶中 $O(1)$ 查找所以合法的 $b$ 的数量。

注意特判两种情况：

1. $a$ 取到了上界，此时 $b$ 不一定能取到上界，但是此时未判断的数至多有 $10^5$ 个，暴力枚举即可。也可以预处理并优先计算这一部分的贡献避免暴力枚举。 
2. $a \neq 0$。此时如果不能选 $0$ 的话，$b$ 不能有前导 $0$。单独开另一个桶计算即可。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N = 12,M = 1e6+7;
int k,l,r,n,p = 1e5;
int t[N],f[M],a[M],b[M];
char s[N];
inline void add(int x)
{
	if(!f[x]) return;
	a[x%k]++;
	if(x > 9999) b[x%k]++;
}
inline void ask(int w,int lim,int &ans)
{
	if(w >= p) return;
	if(!lim) return ans += a[w],void(0);
	if(!f[lim]) return;
	ans += t[0]?a[w]:b[w];
}
inline int fun(int n)
{
	int lim = n/p,rem = n%p,ans = 0;
	for(int i = 0;i < p;i++)
		a[i] = b[i] = 0;
	for(int i = 0;i <= rem;i++)
		add(i);
	ask((k-lim*p%k)%k,lim,ans);
	for(int i = rem+1;i < p;i++)
		add(i);
	for(int i = 0;i < lim;i++)
		ask((k-i*p%k)%k,i,ans);
	return ans;
}
signed main()
{
	scanf("%lld%lld%lld%s",&k,&l,&r,s);
	n = strlen(s);
	for(int i = 0;i < n;i++)
		t[s[i]-'0'] = 1;
	for(int i = 0;i < 10;i++)
		f[i] = t[i];
	for(int i = 1;i < 100000;i++)
		for(int j = 0;j < 10;j++)
			f[(i<<3)+(i<<1)+j] = f[i]&t[j];
	printf("%lld",fun(r)-fun(l-1));
 	return 0;
}
```
