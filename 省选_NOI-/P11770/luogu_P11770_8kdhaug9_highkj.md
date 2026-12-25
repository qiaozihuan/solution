# 前言

大力卡常题（当然仅限我这种煞笔的做法）。

# 思路

## 15pts

首先考虑暴力，你会发现对于一个数 $i$ 的集合只有最大的那个有用，那么我们定义 $f_i$ 为第 $i$ 个的最大值，那么直接转移即可。

代码很简单。

```cpp
  int n;
	in(n);
	rep(i,1,n) f[i]=0;
	f[1]=1;
	int s=0;
	rep(i,1,n) {
		int cnt=n/i;
		rep(j,2,n/i) {
			f[i*j]=max(f[i*j],f[i]+cnt-j+1);
		}
		s+=f[i];
	}
	cout<<s<<endl;
```

时间复杂度 $O(Tn\ln n)$。

## 50pts

有了这个之后你打一个表可以发现 $i$ 一定是由 $i$ 除以最大质因子转移过来，那么便可以预处理 $i\div Max_i$ 即可，其中 $Max_i$ 表示最大质因子。

代码很少。

```
  int n;
	in(n);
	f[1]=1;
	ll s=0;
	rep(i,2,n) {
		int j=mx[i];
		f[i]=f[j]+(n/j)-(i/j)+1;
		s+=f[i];
	}
	printf("%lld\n",s+1);
```

## 100pts

考虑从 $i\to i+1$ 的变化，当然会有 $i+1$ 的值还有你会发现转移时只有 $\frac{j}{n}$ 会变，而 $j$ 只能去 $i+1$ 的因数，对于每一个因数我们发现会变的值的点为从 $x$ 转移到的点又继续向外递归能到的点的数量，我们发现如果 $i$ 想 $mx_i$ 连边会构成一棵树，而树高不超过 $\log(n)$ 所以对于答案的贡献为 $siz_x$ 然后我们加入一个 $i+1$ 时只用暴力跳链修改 $siz$ 即可。

# 代码

```cpp
#include <bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/tree_policy.hpp>
#include <ext/rope>
using namespace __gnu_pbds;
using namespace std;
#define pb push_back
#define rep(i,x,y) for(register int i=x;i<=y;++i)
#define ll long long
#define fire signed
#define il inline
il void print(ll x) {
	if (x > 9) print(x / 10);
	putchar(x % 10 ^ 48);
}
namespace FastIO {
#include<sys/mman.h>
inline static const char *_read_ptr = (const char *)mmap(nullptr, 0x7fffffff, 1, 2, 0, 0);
#define getchar() (*_read_ptr++)
inline void read(int &x) {
   static char ch; x=0;
   while(!isdigit(ch=getchar())) ; 
   for(;isdigit(ch);ch=getchar()) x=(x<<3)+(x<<1)+(ch&0xf);
}
} using FastIO::read;
int T=1;
const int N=2e6+10;
ll g[N];
int mx[N];
int fa[N],siz[N];
int vlen[N];
int bg[N],ed[N],pl[N];
int vve[N*15];
il int dfs(int x,int n) {
	return (x==1)?1:dfs(fa[x],n)+(n/fa[x])-(x/fa[x])+1;
}
fire main() {
	read(T);
	static int query[N];
	int MMM=0;
	rep(i,1,T) read(query[i]),MMM=max(MMM,query[i]);
	int Max=MMM;
	rep(i,2,Max) if(!mx[i]) {
		mx[i]=1;
		rep(j,2,Max/i) mx[j*i]=j;
	}
	rep(i,1,Max/2)
		rep(j,2,Max/i)
			++vlen[j*i];
	rep(i,2,Max) ed[i]=bg[i]=bg[i-1]+vlen[i-1];
	ll res=1;
	g[1]=1;
	siz[1]=0;
	rep(j,2,Max) vve[ed[j]++]=1;
	rep(i,2,Max){
		rep(j,2,Max/i)
			vve[ed[j*i]++]=i;
		rep(j,bg[i],ed[i]-1) {
			res+=siz[vve[j]];
		}
		fa[i]=mx[i];
		int now=fa[i];
		while(now) {
			siz[now]++;
			now=fa[now];
		}
		int pl=dfs(i,i);
		res+=pl;
		g[i]=res;
	}
	for(register int i=1;i<=T;i++) print(g[query[i]]),putchar('\n');
	return false;
}
```
