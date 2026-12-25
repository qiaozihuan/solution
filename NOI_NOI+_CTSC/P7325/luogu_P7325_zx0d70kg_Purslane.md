# Solution

下文用 $f_i$ 表示 Fibonacci 数列的第 $i$ 项。模意义下类 Fibonacci 数列有一个很基础的性质（尽管我不会证明）：$f_i$ 在模 $m$ 的意义下的循环节是 $O(m)$ 的。证明可以参考 [皮萨诺周期 - OI Wiki](https://oi-wiki.org/math/combinatorics/fibonacci/#%E7%9A%AE%E8%90%A8%E8%AF%BA%E5%91%A8%E6%9C%9F)。

本题中的 $F$ 可以用 $a$ 与 $b$ 的线性组合表示：$F_i = a f_{i-2} + b f_{i-1}$（我们认为 $f_0=f_1=1$）。不妨把 $b$ 变成其相反数，是我们只需要求解 $a f_p \equiv b f_{p+1} \pmod m$。

很显然，根据辗转相除的结论，我们有 $\gcd(f_p,f_{p+1}) = 1$。所以如果 $m$ 是质数，我们就可以预处理所有的 $\dfrac{f_{p+1}}{f_p}$（对于分母是 $0$ 的种种情况可以特殊处理），同样的可以求出 $\dfrac{a}{b}$。当 $b \neq 0$ 的时候，容易发现其逆元必定存在，所以这样做是可行的。

如果 $m$ 不是质数，最令人头疼的地方就是逆元可能不存在。之前做 MO 题的时候，很多情况下都是想办法把模数和左右两式同时除以一个数，让它尽可能互质。令 $d = \gcd(a,b,m)$，则等价于 $\dfrac{a}{d} f_p \equiv \dfrac{b}{d} f_{p+1} \pmod{\dfrac{m}{d}}$。不过你还是不能把 $\dfrac{b}{d}$ 除过去。设 $d'=\gcd(\dfrac{b}{d},\dfrac{m}{d})$。由于 $\gcd(d',\dfrac{a}{d})=1$，所以必定有 $d' \mid f_p$，得到 $\dfrac{a}{d} \dfrac{f_p}{d'} \equiv \dfrac{b}{dd'} f_{p+1} \pmod{\dfrac{m}{dd'}}$。

这时候就可以把某个数整体的逆元扔过去了，得到 $\dfrac{a}{d} \dfrac{f_p}{d'} (\dfrac{b}{dd'})^{-1} \equiv f_{p+1} \pmod{ \dfrac{m}{dd'}}$。我们再考虑把 $\dfrac{f_p}{d'}$ 给扔到右边去。这时候必定有 $\gcd(\dfrac{f_p}{d'},\dfrac{m}{dd'}) \mid f_{p+1}$。很显然这个式子只能是 $1$，所以逆元存在。

最终我们把式子化成了：$\dfrac{a}{d} (\dfrac{b}{dd'})^{-1} \equiv f_{p+1} (\dfrac{f_p}{d'})^{-1} \pmod{\dfrac{m}{dd'}}$。输入的每个 $a$ 和 $b$ 都可以处理出 $d$ 与 $d'$，只需要查询有无合适的 $p$ 满足。

不过你对所有的 $d$ 和 $d'$ 预处理多少有点逆天，约数和的约数和还是比较大的。不过考虑上文中有好多限定，比如 $\gcd(\dfrac{f_p}{d'},\dfrac{m}{dd'})=1$，即 $\gcd(f_p,\frac{m}{d}) = d'$。所以其实所有的可能的 $(d,d',p)$ 的数量和 $(d,p)$ 的数量是相等的，大概是 $m$ 的约数和，可以接受。

注意：如果 $\dfrac{m}{d} \mid f_p$ 或者 $\dfrac{m}{d} \mid f_{p+1}$，显然只有在 $a=0$ 或 $b=0$ 的时候才能成为解。所以特判这两种情况。

```cpp
#include<bits/stdc++.h>
#define ll long long 
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=100000+10;
int n,m;
pair<int,int> exgcd(int a,int b) {
	if(!b) return {1,0};
	auto pr=exgcd(b,a%b);
	int X=pr.first,Y=pr.second;
	return {Y,X-(a/b)*Y};
}
int inv(int v,int mod) {return (exgcd(v,mod).first%mod+mod)%mod;}
unordered_map<int,unordered_map<int,int>> mp[MAXN];
void init(int d) {
	int v1=0,v2=1,id=2,mod=m/d;
	set<pair<int,int>> st;
	while(1) {
		++id,swap(v1,v2),v2+=v1,v1=v1%mod,v2=v2%mod;
		if(st.find({v1,v2})!=st.end()) break;
		st.insert({v1,v2});
		if(v1&&v2) {
			int dd=__gcd(mod,v1),val=1ll*v2*inv(v1/dd,m/d/dd)%(m/d/dd);
			if(mp[d][dd].count(val)==0) mp[d][dd][val]=id;
			else mp[d][dd][val]=min(mp[d][dd][val],id);	
		}
	}
	return ;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	ffor(d,1,m) if(m%d==0) init(d);
	ffor(i,1,n) {
		int a,b; cin>>a>>b,b=(m-b)%m;
		if(a==0) {cout<<0<<'\n';continue ;}	
		if(b==0) {cout<<1<<'\n';continue ;}
		int d=__gcd(__gcd(a,b),m),dd=__gcd(b/d,m/d),val=1ll*(a/d)*inv(b/d/dd,m/d/dd)%(m/d/dd);
		cout<<mp[d][dd][val]-1<<'\n';
	}
	return 0;
}
//緩緩飄落的楓葉像思念 我點燃燭火溫暖歲末的秋天 
```
