## Description

<https://www.luogu.com.cn/problem/P10813>。

## Solution

ak 了，爽！

先抛出一个结论：

- 我们定义 $f_a(x)$ 表示我们令 $a$ 序列上 $\le x$ 的为 $0$，$>x$ 的为 $1$，组成的 $01$ 序列。
- 若我们对于一个 $01$ 序列做题目中的操作且最终符合条件，则我们称这个 $01$ 序列是好的。
- 则我们可以说明的是，$a$ 序列符合条件当且仅当**对于任意 $x\in\mathbb{N}$ 均满足 $f_a(x)$ 是好的**。

证明：

- 若最终序列中存在一个 $a_{i-1}>a_i$，则我们选定一个 $x\in[a_i,a_{i-1})$，则此时 $f_a(x)$ 的值$^{*}$容易说明不是好的，若所有 $f_a(x)$ 的值都是好的，则可以说明最终序列中不存在相邻的逆序对，也就是非降的。
- $^{*}$：对于「容易说明」的解读：若我们 ``swap`` 两个数是相同的，则他们对于我们判断 $a_{i-1}$ 和 $a_i$ 的**大小关系并没有影响**，若一个为 $0$，一个为 $1$，则在 $f_a(x)$ 和 $a$ 中**都会进行交换**，此时我们最终得到的好的情况是和原来的序列相同的。

考虑知道这个结论后如何做。

我们考虑膜你上述过程，定义 $f_{S,x}$ 表示当前我们得到的 $f_{x}(a)=S$，我们接下来去枚举一个 $S\subsetneq T$ 和 $x'>x$ 转移至 $f_{T,x}$；并且一个 $f_{S,x}$ 的值是有有意义的，当且仅当 $S$ 是好的，否则我们令 $f_{S,x}\gets 0$。

这样子进行 dp，复杂度为 $\Theta(V3^n+m2^n)$。

我们注意到我们只关心 $a_i$ 的**相对大小关系**，即我们考虑对于 $a$ **离散化**，这样子就可以压缩 $x$ 至 $\Theta(n)$ 级别；而我们在统计答案时将其还原回去，得到答案为 $\sum\limits_{x=1}^n f_{U,x}{V\choose x}$，其中 $U=\{1,2,\cdots,n\}$。

这样子复杂度为 $\Theta(n3^n+m2^n)$。

注意到到复杂度瓶颈为 $n3^n$ 的枚举子集，此时我们套个高维前缀和即可通过此题，然而我不会高维前缀和，怎么办呢？

我们考虑某一次我从 $100011101$ 变成 $111011101$ 实际上是加上了一个 $011000000$，则我们不妨先加上一个 $010000000$ 作为**缓存**，然后再加上 $001000000$；需要特殊注意的是这时 $S$ 可以是非法的，但是当 $x=0$ 时 $S$ 必须合法，因为此时的 $S$ 相当于是原来我们**真正转移到的 $S$**。

即我们枚举一个 $i$，我们令 $f_{S,x}$ 转移到 $f_{S+\{i\},x}$，当 $S$ 是好的时，我们令 $f_{S,x}$ 转移到 $f_{S,x+1}$，前一步相当于缓存，后一步相当于结束缓存。

然而此时还有些问题，因为就以上述为例，我们可以先加 $001000000$ 再加 $010000000$ 与原来的操作是相同的，但是我们会多记一遍，所以我们要额外记录一维表示我们连续进行了几步缓存操作，表示为 $f_{S,x,k}$，则进行后一种转移时我们要乘上 $\frac{1}{k!}$ 的系数以消掉不同顺序转移的影响。

然后就做完了，复杂度 $\Theta((m+n^3)2^n)$。

## Code

