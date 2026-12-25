## [P7325 [WC2021] 斐波那契 - 洛谷](https://www.luogu.com.cn/problem/P7325)
看每个 $F$ 中分别有几个 $a,b$。

|     | 0   | 1   | 2     | 3      | 4       | 5       |
| --- | --- | --- | ----- | ------ | ------- | ------- |
| $F$ | $a$ | $b$ | $a+b$ | $a+2b$ | $2a+3b$ | $3a+5b$ |
| $a$ | $1$ | $0$ | $1$   | $1$    | $2$     | $3$     |
| $b$ | $0$ | $1$ | $1$   | $2$    | $3$     | $5$     |

可以发现 $a,b$ 类似斐波那契数列，但是 $a$ 首项不对。这个题由于可以轻松地特判掉 $p=0,p=1$ 的情况，所以可以不管，但是其他题可能特判起来比较麻烦，所以用一种通用方法。

设 $F_{-1}=b'=b-a$，然后看每个 $F$ 种分别有几个 $a,b'$。

|      | -1    | 0   | 1           | 2              | 3                | 4                 |
| ---- | ----- | --- | ----------- | -------------- | ---------------- | ----------------- |
| $F$  | $b-a$ | $a$ | $(b-a)+a=b$ | $(b-a)+2a=a+b$ | $2(b-a)+3a=a+2b$ | $3(b-a)+5a=2a+3b$ |
| $b'$ | $1$   | $0$ | $1$         | $1$            | $2$              | $3$               |
| $a$  | $0$   | $1$ | $1$         | $2$            | $3$              | $5$               |

可以发现 $b'$ 的首项也不对，但是由于它是 $-1$ 项，所以影响不大。

定义 $fib_0 = fib_1 = 1$，且对任意 $i \in \mathbb{N},\ i \ge 2$，有 $fib_i = fib_{i-2} + fib_{i-1}$。则 $F_p = fib_p \cdot a + fib_{p-1} \cdot b'$。

$$
\begin{aligned}
F_p &\equiv 0 \pmod{m}  \\
fib_p \cdot a + fib_{p-1} \cdot b' &\equiv 0 \pmod{m}  \\
fib_p \cdot a &\equiv -fib_{p-1} \cdot b' \pmod{m}
\end{aligned}
$$

令 $b'' = -b' = a - b$，则

$$
fib_p \cdot a \equiv fib_{p-1} \cdot b'' \pmod{m}
$$

对于同余方程式，一个经典的操作是把整个式子除掉 $\gcd(a,b'',m)$。

令 $d = \gcd(a, b'', m)$，则

$$
fib_p \cdot \frac{a}{d} \equiv fib_{p-1} \cdot \frac{b''}{d} \pmod{\frac{m}{d}}
$$

由于 $a,b$ 每个询问都不同，$p$ 是要求的。所以，把关于 $p$ 的部分放到方程左边，关于 $a,b$ 的部分放到方程右边。

这样把关于 $p$ 的部分预处理出来，每次通过计算关于 $a,b$ 的部分，查一下即可。

要移项的话，就要求逆元。一个数 $x$ 在模 $m$ 意义下，想要存在逆元要满足 $x \perp m$。$x$ 在模 $m$ 意义下的逆元写作 $x^{-1}_m$。

先考虑将 $\frac{b''}{d}$ 移到左边。

令 $d' = \gcd\!\left(\frac{b''}{d}, \frac{m}{d}\right)$。因为

$$
\gcd\!\left(\frac{a}{d}, \frac{b''}{d}, \frac{m}{d}\right) = 1,
$$

所以 $\frac{a}{d} \perp d'$。由裴蜀定理可知 $d' \mid fib_p$。

解释一下裴蜀定理。

把一元同余方程式 $ax \equiv b \pmod{m}$，拆成二元普通等式 $ax + my = b$，根据裴蜀定理（不全为零的 $a,b$，对于任意整数 $x,y$，有 $\gcd(a,b) \mid ax+by$），满足 $\gcd(a,m) \mid b$。

那么 $fib_p \cdot \frac{a}{d} \equiv fib_{p-1} \cdot \frac{b''}{d} \pmod{\frac{m}{d}}$ 中有 $d' \mid fib_p \cdot \frac{a}{d}$，由于 $\frac{a}{d} \perp d'$，则 $d' \mid fib_p$。

