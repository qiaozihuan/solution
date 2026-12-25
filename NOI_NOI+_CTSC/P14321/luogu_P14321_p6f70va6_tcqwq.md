神秘找规律题。

首先，两种操作可以在 $\operatorname{mod}\,2$ 意义下考虑。

所以只需要枚举奇偶性。算出所有情况的和，然后乘上 $\lfloor \frac{n}{2} \rfloor ! \lceil \frac{n}{2} \rceil ! $ 即可。

对于一个 $01$ 串最少需要的次数，可以贪心解决。

时间复杂度 $O(n2^n)$。

::::info[Code]
```cpp
cin>>n;
long double ans = 0;
int num[114];
for(int i = 0;i < (1 << n);i++){
    int cnt = 0;
    for(int j = 0;j < n;j++) cnt += (num[j] = ((i >> j) & 1));
    if(cnt != n / 2 + 1) continue;
    int lst = -1;
    for(int j = 0;j < n - 1;j++){
        if(n % 4 == 1 && num[j] == 0) ans++,num[j] ^= 1,num[j + 1] ^= 1;
        if(n % 4 == 3 && num[j] == 1) ans++,num[j] ^= 1,num[j + 1] ^= 1;
    }
}
long double tmp = 1;
for(int i = 1;i <= n / 2;i++) tmp *= i;
cout<<fixed<<setprecision(0)<<ans * tmp * tmp * ((n / 2) + 1)<<endl;
```
::::

然后就可以打表了。

注意到 $240 = 2 \times 5! = 2 \times 120$，$1451520 = 4 \times 9! = 4 \times 362880$。

所以不妨将答案和 $n!$ 相除。见下表。

| $n=$ | $n!=$ | $ans_n=$ | $\frac{ans_n}{n!}=$|
|:-:|:-:|:-:|:-:|
|$1$|$1$|$0$|$0$|
|$3$|$6$|$8$|$\frac{4}{3}=\frac{2^2}{3}$|
|$5$|$120$|$240$|$2$|
|$7$|$5040$|$16128$|$\frac{16}{5}=\frac{4^2}{5}$|
|$9$|$362880$|$1451520$|$4$|
|$11$|$39916800$|$205286400$|$\frac{36}{7}=\frac{6^2}{7}$|
|$13$|$6227020800$|$37362124800$|$6$|
|$15$|$1307674368000$|$9299017728000$|$\frac{64}{9}=\frac{8^2}{9}$|
|$17$|$355687428096000$|$2845499424768000$|$8$|

不难发现，拆开 $n \equiv 1\ (\operatorname{mod} 4)$ 和 $n \equiv 3\ (\operatorname{mod} 4)$ 的情况，这个比值很有规律。

所以可以得到如下结论。

$$
\begin{cases}
\lfloor \frac{n}{2} \rfloor \cdot n! &  n \equiv 1\  (\operatorname{mod}\,4)\\
\lceil \frac{n}{2} \rceil^2 \cdot \lceil \frac{n}{2} +1\rceil ^{-1} \cdot n! &  n \equiv 3\  (\operatorname{mod}\,4) \\
\end{cases}
$$

预处理阶乘和逆元即可通过本题。

时间复杂度 $O(N+T)$。这里实现比较劣，写的是 $O(N+T \log P)$，也可以过。

::::info[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define N 10000009
int n,T,mod,fac[N];
int fpow(int x,int y){
	int ans = 1;
	while(y){
		if(y & 1) (ans *= x) %= mod;
		(x *= x) %= mod; y >>= 1;
	}
	return ans;
}
signed main(){
	cin.tie(0); cout.tie(0);
	ios::sync_with_stdio(0);
	cin>>T>>mod;
	fac[0] = 1;
	for(int i = 1;i <= 10000000;i++) fac[i] = fac[i - 1] * i % mod;
	while(T--){
		int n;
		cin>>n;
		if(n % 4 == 1) cout<<n / 2 * fac[n] % mod<<endl;
		else cout<<(n / 2 + 1) * (n / 2 + 1) % mod * fac[n] % mod * fpow(n / 2 + 2,mod - 2) % mod<<endl;
	}
}
```
::::
