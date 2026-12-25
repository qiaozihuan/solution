大量打表题中唯一自己一步一步推导的题，不过坏处就是做的很慢。

考虑这个计算逆元的办法是否靠谱。

它表达的含义就是 $(m-\lfloor\frac{m}{a}\rfloor)\times\frac{1}{m\bmod a}\equiv\frac{1}{a}\pmod{m}$，我们考虑 $m$ 为质数时，等价于 $(ma-a\lfloor\frac{m}{a}\rfloor)\times\frac{1}{m\bmod a}\equiv1\pmod{m}$，等价于 $(m-a\lfloor\frac{m}{a}\rfloor)\times\frac{1}{m\bmod a}\equiv1\pmod{m}$ 等价于 $(m\bmod a)\times\frac{1}{m\bmod a}\equiv1\pmod{m}$，显然成立。

于是我们得知这个求逆元是对的，只是在 $p$ 为合数时可能出小问题。

我们举个例子。

取 $m=8,a=3$，我们要进一步计算 $8\bmod 3=2$ 的逆元，显然会算错，于是我们知道合数什么时候出问题。

若存在 $a$ 与 $m$ 互质，满足 $m\bmod a$ 非 $0$，且与 $m$ 不互质，则 $m$ 不满足题意。

假设存在这样的 $a$，$m$ 对 $a$ 取模后和 $m$ 最大公因数为 $k>1$。

则 $m$ 可以被表示为 $ra+c$，$r$ 和 $c$ 都是 $k$ 的倍数，我们要求 $k>1$，不妨让 $k$ 为 $m$ 最小质因子，转化成 $\frac{m}{k}=\frac{r}{k}a+\frac{c}{k}$，我们要求 $c<a$ 即可。转化成了构造题。

我们要构造 $r,a,c$，满足 $\frac{m}{k}=ra+c$，$kc<a$，$a$ 和 $m$ 互质。能构造出来就不符合题意。

我们发现 $kc<a$ 这个限制很严，于是取 $c=1$，此时为了放大 $a$，我们让 $r=1$，于是有 $a=\frac{m}{k}-1$。

我们需要满足 $k<\frac{m}{k}-1$，此时对这个条件最优秀，也就是需要满足 $k(k+1)<m$，这个是必要条件，于是当 $m=k^2$，或者 $m=k(k+1)$，并且 $k+1$ 为质数时永远是符合题意的合数，前者表示所有质数的平方，后者只有 $6$。

如果以上都不满足，此时 $a$ 显然与 $\frac{m}{k}$ 互质，考虑当 $a$ 是 $k$ 的倍数时这组构造不成立，也就是 $\frac{m}{k}-1\bmod k=0$。我们此时取 $c=2$，$a$ 取 $\frac{m}{k}-2$，我们有 $\frac{m}{k}-2\bmod k\not=0$，并且当 $k\not=2$ 时，$\frac{m}{k}$ 和此时的 $a$ 不互质，则它们存在公因子 $2$，于是 $k=2$，不满足要求的 $\frac{m}{k}-2\bmod 2\not=0$，于是它们必然互质，此时我们就是要求如果 $\frac{m}{k}-1\bmod k=0$，则此时只能限制 $2k<\frac{m}{k}-2$，也就是 $2k+1<\frac{m}{k}-1$，后者是 $k$ 的倍数，要么是 $k$，要么是 $2k$ 才能构造不出来，符合题意，前者就是 $m=k(k+1)$，要求必须是 $6$ 才取不到更小的 $k$。

后者就是 $m=k(2k+1)$，同样要求 $2k+1$ 是质数，并且这种我们发现此时这种质数 $k$ 取最小质因子以外也就是 $2k+1$ 也救不回来。

所以满足要求的要么是 $p^2$，满足 $p$ 是质数。

要么是 $6$。

要么是 $p(2p+1)$，满足 $p$ 和 $2p+1$ 都是质数。

我们发现 $p>10^7$，乘起来就会爆掉数据范围，于是只需要考虑 $p\le10^7$，枚举，统计哪些符合题意的质数，排序之后每次查询二分即可。

时间复杂度 $O(\sqrt M+T\log M)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod=1000000007;
bool vis[20000009];
int q[2000009];
int inn;
int a[10000009];
void _main(){
	int n;
	cin>>n;
	int l,r;
	l=0,r=inn;
	while(l<r){
		int mid;
		mid=l+r+1;
		mid>>=1;
		if(a[mid]<=n){
			l=mid;
		}else{
			r=mid-1;
		}
	}
	cout<<l<<endl;
}
signed main(){
	std::ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	vis[1]=1;
	for(int i=2;i<=20000000;i++){
		if(!vis[i]){
			q[++inn]=i;
		}
		for(int j=1;j<=inn&&q[j]*i<=20000000;j++){
			vis[q[j]*i]=1;
			if(i%q[j]==0){
				break;
			}
		}
	}
	inn=0; 
	for(int i=2;i<=10000000;i++){
		if(!vis[i]){
			a[++inn]=i*i;
			if(!vis[2*i+1]){
				a[++inn]=2*i*i+i;
			}
		}
	}
	a[++inn]=6;
	sort(a+1,a+1+inn);
	int t;
	cin>>t;
	while(t--){
		_main();
	}
	return 0;
}
```
