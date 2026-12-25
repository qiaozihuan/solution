数学黑题，困难啊。

- 26.3.8 Upd:发现了一处笔误
## 题解
下文 $F_i$ 与题中定义相同。$f_i$ 表示满足 $f_0=0,f_1=1,f_i=f_{i-1}+f_{i-2} \;(i\ge 2)$ 的数列，也就是斐波那契数列。

观察可得 $F_p=af_{p-1}+bf_{p}\;(p\ge 1)$，$a=0 \;or \;b=0$ 判掉，题目要求的就是最小的 $p\ge 2$ 满足 $af_{p-1}\equiv -b f_p \pmod m$，令$b=-b$，条件即为
$$af_{p-1} \equiv bf_p\pmod m$$

这里先插叙两个小性质，这题下面会用到：
- 斐波那契数列性质 1：$f_i$ 在 $\pmod m$ 意义下循环节长度为 $O(m)$。这个的证明比较复杂，但结论很典。
- 斐波那契数列性质 2：对于任意 $p$，都有 $f_p \perp f_{p-1}$。

  :::info[简单证明]
  由于 $f_p=f_{p-1}+f_{p-2}$ 即 $f_{p}-f_{p-1}=f_{p-2}$，所以
  $$\gcd(f_p,f_{p-1})=\gcd(f_p-f_{p-1},f_{p-1})=\gcd(f_{p-2},f_{p-1})$$
  这样一直递归下去就是初始情况显然 $\gcd$ 等于 $1$，所以斐波那契相邻两项互质。
  :::

现在的思路：每次询问都查表，也就是说对于上面那个式子我们想把 $a,b$ 这些和询问有关联的放到一边，其余的放到另一边，只可惜由于和模数 $m$ 并不互质，他没有逆元所以没办法直接除过去。

于是我们想手动操作一下让他们互质。我们知道这样一个常识的同余性质：

> 对于 $a\equiv b\pmod m$，如果有整数 $d$ 满足 $d|a,b,m$，则 $\frac ad\equiv \frac bd \pmod{ \frac{m}{d}}$ 也一定成立。
>
> 证明的话很简单，可以把第一个式子化成二元一次方程（等式）然后在两边同除。

设 $d=\gcd(a,b,m)$，令 $a'=\frac ad,b'=\frac bd,m'=\frac md$，则条件转化为：

$$a'f_{p-1}\equiv b'f_{p} \pmod {m'}$$

可是此时 $m'$ 还不一定和 $b'$ 互质，还是不能直接除 $b'$。考虑设 $d'=\gcd(b',m')$，那这样同余式可以直接除 $d'$ 吗？看起来不行，但是如果我们把同余式写成二元一次不定方程，即 $b'f_p+m'x=a'f_{p-1}$（$f_p,x$ 是未知数），那么根据裴蜀定理，该方程有解当且仅当 $d'|(a'f_{p-1})$。进一步地，显然 $\gcd(a,d')=1$ （不等于 $1$ 就说明没约干净，矛盾），所以得出 $d'|f_{p-1}$。

因此，可以同除 $d'$，得

$$a'\frac{f_{p-1}}{d'}\equiv b''f_p \pmod {m''}$$

其中 $b''=\frac {b'}{d'}$，$m''$ 同理。此时可以将 $b''$ 除过去，得到

$$a'b''^{-1}_{mod \;m''} \frac{f_{p-1}} {d'}\equiv f_p \pmod {m''}$$

此时我们想要把 $\frac{f_{p-1}} d$ 除过去，那他和模数互质吗？

令 $g=\gcd(m'',\frac{f_{p-1}}d)$，和上面一样把他写成二元一次不定方程一样，得出 $g|f_p$，因此 $g|f_{p-1},f_p$，又因为 $f_{p-1}\perp f_p$，所以 $g=1$。那我们直接把他除过去

$$a'b''^{-1}_{(m'')} \equiv f_p\times (\frac{f_{p-1}} {d'})^{-1}_{m''} \pmod {m''}$$

