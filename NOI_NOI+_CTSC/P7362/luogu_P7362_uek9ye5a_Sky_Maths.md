看到数据范围，想到数据分治。

不需要使得 $K$ 最小，只需要满足 $K\le 4\cdot 10^4$，想到构造。

# Part 1 S=2
性质：$N\le 1000,A_i\le A_{i+1},0<A_i< 2^{20}$。

对于每一位（从大到小）考虑，假设当前这一位有 $1$，可以将全部都变成 $1$，再将除最后一个外全变成 $0$，可以保证 $A_{last}\ge A_{i}$，然后再将 $A_{last}$，从可操作数组中“删除”，而且对于第 $i$ 位的可操作数组，所有 $A_i$ 第 $i+1$ 位必为 $0$，也就是最后会剩下许多 $0$。

# Part 2 S=1
性质：$N\le 200,A_i<A_{i+1},0<A_i< 2^{20}$，初始 $A_i$ 互不相同。

首先有一个想法，跟 $S=1$ 一样做，但这样极有可能出现重复。

又因为 $n^2\le 4\cdot 10^4$，而只对相邻元素排序的冒泡是 $\frac{n\cdot (n-1)}{2}$ 的，所以有一种一次交换异或 $3$ 次的暴力 $K=\frac{3n\cdot (n-1)}{2}$。

为什么说是暴力呢？因为会超次数。

对于单调下降的数组，它的异或次数应该是 $n^2$ 级别的，所以就是要优化“常数”。

考虑每次选择最大的将其变到最后，怎么构造方案？

假设数组长度为 $n$，最大的数的位置为 $p$。

先将 $p\sim n-1$ 的 $A_{i}$ 异或 $A_{i+1}$。

于是就变成了 $A_p\oplus A_{p+1},A_{p+1}\oplus A_{p+2},\cdots,A_{n-1}\oplus A_{n},A_{n}$。

再将第 $n$ 个位置变成 $A_p$，将 $p+1\sim n$ 的 $A_i$ 异或 $A_{i-1}$。

于是就变成了 $A_p\oplus A_{p+1},A_{p+2}\oplus A_{p},\cdots,A_{p}\oplus A_{n},A_{p}$。

发现第 $p\sim n-1$ 都是 $A_i(now) = A_{i+1}\oplus A_p$，那只要将 $A_p$ 的影响消除就好了？

并不是，还需要将 $1\sim p - 1$ 的 $A_i$ 变成 $A_i\oplus A_p$。

在开始前将 $1\sim p-1$ 异或上 $A_{i+1}$。

于是就变成了 $A_1\oplus A_{2},A_{2}\oplus A_{3},\cdots,A_{p-1}\oplus A_{p}$。

再将 $p-2\sim 1$ 异或上现在的 $A_{i+1}$。

于是就变成了 $A_1\oplus A_{p},A_{2}\oplus A_{p},\cdots,A_{p-2}\oplus A_{p},A_{p-1}\oplus A_{p}$。

那整个数组就成了 $A_1\oplus A_p,A_2\oplus A_p,\cdots,A_{n}\oplus A_{p},A_p$。

如何消去 $A_p$ 的影响呢？

考虑如果再来一次，当前的 $A_p$ 自然会被抵消，只有一个例外。

然后我看了一下午。

就是 $A_p$ ！！！

于是将 $A_p$ 异或上 $A_{n+1}$ 就好了。

# Part 3 代码
```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int i(l),i##end(r);i<=i##end;++i)
#define per(i,r,l) for(int i(r),i##end(l);i>=i##end;--i)
#define gc getchar
#define pc putchar
#define pt printf
#define mp make_pair
#define fi first
#define se second
#define lb lower_bound
#define ub upper_bound
#define pb push_back
#define eb emplace_back
#define ci const int
#define ls (u<<1)
#define rs (u<<1|1)
#define clr(a,var) memset(a, var, sizeof(a))
using namespace std;
using ll = long long;
using db = double;
using pii = pair<int,int>;
using pli = pair<ll,int>;
using pll = pair<ll,ll>;
#define de if(1)

void rd(int &res) {
	res=0; char ch=gc(); bool _f=0;
	while((ch<'0'||ch>'9') && ch!='-') ch=gc();
	if(ch=='-') _f=1,ch=gc();
	while(ch<='9'&&ch>='0') res=res*10+ch-'0',ch=gc();
	if(_f) res=-res;
}
template<class T> void cmax(T &_a,T _b) {if(_a < _b) _a = _b;}
template<class T> void cmin(T &_a,T _b) {if(_a > _b) _a = _b;}
template<class T> T max(T _a,T _b,T _c) {return max(max(_a, _b), _c);}

ci N = 1009;
int n,s;
int a[N],b[N];

vector<int> ansi,ansj;

void in(int i,int j) {
	ansi.eb(i);
	ansj.eb(j);
}

void solve1() {
	int tn = n;
	while(n > 0) {
		int p=1;
		rep(i,2,n) {
			if(a[i] > a[p]) p = i;
		}
		rep(i,p,n-1) swap(a[i], a[i + 1]);
		rep(i,1,n-1) in(i,i+1);
		rep(i,p+1,n) in(i,i-1);
		per(i,p-2,1) in(i,i+1);
		if(n!=tn) in(n,n+1);
		--n;
	}
}

void solve2() {
	per(t,19,0) {
		if(n == 1) return;
		rep(i,1,n) {
			b[i] = (a[i] >> t) & 1;
		}
		rep(i,2,n) {
			if(b[i] == 0&&b[i - 1] == 1) {
				in(i, i - 1);
				a[i] ^= a[i - 1];
				b[i] = 1;
			}
		}
		rep(i,1,n-1) {
			if(b[i] == 1) {
				in(i, i + 1);
				a[i] ^= a[i + 1];
				b[i] = 0;
			}
		}
		if(b[n] == 1) {
			--n;
		}
	}
}

main() {
	rd(n); rd(s);
	rep(i,1,n) rd(a[i]);
	// de {
	// 	rep(i,1,n) b[i] = a[i];
	// }
	if(s == 1) solve1();
	else solve2();
	pt("%d\n",(int)(ansi.size()));
	rep(i,0,(int)ansi.size() - 1) {
		pt("%d %d\n",ansi[i],ansj[i]);
		// de {
		// 	b[ansi[i]] ^= b[ansj[i]];
		// }
	}
	// de {
	// 	rep(i,1,5) pt("%d ",b[i]);
	// }
	return 0;
}
```
