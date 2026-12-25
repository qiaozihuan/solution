赛时糖了，没想出来。

首先任意偶数个数的异或都可以用若干个相邻两数的异或表示。证明很好证。

显然相同两个数的异或为 $0$，任何数异或 $0$ 都为其本身。那么往所选偶数个数中的不相邻两数中一直插入数直至两两相邻即可。

又由值域 $10^{18}$，相邻数最多有 $60$ 种取值。

然后很明显种类数为 $2^k+1$，其中 $k$ 为取值种类数。

种类数怎么算呢？如果有 $i \in [l, r]$ 满足 $i-1$ 到 $i$ 在第 $k$ 位进位，那么就有取值 $2^k+1$。

然后就做完了。

```cpp
#include <bits/stdc++.h>
#define llong long long
#define N 35
using namespace std;

#define bs (1<<20)
char buf[bs], *p1, *p2;
#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,bs,stdin),p1==p2)?EOF:*p1++)
template<typename T>
inline void read(T& x){
	x = 0; int w = 1;
	char ch = gc();
	while(ch < '0' || ch > '9'){
		if(ch == '-') w = -w;
		ch = gc();
	}
	while(ch >= '0' && ch <= '9')
		x = (x<<3)+(x<<1)+(ch^48), ch = gc();
	x *= w;
}
template<typename T, typename ...Args>
inline void read(T& x, Args& ...y){
	return read(x), read(y...);
}

llong l, r;
int _main(){
	read(l, r);
	int cnt = 0;
	for(int i = 0; i <= 60; ++i)
		if((r>>i)-(l>>i) != (r>>i+1)-(l>>i+1)) ++cnt;
	printf("%lld\n", (1ll<<cnt)-1);
	return 0;
}

int T;
int main(){
	read(T);
	while(T--) _main();
	return 0;
}

```
