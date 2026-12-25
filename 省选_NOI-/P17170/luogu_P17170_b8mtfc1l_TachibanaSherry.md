首先所有操作做完以后相当于确定两个数组 $x_{1 \cdots n},y_{1 \cdots m}$，对于所有的 $i,j$ 满足 $a_{i,j} = x_i \oplus y_j$。

此时对于一个数 $x$ 及其限制 $lim$，设 $y$ 为最小的满足其等于 $2^k -1$ 且大于等于 $lim$ 的数，则一定有 $x \leq y$，否则不可能能操作出 $x$，称满足此条件为合法，在合法情况下若 $x > lim$ 操作次数为 $2$，$0 < x \leq lim$ 操作次数为 $1$，$x=0$ 操作次数为 $0$。

先钦定 $x_1 = 0$，计算出一组 $x,y$，然后检查一下是否符合 $a$ 数组，此时可以对整个 $x,y$ 异或相同的数而保证始终合法。

考虑先调整至所有数合法，从高位往低位枚举，枚举所有限制即数组 $r,c$，若当前位高于枚举到的限制最高位，检查当前答案的此位，若为 $0$ 则一定不能整体异或上这一位，否则这个答案将不合法，同理若为 $1$ 则一定要整体异或上这一位。如果既一定要又一定不要则不合法，然后判断是否应该整体异或上此位。

此时我们拥有了一组合法解，只需要调整使其操作次数最小。考虑所有限制最高位最小为 $mn$，则不能整体异或上 $> mn$ 的位，不然就一定会有解不合法，考虑所有最高位高于 $mn$ 的限制，若高于 $mn$ 的位已经足以分出限制和答案的大小，则答案加上 $1$ 或者 $2$，否则把高出 $mn$ 的位删掉不影响。

此时我们有若干最高位至多 $mn$ 的限制和解，设为 $(p,q)$，需要整体异或上一个小于 $2^{mn+1}$ 的数来使答案最小，答案先加上 $(p,q)$ 的个数，那么此时需要最小化 $\sum [p < q]$。

考虑从高到低位确定，在当前位下，若 $p \oplus q$ 不等于确定的当前位，则可以分出大小，于是考虑把 $p \oplus q$ 扔进 01trie 里，在上面行走，走向一个儿子则可以确定所有在另一个儿子的答案，可以用一个 dp 来解决。

但是发现我们还没有考虑 $q = 0$ 则不需要任何操作次数的情况，这个只需要把最开始的每个解，若其最高位不超过 $mn$，则扔到同一个 01trie 里，在叶子记录个数，dp 的时候减掉这个个数即可。

复杂度 $O(nm + (n+m) \log V)$，大抵是爆标了，有错轻喷/kel。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=50005,M=3e6+5;
int n,m,r[N],c[N],ar[N],ac[N],a[N],mn;
int tot=1,ch[M][2],sum[M],num[M];
void ins(int a) {
	int u=1;
	for(int i=mn; i>=0; i--) {
		int b=(a>>i)&1;
		if(!ch[u][b]) ch[u][b]=++tot;
		u=ch[u][b];
	}
	num[u]++;
}
void insert(int a,int b) {
	int u=1;
	for(int i=mn; i>=0; i--) {
		int ba=(a>>i)&1,bb=(b>>i)&1;
		if(!ch[u][ba^bb]) ch[u][ba^bb]=++tot;
		u=ch[u][ba^bb];
		sum[u]+=!bb;
	}
}
int query(int u) {
	if(!u) return 0;
	if(!ch[u][0]&&!ch[u][1]) return -num[u];
	return min(sum[ch[u][0]]+query(ch[u][1]),sum[ch[u][1]]+query(ch[u][0]));
}
int turn(int x,int y) {return (x-1)*m+y;}
void work() {
	cin>>n>>m;
	for(int i=1; i<=n; i++) cin>>r[i];
	for(int i=1; i<=m; i++) cin>>c[i];
	for(int i=1; i<=n; i++) for(int j=1; j<=m; j++) cin>>a[turn(i,j)];
	for(int i=1; i<=m; i++) ac[i]=a[turn(1,i)];
	for(int i=1; i<=n; i++) ar[i]=ac[1]^a[turn(i,1)];
	for(int i=1; i<=n; i++) for(int j=1; j<=m; j++) if(a[turn(i,j)]!=(ar[i]^ac[j])) return cout<<-1<<"\n",void();
	for(int i=29; i>=0; i--) {
		bool f0=false,f1=false; 
		for(int j=1; j<=n; j++) if(!r[j]||i>__lg(r[j])) {
			if(ar[j]&(1<<i)) f1=true;
			else f0=true;
		}
		for(int j=1; j<=m; j++) if(!c[j]||i>__lg(c[j])) {
			if(ac[j]&(1<<i)) f1=true;
			else f0=true;
		}
		if(f0&&f1) return cout<<-1<<"\n",void();
		if(f1) {
			for(int j=1; j<=n; j++) ar[j]^=(1<<i);
			for(int j=1; j<=m; j++) ac[j]^=(1<<i);
		}
	}
	mn=30;
	for(int i=1; i<=n; i++) mn=min(mn,r[i]?__lg(r[i]):-1);
	for(int i=1; i<=m; i++) mn=min(mn,c[i]?__lg(c[i]):-1);
	int val=(1<<30)-(1<<mn+1),ans=0;
	for(int i=1; i<=n; i++) {
		int tar=ar[i]&val,tr=r[i]&val;
		if(!tar) ins(ar[i]);
		if(tar<tr) ans++;
		else if(tar>tr) ans+=2;
		else ans++,insert(ar[i]&((1<<mn+1)-1),r[i]&((1<<mn+1)-1));
	}
	for(int i=1; i<=m; i++) {
		int tar=ac[i]&val,tr=c[i]&val;
		if(!tar) ins(ac[i]);
		if(tar<tr) ans++;
		else if(tar>tr) ans+=2;
		else ans++,insert(ac[i]&((1<<mn+1)-1),c[i]&((1<<mn+1)-1));
	}
	cout<<ans+query(1)<<"\n";
	for(int i=1; i<=tot; i++) ch[i][0]=ch[i][1]=sum[i]=num[i]=0;tot=1; 
}
signed main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr),cout.tie(nullptr);
	int T=1;
	cin>>T;
	while(T--) work();
	return 0;
}
```
