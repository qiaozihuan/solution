想要理解原根，你需要先了解阶。

#### 定义

我们把满足 $a^x\equiv 1\pmod{m}$ 的最小正整数 $x$ 称为 $a$ 模 $m$ 的阶，记作 $\delta_m(a)$。

显然 $a\perp m$ 是 $\delta_m(a)$ 存在的充要条件，于是下面假设 $a\perp m$。

#### 性质

1. $a^0,a^1,\cdots,a^{\delta_m(a)}$ 在模 $m$ 下一定互不相同。

>**证明：**
>
>使用反证法，假设 $1\le x<y<\delta_m(a)$，且 $a^x\equiv a^y\pmod{m}$。
>
>那么 $a^{y-x}\equiv 1\pmod{m}$，而 $y-x<\delta_m(a)$，说明 $\delta_m(a)$ 不是最小循环节，矛盾。

2. $a^x\equiv 1\pmod{m}$ 当且仅当 $\delta_m(a)\mid x$。

>**证明：**
>
>感性理解：$x$ 是 $\delta_m(a)$ 的整数倍，说明 $a$ 的次方跳了整数个循环，模 $m$ 一定还是 $1$。
>
>$x$ 不是 $\delta_m(a)$ 的整数倍，说明跳到 $1$ 之后还跳了几步，且没有到达下一个 $1$。因为每个循环 $\delta_m(a)$ 都不同，所以模 $m$ 一定不是 $1$。

3. $\delta_m(a^k)=\frac{\delta_m(a)}{\gcd(\delta_m(a),k)}$。

>**证明：**
>
>考虑一个数自身相乘时，它的阶如何变化。如果我们将模 $m$ 下 $a$ 的幂次看成一个长为 $\delta_m(a)$ 的环，那么 $a$ 的幂次相当于在环上每次跳一步，$a^k$ 的幂次相当于在环上每次跳 $k$ 步。手模一下即可。

4. $\delta_m(ab)=\delta_m(a)\delta_m(b)$ 当且仅当 $\delta_m(a)\perp\delta_m(b)$。

#### 求法

显然，如果 $x$ 为 $\delta_m(a)$ 的倍数，那么必然有 $a^x\equiv 1\pmod{m}$。

因为阶都是 $\varphi(m)$ 的因数，于是考虑令 $t=\varphi(m)$，枚举 $\varphi(m)$ 的因数 $p$，用 $t$ 不断试除 $p$ 直到 $t$ 不整除 $p$ 或者 $a^{\frac{t}{p}}\not\equiv 1\pmod{m}$。

最后剩下的 $t$ 就是得到的阶。

---

有了阶的基础，现在让我们进入原根的学习。

#### 定义

若 $\delta_m(a)=\varphi(m)$，则称 $a$ 为模 $m$ 的原根。并不是所有数都有原根。

#### 性质

1. **原根判定定理**

$a$ 是 $m$ 的原根，当且仅当对任意 $\varphi(m)$ 的质因子 $p$，均有 $a^{\frac{\varphi(m)}{p}}\not\equiv 1\pmod{m}$。

>**证明：**
>
>还是用反证法。假设存在一个 $k$，使得它满足上面的条件，却不是 $m$ 的原根。
>
>于是，$k$ 的阶应满足 $\delta_m(k)<\varphi(m)$ 且 $\delta_m(k)\mid\varphi(m)$，所以存在 $\varphi(m)$ 的质因子 $p$ 满足 $\delta_m(k)\mid\frac{\varphi(m)}{p}$。
>
>而根据阶的性质 $a^{\delta_m(k)}\equiv 1\pmod{m}$，于是 $a^{\frac{\varphi(m)}{p}}\equiv a^{\delta_m(k)}\equiv 1\pmod{m}$，矛盾。

2. **原根存在定理**

$m$ 有原根当且仅当 $m=2,4,p^a,2p^a$，其中 $p$ 是奇质数。

3. **原根个数定理**

若正整数 $m$ 有原根，则原根个数为 $\varphi(\varphi(m))$。

