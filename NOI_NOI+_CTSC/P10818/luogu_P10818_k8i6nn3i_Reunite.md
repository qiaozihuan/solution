我觉得很难啊为什么全都会。/ll

设初始时 $x$ 二进制上第 $i$ 位为 $x_i=\{0,1\}$，那显然任意时刻运算完之后，$x$ 第 $i$ 为可以确定地被表示为 $x_i'=\bigoplus_{j\in S_i} x_j$。使用 $\text{bitset}$ 即可以 $O(\frac{n\log^2 V}{\omega})$ 的复杂度预处理前 $n$ 次操作的每一位与原数每一位的线性异或关系。

显然可以倒着模拟来求出每一次真正的 $x\bmod i$，现在我们希望通过每一次操作后 $x$ 的二进制表示和 $x\bmod i=h_i$ 来解出原来的 $x$。

注意到二进制表示和取模运算并不好兼容，我们能找到的信息只有，取模完前后，被除数和余数在二进制上第 $[0,lowbit(x))$ 位是相同的，因为显然无法被除。那我们只需要，把这些位上的 $x_i'$ 与 $h_i$ 在这些位上的 $01$ 取值联立，即可得到异或线性方程组。

看起来会得到 $\sum _{i=1}^nlowbit(i)$ 个方程，但是因为未知量只有 $64$ 个，因此只需要保留任意 $64$ 个方程即可。因为我们这样表示的信息不全，所以会有自由元无法被解出，但是可以发现，在 $n=50$ 的下界，矩阵最不满秩且限制最松，实际实现后发现最多不会超过 $19$ 个自由元，直接暴力枚举自由元的值再回带验算即可。因为随机的特性，可以认为对不合法的情况判定是 $O(1)$ 的。

复杂度即为 $O(2^{F(n)}\log^2 V)$，其中 $F(n)$ 是关于 $n$ 的减函数，在 $n\ge 50$ 时其上界为 $19$ 左右，有题解说上界不到 $19$，可能是我实现的问题。


```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <bitset>
#include <iostream>
#define ll unsigned long long
using namespace std;

int T,n,m;
int a[100005];
int g[100005];
int h[100005];
bitset <65> f[65],F[65];

inline void in(int &n){
	n=0;
	char c=getchar();
	while(c<'0' || c>'9') c=getchar();
	while(c>='0'&&c<='9') n=n*10+c-'0',c=getchar();
	return ;
}

inline bool check(ll x){
	for(int i=1;i<=n;i++){
		x^=x<<13;x^=x>>7;x^=x<<17;
		if(x%i!=h[i]) return 0;
	}
	return 1;
}

inline ll solve(){
	int mp[65]={0},h[65]={0},mm=0;
	for(int i=0;i<m;i++){
		if(!F[i][i]) for(int j=i+1;j<m;j++) if(F[j][i]){swap(F[i],F[j]);break;}
		if(!F[i][i]) continue;
		mp[i]=1;
		for(int j=0;j<m;j++) if(i!=j&&F[j][i]) F[j]^=F[i];
	}
	for(int i=0;i<m;i++) f[i]=F[i];
	for(int i=0;i<64;i++) if(!mp[i]) h[++mm]=i;
	for(int s=0;s<(1<<mm);s++){
		ll SS=0;
		for(int i=1;i<=mm;i++) if(s>>(i-1)&1) SS|=1llu<<h[i];
		for(int i=m-1;i>=0;i--)
			if(F[i][i]){
				int x=F[i][64];
				for(int j=i+1;j<64;j++)
					if(F[i][j]&&(SS>>j&1)) x^=1;
				if(x) SS|=1llu<<i;
			}
		if(check(SS)) return SS;
	}

	return 0;
}

int main(){
	// freopen("qwq.in","r",stdin);
	// freopen("qwq.out","w",stdout);
	//in(T);
	T=1;
	while(T--){
		in(n);
		for(int i=1;i<=n;i++) in(a[i]),g[a[i]]=i;
		for(int i=n;i>=1;i--){
			h[i]=g[i];
			swap(g[i],g[a[i]]);
			swap(a[i],a[h[i]]);
			h[i]--;
		}
		m=0;
		for(int i=0;i<64;i++) f[i].reset(),F[i].reset();
		for(int i=0;i<64;i++) f[i][i]=1;
		for(int i=1;i<=n;i++){
			bitset <65> g[65];
			for(int i=0;i<64;i++) g[i]=f[i];
			for(int j=13;j<64;j++) f[j]^=g[j-13];
			for(int j=0;j<64;j++) g[j]=f[j];
			for(int j=7;j<64;j++) f[j-7]^=g[j];
			for(int j=0;j<64;j++) g[j]=f[j];
			for(int j=17;j<64;j++) f[j]^=g[j-17];
			for(int j=0;(1<<(j+1))<=(i&-i)&&m<64;j++) F[m++]=f[j],F[m-1][64]=(h[i]>>j)&1;
		}
		printf("%llu\n",solve());
	}

	return 0;
}
```
