# P8380 Two Hypercubes 题解 
方法和题解一一样，但讲了一下细节，希望大家能懂。
## 题意

$T$ 次询问，每次给定 $A,B,C$，求：

$$
\Big(\sum_{x=1}^A\sum_{y=1}^B\sum_{z=1}^C[y^x=x^z]\Big)\bmod (10^9+7)
$$

## 题解

设 $x = p^a, y = p^b$ ，我们枚举 $a,b$ 算有多少种 $p$ 合法，避免算重我们事先只考虑 $gcd(a,b) = 1$ 的 $(a,b)$。

则

$$
\begin{aligned}
&p^{bp^a} = p^{az}\\
&bp^a = az\\
&p^a = \frac a b z\\
\because &\gcd(a,b) = 1\\
\therefore &z|b 
\end{aligned}
$$

我们设 $z' = \frac z b, p^a = az',a|p^a$。

我们将 $a$ 质因数分解变成 $a= p_1^{q_1}p_2^{q_2}\cdots p_n^{q_n}$。

设 $f(a) = p_1p_2p_3\cdots p_n$。

那么 $\forall w\in Z,p^a = (wf(a))^a, p = wf(a)$  只要不超过 $A,B,C$ 限制都合法。

我们可以二分 $w$。

下面就是要让每个数都在范围里面了。

$p^a\le A, p^b \le B,z\le C$。

$$
\begin{cases}
p\le \min(\sqrt[a]A,\sqrt[b]B)\\

w\le \frac p {f(a)}\le \frac {\min(\sqrt[a]A,\sqrt[b]B)}{f(a)}\\

\frac {p^a} a \le \frac C b\rightarrow \frac {(wf(a))^a} a\le \frac C b
\end{cases}
$$

以 $l= 0, r= \frac {\min(\sqrt[a]A,\sqrt[b]B)}{f(a)}$，根据 $\frac {(wf(a))^a} a\le \frac C b$ 单调性二分出 $w$。

直接 `ans += w`。

我们枚举 $a,b$ 的时候 $a=1$ 时 $f(a)$ 刚好 $=1$,  $b$ 无论等于多少都有一种 $p = 1, x= 1, y = 1$ 的情况，我们需要特判掉。

这样我们还需要加上 $(1,1,1),(1,1,2),\cdots,(1,1,C)$ 的 $C$ 组贡献。

### 温馨提示

本题极度卡时限，$\forall x,y\in[1,64]$ 需要预处理：

$\sqrt[x]{10^{18}},f(x),\gcd(x,y)$。

对于已知 $A,B$ 预处理 $\sqrt[x]A,\sqrt[x]B$。

开根使用二分答案，对 $\sqrt[x]A,\sqrt[x]B$ 求解时二分答案上界设成 $\sqrt[x]{10^{18}}$。
## 代码

```
#include<bits/stdc++.h>
#define ll long long 
using namespace std;
const int N = 60, mod = 1e9 + 7;
const ll inf = 1e18; 
int t;
ll A, B, C;
ll l, r, mid, sj[N + 10], sja[N + 10], sjb[N + 10], f[N + 10], ans;
int d[N + 10][N + 10];
int gcd(int x, int y){
	return (y == 0 ? x : gcd(y, x % y));
}
ll read(){
	ll ans = 0;
	char c = getchar();
	while(c < '0' || c > '9'){
		c = getchar();
	}
	while(c >= '0' && c <= '9'){
		ans = ans * 10 + c - '0';
		c = getchar();
	}
	return ans;
}
ll mpow(ll x, ll k){
	ll ans = 1;
	while(k){
		if(k & 1){
			if(ans > inf / x) return inf + 10;
			ans *= x; 
			if(k == 1) break;
		}
		if(x > inf / x) return inf + 10;
		x = x * x; k >>= 1;
	} 
	return ans;
}
ll calc1(ll x, ll lim){
	l = 1, r = sj[x];
	while(l < r){
		mid = (l + r + 1) >> 1; 
		if(mpow(mid, x) <= lim) l = mid;
		else r = mid - 1;
	}
	return l;
}
ll calc2(ll x){
	ll ans = 1;
	for(ll i = 2; i <= x; ++i){
		if(x % i == 0){
			while(x % i == 0) x /= i;
			ans = ans * i;
		}
	}
	return ans;
}
void pre(){
	for(int i = 1; i <= N; ++i){
		sj[i] = inf;
		sj[i] = calc1(i, inf);
		f[i] = calc2(i);
		for(int j = 1; j <= N; ++j){
			d[i][j] = (gcd(i, j) == 1);		
		}
	}
}
void op(){
	ans = C % mod;
	for(int i = 1; i <= N; ++i) sja[i] = calc1(i, A), sjb[i] = calc1(i, B);
	for(int i = 1; i <= N; ++i){
		for(int j = 1; j <= N; ++j){
			if(!d[i][j]) continue;
			l = 0, r = min(sja[i], sjb[j]) / f[i];
			while(l < r){
				mid = (l + r + 1) >> 1;
				if(mpow(mid * f[i], i) / i <= C / j) l = mid;
				else r = mid - 1;
			} 
			ans = (ans + l) % mod;
			if(f[i] == 1 && j / i <= C) ans = (ans - 1 + mod) % mod;
		} 
	}
}
int main(){
	pre(); 
	t = read();
	while(t--){
		A = read();
		B = read();
		C = read();
		op();
		cout<<ans<<'\n';
	}
	
}
```