4. **最小原根的范围**

任何有原根的数，最小原根一定不超过 $O(m^{0.25})$ 数量级。

#### 求法

根据原根判定定理和最小原根的范围，我们可以预处理每个数的最小质因子后 $O(m^{0.25}w(m)\log m)$ 求出某数的最小原根，从而求出它的所有原根。

---

上面的内容其实是在为本题的解法做铺垫。接下来我们来了解一下原根的用处。

它应用的关键是一个性质：原根的若干次幂在模 $m$ 意义下取遍了所有与 $m$ 互质的数。于是我们在考虑解与模数互质且模数存在原根的同余方程时可以用原根的若干次幂代替未知数，在求解高次剩余时非常有用。

看这道题：根据题目条件，$m$ 存在原根 $g$。因为 $x$ 与 $m$ 互质，而 $g$ 的次方刚好可以取到所有与 $m$ 互质的数，所以必然存在 $g^{X}\equiv x\pmod{m}$。同理设 $g^{Y}\equiv y\pmod{m}$。

所以式子变为 $g^{Xa}\equiv g^{Y}\pmod{m}$，所以 $Xa\equiv Y\pmod{\varphi(m)}$。根据裴蜀定理，它有解当且仅当 $\gcd(X,\varphi(m))\mid Y$，这等价于 $\gcd(X,\varphi(m))\mid\gcd(Y,\varphi(m))$。

又因为 $\delta_m(x)=\frac{\delta_m(g)}{\gcd(\delta_m(g),X)}$，所以条件又等价于 $\delta_m(y)\mid\delta_m(x)$。直接使用上面的方法求阶即可。需要使用 Pollard-Rho。

**AC code:**

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define lll __int128
int m,n,x,y,s[2000001],nu,ph;
int gcd(int x,int y){
	if(!y)return x;
	return gcd(y,x%y);
}
int pw(int a,int b,int p){
	int an=1;
	while(b){
		if(b&1)an=(lll)an*a%p;
		a=(lll)a*a%p,b>>=1;
	}
	return an;
}
bool mr(int x){//Miller-Rabin
	if(x<2)return 0;
	if(x==2||x==3)return 1;
	int t=0,k=x-1;
	while(!(k&1))k>>=1,t++;
	for(int i=1;i<=8;i++){
		int a=rand()%(x-2)+2;
		int b=pw(a,k,x);
		bool fl=0;
		if(b==1)continue;
		for(int j=0;j<t;j++){
			if(b==x-1)break;
			else b=(lll)b*b%x;
		}
		if(b!=x-1)return false;
	}
	return true;
}
int f(int x,int c,int p){
	return ((lll)x*x%p+c)%p;
}
int pr(int x){//Pollard-Rho
	int s=0,t=0,v=1,c=rand()%(x-1)+1;
	for(int li=1;;li*=2,s=t,v=1){
		for(int q=1;q<=li;q++){
			t=f(t,c,x);
			v=(lll)v*abs(t-s)%x;
			if(q%127==0){
				int d=gcd(v,x);
				if(d>1)return d;
			}
		}
		int d=gcd(v,x);
		if(d>1)return d;
	}
}
void fa(int x){//分解质因数
	if(x<2)return;
	if(mr(x)){
		s[++nu]=x;
		return;
	}
	int p=x;
	while(p>=x)p=pr(x);
	while(!(x%p))x/=p;
	fa(x),fa(p);
}
int ca(int x){//试除
	int an=ph;
	for(int i=1;i<=nu;i++){
		int no=s[i];
		while(1){
			if(an%no||pw(x,an/no,m)!=1)break;
			an/=no;
		}
	}
	return an;
}
signed main(){
	ios::sync_with_stdio(0);
	srand(time(0));
	cin>>m>>n,fa(m);
	ph=(lll)m*(s[1]-1)/s[1];
	fa(ph);
	while(n--){
		int x,y;cin>>x>>y;
		if(ca(x)%ca(y)==0)cout<<"Yes\n";
		else cout<<"No\n";
	}
	return 0;
}
```
