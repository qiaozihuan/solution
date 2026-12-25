# 思路
记 $\operatorname{sum}(S) = \sum_{i \in S}a_i$，$U$ 为全集。  
则
$$
\mathrm{ans}=n! \cdot \operatorname{sum}(U) - \sum_{S \neq \varnothing,\, S \neq U,\, \operatorname{sum}(S) < 0} (|S|-1)! \cdot (n-|S|)! \cdot \operatorname{sum}(S)
$$
证明较为复杂，这里不展开，直观地理解就是用总的和减去每一个数会被额外计算的部分。  
最后利用位运算可以将时间复杂度优化到 $O(2^n)$。
# code
```
#include<iostream>
using namespace std;
#define ll long long
#define lowbit(i) ((i) & (-i))
#define ctz __builtin_ctz // 返回二进制末尾0的个数
#define popcnt(i) __builtin_popcount(i)
int read() {
	int x=0,f=1;char ch=getchar();
	while (ch<'0'||ch>'9'){if (ch=='-') f=-1;ch=getchar();}
	while (ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}
	return x*f;
}
const int N = 20;
const int mod = 998244353;
int n;
int a[N];
ll sum[1 << N];
int ans;
int fac[N + 1];
int main() {
    n = read();
    for (int i = 0; i < n; i++) {
        a[i] = read();
    }
    for (int i = 1; i < (1 << n); i++) {
        sum[i] = sum[i - lowbit(i)] + a[ctz(i)];
    }
    fac[0] = 1;
    for (int i = 1; i <= n; i++) {
        fac[i] = (ll)fac[i - 1] * i % mod;
    }
    ans = (ll)fac[n] * sum[(1 << n) - 1] % mod;
    for (int i = 1; i + 1 < (1 << n); i++) {
        if (sum[i] >= 0) continue;
        int cnt = popcnt(i);
        ans = (ans - (ll)fac[n - cnt] * fac[cnt - 1] % mod * sum[i]) % mod;
    }
    if (ans < 0) ans += mod;
    cout << ans;
    return 0;
}
```
