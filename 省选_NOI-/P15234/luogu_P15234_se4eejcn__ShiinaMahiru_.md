见 $n \le 10^{18}$ 知矩阵快速幂，见 $2$ 行知状压。 

然后考虑怎么计数才能做到数 $1 \times 1$ 小方块不重不漏。~~Esieo9532 在赛时卡了两个小时才想出一种方法。~~

我们令 $dp_{i,j}$ 为当前第 $i$ 行，当前行状态为 $j$ 的方案数。但是把 $1 \times 1$ 小方块放进 $j$ 里会导致状态重复。如果无法理解这一行的话建议手模一下 $n = 3, m = 0$ 的情况，正确答案是 $11$，可以试一下如果把 $1 \times 1$ 小方块放进 $j$ 里是多少。

于是我们钦定能放进 $j$ 里的必定是“L”型块的一部分，或者题给方块。然后按着这样转移就能得出转移矩阵。

我们把题给方块 sort 一下，然后对于每一个题给方块的间隙跑矩阵快速幂就行了。

转移矩阵可以预处理以优化复杂度。

时间复杂度 $\mathrm{O}(|S|^3\log n + m|S|^2 \log n)$，其中 $|S|$ 为转移矩阵的大小~~其实就是 $4$~~。

```cpp
#include <bits/stdc++.h>
#define llong long long
#define N 100005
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

constexpr llong p = 1e9+7;
llong a[63][4][4], b[4], tmp2[4];
pair<llong, int> l[N];
llong n; int m, k;

inline void prework(){
	a[0][0][0] = 1, a[0][1][0] = 1, a[0][2][0] = 1, a[0][3][0] = 1;
	a[0][0][1] = 1, a[0][1][1] = 0, a[0][2][1] = 0, a[0][3][1] = 0;
	a[0][0][2] = 1, a[0][1][2] = 0, a[0][2][2] = 0, a[0][3][2] = 0;
	a[0][0][3] = 2, a[0][1][3] = 1, a[0][2][3] = 1, a[0][3][3] = 0;
	for(int t = 1; t <= 62; ++t)
		for(int i = 0; i <= 3; ++i)
			for(int j = 0; j <= 3; ++j)
				for(int k = 0; k <= 3; ++k)
					a[t][i][k] = (a[t][i][k]+a[t-1][i][j]*a[t-1][j][k])%p;
	return;
}
inline void operate(int t){
	for(int i = 0; i <= 3; ++i) tmp2[i] = 0;
	for(int i = 0; i <= 3; ++i)
		for(int j = 0; j <= 3; ++j)
			tmp2[j] = (tmp2[j]+b[i]*a[t][i][j])%p;
	for(int i = 0; i <= 3; ++i) b[i] = tmp2[i];
	return;
}

int main(){
	// freopen("in.txt", "r", stdin);
	read(n, m);
	for(int i = 1; i <= m; ++i) read(l[i].second, l[i].first);
	sort(l+1, l+m+1);
	for(int i = 1, j = 1; i <= m; i = j){
		while(l[j].first == l[i].first) ++j;
		int res = 0;
		for(int tmp = i; tmp < j; ++tmp) res |= l[tmp].second;
		l[++k] = make_pair(l[i].first, res);
	}
	prework();
	m = k;
	l[0] = make_pair(1, 0);
	l[++m] = make_pair(n+1, 0);
	b[0] = 1;
	for(int i = 1; i <= m; ++i){
		llong tmp = l[i].first-l[i-1].first; int tot = 0;
		while(tmp){
			if(tmp & 1) operate(tot);
			tmp >>= 1, ++tot;
		}
		for(int j = 0; j <= 3; ++j) tmp2[j] = 0;
		for(int j = 0; j <= 3; ++j)
			if(!(j&l[i].second)) tmp2[j|l[i].second] = b[j];
		for(int j = 0; j <= 3; ++j) b[j] = tmp2[j];
	}
	printf("%lld", b[0]);
	return 0;
}

```