```cpp
#include<bits/stdc++.h>
//#pragma GCC optimize(3,"Ofast","inline")
//#define int long long
#define i128 __int128
#define ll long long
#define ull unsigned long long
#define ld double
#define PII pair<int,int>
#define INF 0x3f3f3f3f
#define INFLL 0x3f3f3f3f3f3f3f3f
#define chkmax(a,b) a=max(a,b)
#define chkmin(a,b) a=min(a,b)
#define rep(k,l,r) for(int k=l;k<=r;++k)
#define per(k,r,l) for(int k=r;k>=l;--k)
#define cl(f,x) memset(f,x,sizeof(f))
using namespace std;
void file_IO() {
	freopen(".in","r",stdin);
	freopen(".out","w",stdout);
}
bool M1;
template<int p>
struct mint {
	int x;
	mint() {
		x=0;
	}
	mint(int _x) {
		x=_x;
	}
	friend mint operator + (mint a,mint b) {
		return a.x+b.x>=p? a.x+b.x-p:a.x+b.x;
	}
	friend mint operator - (mint a,mint b)  {
		return a.x<b.x? a.x-b.x+p:a.x-b.x;
	}
	friend mint operator * (mint a,mint b) {
		return 1ll*a.x*b.x%p;
	}
	friend mint operator ^ (mint a,ll b) {
		mint res=1,base=a;
		while(b) {
			if(b&1)
				res*=base;
			base*=base; b>>=1;
		}
		return res;
	}
	friend mint operator ~ (mint a) {
		return a^(p-2);
	}
	friend mint operator / (mint a,mint b) {
		return a*(~b);
	}
	friend mint & operator += (mint& a,mint b) {
		return a=a+b;
	}
	friend mint & operator -= (mint& a,mint b) {
		return a=a-b;
	}
	friend mint & operator *= (mint& a,mint b) {
		return a=a*b;
	}
	friend mint & operator /= (mint& a,mint b) {
		return a=a/b;
	}
	friend mint operator ++ (mint& a) {
		return a+=1;
	}
	friend mint operator -- (mint& a) {
		return a-=1;
	}
};
const int MOD=1e9+7;
#define mint mint<MOD>
const int S=1<<18,M=5e3+5,N=20;
mint f[S][N][N],inv_jc[N];
int n,V,m,p[M],q[M],a[N];
bool check(int S) {
	rep(i,0,n-1)
	a[i]=(S>>i)&1;
	rep(i,1,m) {
		if(a[p[i]]>a[q[i]])
			swap(a[p[i]],a[q[i]]);
	}
	rep(i,1,n-1) {
		if(a[i-1]>a[i])
			return false;
	}
	return true;
}
mint C(int n,int m) {
	mint res=1;
	per(i,n,n-m+1)
	res*=i;
	rep(i,1,m)
	res/=i;
	return res;
}
void solve() {
	scanf("%d%d%d",&n,&V,&m);
	inv_jc[0]=1;
	rep(i,1,n)
	inv_jc[i]=inv_jc[i-1]/mint(i);
	rep(i,1,m) {
		scanf("%d%d",&p[i],&q[i]);
		--p[i];
		--q[i];
	}
	f[0][0][0]=1;
	int U=(1<<n)-1;
	rep(S,0,U) {
		int c=__builtin_popcount(S);
		if(check(S)) {
			rep(i,0,c) {
				rep(k,1,c)
					f[S][i+1][0]+=f[S][i][k]*inv_jc[k];
			}			
		}
		rep(i,0,c) {
			rep(k,0,c) {
				if(!f[S][i][k].x)
					continue;
				rep(j,0,n-1) {
					if(!((S>>j)&1))
						f[S^(1<<j)][i][k+1]+=f[S][i][k];
				}					
			}
		}
	}
	mint res=0;
	rep(i,0,n)
	res+=f[U][i][0]*C(V,i);
	printf("%d\n",res.x);
}
bool M2;
signed main() {
	//file_IO();
	int testcase=1;
	//scanf("%d",&testcase);
	while(testcase--)
		solve();
	cerr<<"used time = "<<1000*clock()/CLOCKS_PER_SEC<<"ms\n";
	cerr<<"used memory = "<<(&M1-&M2)/1024/1024<<"MB\n";
	return 0;
}
```
