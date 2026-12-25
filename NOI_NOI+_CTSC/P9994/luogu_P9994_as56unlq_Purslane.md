# Solution

在我大 ZROI 里面这种题只配放在 NOIp 模拟赛 T1！（参考 xtq 出的那一场）

考虑把这些点放在二维平面上。如果一列的点的个数大于阈值 $B$，我们就称这一列是关键的。于是修改的时候，关键列打标记，非关键列暴力修改。

每一行我们维护这一行中处于非关键列的数的点权的总和。查询的时候暴力加上关键列中的数。

我们三种操作的复杂度分别是 $B$，$\dfrac{n \log V}{B}$（你要进行快速幂），于是取 $B=\sqrt {n \log V}$ 可以做到 $O(n \sqrt {n \log V})$。

然而你发现你被卡常了。

下面提一点卡常小建议：

1. 少取模。这个真的很重要。如何少取模，可以把一些 `int` 改成 `long long` 来规避取模操作。
2. `vector` 里面可以多存一些信息，这样内存访问连续，特别快（所以链表被杀爆了。）
3. 这种数据范围下别傻乎乎的 `cin` 和 `cout` 了。用别人的快读快写板子。
4. 试着调参。

代码：

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ffor(i,a,b) for(register int i=(a);i<=(b);++i)
#define roff(i,a,b) for(register int i=(a);i>=(b);--i)
using namespace std;
const int MAXN=1e6+10,MOD=1e9+7;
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
inline int qpow(ll base,int p) {
	ll ans=1;	
	while(p) {
		if(p&1) ans=ans*base%MOD;
		base=base*base%MOD,p>>=1;	
	}
	return ans;
}
vector<pair<int,ll>> _x[MAXN],_y[MAXN];
int n,m,bl=5000,mul[MAXN],x[MAXN],y[MAXN],sze[MAXN];
ll v[MAXN],ans[MAXN];
inline int kmod(int x,const int mod) {if(x>=mod) return x-mod; return x;}
int main() {
	IO>>n>>m;
	ffor(i,1,n) {int X,Y,V;IO>>X>>Y>>V,x[i]=X,y[i]=Y,v[i]=V,sze[x[i]]++;}
	ffor(i,1,n) mul[i]=1;
	ffor(i,1,n) if(sze[x[i]]<=bl) _x[x[i]].push_back({y[i],v[i]}),ans[y[i]]=kmod(ans[y[i]]+v[i],MOD); else _y[y[i]].push_back({x[i],v[i]});
	ffor(i,1,m) {
		int op,id; IO>>op>>id;
		if(op==1) {
			if(sze[id]>bl) mul[id]=kmod(mul[id]<<1,MOD-1);
			else {
				for(register int j=0;j<sze[id];++j) {
					int Id=_x[id][j].first,t=_x[id][j].second*_x[id][j].second%MOD;
					ans[Id]=ans[Id]+t-_x[id][j].second,_x[id][j].second=t;
				}
			}
		}
		if(op==2) {
			ll Ans=ans[id];
			for(register int j=0;j<_y[id].size();++j) Ans=Ans+qpow(_y[id][j].second,mul[_y[id][j].first]);
			printf("%lld\n",(Ans%MOD+MOD)%MOD);
		}
	}
	return 0;
}
```

这里借鉴了 Reunite 的一些代码。。。实在卡不过去了。

16 岁的最开始的 20 分钟内，我在卡常，是否意味着新的一年里我的常数会小一点？