由于我们是遇到询问后查表，观察右边的式子，他包含 $p,d=\gcd(a,b,m),m''=\frac {m'}{d'}=\frac{m}{dd'}$，也就是和 $p,d,d'$ 有关，但是如果我们都枚举然后把信息插入到 map 里的话复杂度就炸了，考虑如何优化。

其实也不难（吗，其实挺难想到），我们看其中有什么性质，注意到 $m''\perp \frac{f_{p-1}}{d'}$ 即 $\frac{m/d}{d'}\perp \frac{f_{p-1}}{d'}$，他们两个肯定都是整数（上文证明过），因此 $d'=\gcd(\frac{m}{d},f_{p-1})$！大胜利，$d'$ 不用枚举了，又因为 $d=\gcd(a,b,m)$ 所以 $d$ 是 $m$ 的因数，因此我们先枚举 $d$，然后枚举 $p$ 直到 $f$ 在模 $\frac md$*（flag1） 下遇到了循环，循环节长度为 $O(\frac md)$，所以上述枚举的复杂度是 $\sum_{d|m} \frac md=\sigma (m)$，$\sigma(m)$ 是约数和，大约是 $O(m\log\log m)$ 量级，由于中途还要求逆元、gcd之类的需要 $\log$ 复杂度，因此总复杂度为 $O((m\log\log m+n)\log m)$。

对于flag1：一个个更自然的做法，由于最后的式子是模 $m''$，所以循环节长度枚举到 $m''$ 就可以，但是 $d'$ 不好枚举，只能通过 $\gcd(\frac md)$ 求出来，而由于 $\frac md$ 是 $m''$ 的倍数，因此在模 $\frac md$ 的意义下计算 $f_i$，也就是循环节枚举到 $O(\frac md)$，只可能会重复而不会遗漏或错算。

如果笔者思路有漏洞或者有笔误，或者有任何疑问，欢迎私信我！😊 希望对大家有帮助！！

另：感谢 Alex_wei 老师的题解和思路！本文思路大致和他一样

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define int long long
#define pii pair<int,int>
#define fr first
#define sc second
#define mkp make_pair
#define gtc getchar
#define ptc putchar
#define dbug puts("owo");
#define lsrt rt<<1
#define rsrt rt<<1|1
#define root 1,1,n
ll read(){
	ll x=0,f=1;char ch=gtc();
	while(ch<48||ch>57) {if(ch=='-') f=-1; ch=gtc();}
	while(ch>=48&&ch<=57) x=x*10+ch-48,ch=gtc();
	return x*f;
}
void write(ll x){
	if(x<0) x=-x,ptc('-');
	if(x>9) write(x/10);
	ptc(x%10+'0');
}
inline void printsp(ll x){write(x),ptc(' ');}
inline void println(ll x){write(x),ptc('\n');}
const int maxn=1e5+5,inf=1e18,mod=998244353;
int n,m,f[maxn*10];
map<pair<pii,int>,int> mp;

int exgcd(int a,int b,int &x,int &y){
	if(b==0){
		x=1,y=0;
		return a;
	}
	int g=exgcd(b,a%b,y,x);
	y-=(a/b)*x;
	return g;
} 

int inv(int a,int m){
	//x*a+y*m=1
	int x,y;
	exgcd(a,m,x,y);
	return (x%m+m)%m;
}
signed main(){
	n=read(),m=read();
	for(int d=1;d<m;d++){
		if(m%d!=0) continue;
		f[0]=0,f[1]=1;
		for(int p=2;;p++){
			f[p]=(f[p-1]+f[p-2])%(m/d);
			if(f[p-1]==0&&f[p]==1) break;
			int dd=__gcd(f[p-1],m/d),mm=m/d/dd;
			int val=f[p]*inv(f[p-1]/dd,mm)%mm; 
			pair<pii,int> x=mkp(mkp(d,dd),val);
			if(!mp.count(x)) mp[x]=p; 
		}
	}
	for(int i=1;i<=n;i++){
		int a=read(),b=read();
		if(!a){
			puts("0");
			continue;
		}
		if(!b){
			puts("1");
			continue;
		}
		b=(m-b)%m; 
		int d=__gcd(__gcd(b,m),a);
		a=a/d,b=b/d;
		int m0=m/d; 
		int dd=__gcd(b,m0),now=a*inv(b/dd,m0/dd)%(m0/dd);
		pair<pii,int> fi=mkp(mkp(d,dd),now); 
		if(mp.count(fi)) println(mp[fi]);
		else puts("-1");
	}
	return 0;
} 
```