$$
\begin{aligned}
\frac{fib_p}{d'} \cdot \frac{a}{d} &\equiv fib_{p-1} \cdot \frac{b''}{dd'} \pmod{\frac{m}{dd'}} \\
\frac{fib_p}{d'} \cdot \frac{a}{d} \left(\frac{b''}{dd'}\right)^{-1}_{\frac{m}{dd'}} &\equiv fib_{p-1} \pmod{\frac{m}{dd'}}
\end{aligned}
$$

接下来移 $\frac{fib_p}{d'}$。

令 $d'' = \gcd\!\left(\frac{fib_p}{d'}, \frac{m}{dd'}\right)$。由裴蜀定理得 $d'' \mid fib_{p-1}$。又因为 $d'' \mid fib_p$ 且 $fib_{p-1} \perp fib_p$，所以 $d'' = 1$。

证明一下 $fib_{i-1} \perp fib_i$。

考虑反证法，设 $\gcd(fib_{i-1}, fib_i) = d > 1$。

因为 $fib_i = fib_{i-2} + fib_{i-1}$，而 $fib_i, fib_{i-1}$ 都是 $d$ 的倍数，要使等式成立，$fib_{i-2}$ 也一定是 $d$ 的倍数。

这样就可以归纳了，发现 $d$ 是所有 $fib$ 的因数。因为 $fib$ 中前两项是 $1$，而 $1$ 是 $d$ 的倍数与前面 $d>1$ 的定义矛盾。

所以 $d=1$，即 $fib_{i-1} \perp fib_i$。

那么由于 $d''=1$，所以一定存在逆元，直接除过去就行。

$$
\frac{a}{d} \left(\frac{b''}{dd'}\right)^{-1}_{\frac{m}{dd'}} \equiv fib_{p-1} \cdot \left(\frac{fib_p}{d'}\right)^{-1}_{\frac{m}{dd'}} \pmod{\frac{m}{dd'}}
$$

这样就整理完了。考虑下一步，怎么预处理右边这一坨。

什么是我们不知道的？有 $p,d,d'$，考虑枚举这三个数时间复杂度。

对于枚举 $p$ 的时间复杂度，一个关于斐波那契数列的性质，斐波那契数列在模 $m$ 意义下，有长度为 $\mathcal{O}(m)$ 的循环节。那么循环了肯定就不用枚举了，所以枚举 $p$ 的时间复杂度为 $\mathcal{O}(m)$，即模数。

考虑 $d$ 时间复杂度，发现 $d$ 可能是 $m$ 的任意因数，所以是 $m$ 的因数个数的，上限是 $\mathcal{O}(\sqrt{m})$。

发现枚举 $p,d$ 这两个数的时间复杂度就是 $m$ 的因数和 $\sigma(m)$，而 $\sigma(m)$ 的数量级大概是 $m\log\log m$ 的。

观察 $d'$，要求 $d' \mid fib_p$ 且 $\frac{fib_p}{d'} \perp \frac{m}{dd'}$，则 $d' = \gcd\!\left(fib_p, \frac{m}{d}\right)$。

枚举 $p,d$，求出 $d'$、模数 $\frac{m}{dd'}$ 和右边这一坨的值 $val$。开一个二维的桶 $mp_{i,j}$，其中 $i$ 表示 $d$，而 $j$ 表示 $d'$。对于这个桶中值为 $val$ 的情况，$p$ 是一个合法下标，存下来众多 $p$ 中最小的一个。

查询时给定了 $a,b$ 自然能求出 $d,d'$ 和同余方程式左边那一坨的值 $val$，然后去 $mp_{d,d'}$ 中找 $val$ 对应的最小下标。

这个桶不能硬开，我们将 $(d,d',val)$ 三元组作为桶的下标，开一个 `map` 即可。

所以总时间复杂度 $\mathcal{O}((m\log\log m+n)\log m)$，若把 `map` 的三元组哈希一下用 `umap` 存，一般数据时间复杂度 $\mathcal{O}(m\log\log m+n)$。

启示：
1. 若令斐波那契数列前两项 $f_1=a,f_2=b$，可以将 $f_0=b'=b-a$，这样求斐波那契数列每一项中 $a,b'$ 的个数一般处理起来较方便，需要特判的东西少一些；
2. 斐波那契数列相邻两项互质，即 $fib_{i-1}\perp fib_i$；
3. 斐波那契数列在模 $m$ 意义下，有长度为 $\mathcal{O}(m)$ 的循环节；
4. 简化过程中设了 $d,d'$ 两个仅与 $a,b,m$ 相关的（与查询时给定的参数和常数相关的）变量，在预处理时枚举这些变量的所有情况，即可考虑到给定询问参数的所有情况；
5. 根据方程有解时 $d,d'$ 的性质，降低时间复杂度；
6. 整理方程时，一般把关于查询时给定参数的项放到一边，把关于要求的值得项放到另一边，这样可以预处理，然后直接查表。
7. $m$ 的因数和 $\sigma(m)$ 的数量级大概是 $m\log\log m$ 的。

```cpp
#include<bits/stdc++.h>
// #include<ext/pb_ds/assoc_container.hpp>
// #include<ext/pb_ds/hash_policy.hpp>
// #include<ext/pb_ds/priority_queue.hpp>
#define umap unordered_map
#define mset multiset
#define fi first
#define se second
#define pb push_back
#define mkp make_pair
#define yes cout<<"Yes\n"
#define no cout<<"No\n"
#define all(x) (x).Begin(),(x).End()
#define tmax(a,b) (a)=max((a),(b))
#define tmin(a,b) (a)=min((a),(b))
#define dbg(x) cout<<"line "<<__LINE__<<" : "<< #x <<"="<<x<<"\n"
#define cout(x) cout<<fixed<<setprecision(x)

Using namespace std;
//using namespace __gnu_pbds;
typedef long long LL;typedef pair<LL,LL> PII;
typedef vector<LL> vi;typedef vector<PII> vp;
typedef array<LL,3> a3;typedef vector<a3> va 3;

Const LL N=1 e 6+5,Mod=1 e 17+7;
LL n,m,f[N];
umap<LL,LL>mp;

LL exgcd(LL a,LL b,LL &x,LL &y){
	If(!B){
		X=1,y=0;
		Return a;
	}
	LL d=exgcd(b,a%b,y,x);
	Y-=a/b*x;
	Return d;
}
LL inv(LL val,LL Mod){
	LL x=0,y=0;exgcd(val,Mod,x,y);
	Return (x%Mod+Mod)%Mod;
}

Signed main(){
	Ios::sync_with_stdio(0);
	Cin.Tie(0),cout.Tie(0);
	Cin>>n>>m;
	For(LL d=1;d<m;d++){
		If(m%d==0){
			F[0]=0,f[1]=1;
			For(LL i=2,dd;;i++){
				F[i]=(f[i-1]+f[i-2])%(m/d);
				If(!F[i-1]&&f[i]==1){
					Break;
				}
				Dd=__gcd(f[i],m/d);
				LL val=((d*m*m+dd*m)%Mod+f[i-1]*inv(f[i]/dd,m/d/dd)%(m/d/dd))%Mod;
				If(mp.Find(val)==mp.End()){
					Mp[val]=i;
				}else{
					Tmin(mp[val],i);
				}
//				cout<<i<<" "<<d<<" "<<dd<<" "<<((d*m*m+dd*m)%Mod+f[i-1]*inv(f[i]/dd,m/d/dd)%(m/d/dd))%Mod<<"\n";
			}
		}
	}
	For(LL i=1,a,b,d,dd,val;i<=n;i++){
		Cin>>a>>b;
		If(!A){
			Cout<<"0\n";
			Continue;
		}
		If(!B){
			Cout<<"1\n";
			Continue;
		}
		B=(a-b+m)%m;
		D=__gcd(__gcd(a,b),m),dd=__gcd(b/d,m/d);
		Val=((d*m*m+dd*m)%Mod+a/d*inv(b/d/dd,m/d/dd)%(m/d/dd))%Mod;
//		cout<<"   "<<val<<"\n";
		If(mp.Find(val)!=mp.End()){
			Cout<<mp[val]-1<<"\n";
		}else{
			Cout<<"-1\n";
		}
	}
	Return 0;
}
/*

*/
