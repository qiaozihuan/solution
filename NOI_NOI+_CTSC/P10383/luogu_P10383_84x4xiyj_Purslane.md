# Solution

非常好的题目，学到了很多。~~和 [P10063](https://www.luogu.com.cn/problem/P10063) 有一点像，但也就那么一点。~~

我们肯定要让结果对某个大质数取模。所以如何取质数 $P$ 使得 $x,y,z,w \le 3 \times 10^9$ 时 $\dfrac{x}{y} \equiv \dfrac{z}{w} \pmod P$ 等价于 $\dfrac{x}{y} = \dfrac{z}{w}$（这样才能在题目限制的分数和 $\mathbb Z_P$ 中建立单射）。

显然如果 $p > 9 \times 10^{18}$ 有 $xw \equiv yz \pmod p$ 等价于 $xw = yz$，所以取 $p = 9 \times 10^{18}  + 41$。

计算完成 $\dfrac{p}{q} \equiv x \pmod P$ 之后，我们需要求解 $q$ 使得 $p \equiv qx \pmod P$，即 $qx \bmod P \le 3 \times 10^9$。

模仿 $\rm BSGS$，取 $B$ 为阈值。设 $x = \alpha B + \beta$，那么等价于 $\left[\alpha (Bx) + \beta x\right] \bmod P \le 3 \times 10^9$。枚举所有可能的 $\alpha$ 和 $\beta$ 以及 $\alpha Bx \bmod P$ 和 $\beta x \bmod P$ 的结果。它们求和，只能在 $[0,3 \times 10^9]$ 和 $[P,3 \times 10^9 + P]$ 两个区间里面。随便二分一下。

为了防止某些漏洞，我把 $\alpha$ 的上界放到了 $B-1$，对于 $\alpha = B$ 的情况特判。

注意逆元可以放一块求的 /ll 没意识到这一点。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e6+10;
const __int128 MOD=9000000000000000000+41;
int n,m,C,bl=sqrt(3000000000),a[MAXN],b[MAXN];
__int128 ans=1;
int qpow(__int128 base,int p) {
	__int128 ans=1;
	while(p) {
		if(p%2) ans=ans*base%MOD;
		base=base*base%MOD,p/=2;
	}
	return ans;
}
__int128 inv(int p) {return qpow(p,MOD-2);}
map<int,int> mp;
class IO_helper{
private:
	static const int L = 1 << 16;
	char in_buf[L], *in_st, *out_st;

	char _getc(){
		if (in_st == out_st)
		{
			out_st = (in_st = in_buf) + fread(in_buf, 1, L, stdin);
			if (in_st == out_st) return EOF;
		}
		return *in_st++;
	}
public:
	template <typename IntType>
	IO_helper &operator>>(IntType &x){
		bool ok=0;
		char c; while ((c = _getc()) < '0' || c > '9')ok|=c=='-';
		for (x = 0; c >= '0' && c <= '9'; c = _getc())
			x = x * 10 + c - '0';
		x=(ok?-x:x);
		return *this;
	}
} IO;
signed main() {
	IO>>n>>m>>C; ffor(i,1,n) IO>>a[i]; ffor(i,1,m) IO>>b[i];
//	n=read(),m=read(),C=read(); ffor(i,1,n) a[i]=read(); ffor(i,1,m) b[i]=read();
	ffor(i,1,n) ans=ans*a[i]%MOD;
	__int128 tans=1;
	ffor(i,1,m) tans=tans*b[i]%MOD;
	ans=ans*inv(tans)%MOD;
	ffor(i,1,bl) mp[i*ans%MOD]=i;
	__int128 bans=bl*ans%MOD;
	ffor(i,0,bl) {
		__int128 part1=i*bans%MOD;
		if(mp.begin()->first<=3000000000-part1) {
			__int128 fm=i*bl+mp.begin()->second;
			return cout<<(int)(fm*ans%MOD)<<' '<<(int)fm,0;
		}
		auto it=mp.lower_bound(MOD-part1);
		if(it!=mp.end()&&it->first+part1-3000000000<=MOD) {
			__int128 fm=i*bl+it->second;
			return cout<<(int)(fm*ans%MOD)<<' '<<(int)fm,0;
		}
	}
	return 0;
}
//(x*bl+y) ans \bmod MOD <= 3000000000 
```

最后补充一道同学跟我说的神秘题（没啥逻辑关联，但是取模这一步比较有趣）：

> 给三个数 $A$、$B$、$C$，问是否有 $AB = C$。其中 $A$、$B$、$C \le 10^{1000000}$。保证如果 $AB \neq C$，那么 $C$ 是纯随机的。

解：取若干个大质数，判断是否有 $AB \equiv C \pmod P$。由于不合法的时候 $C$ 是随机的，所以这样做正确性很高。
