[【UNR #2】黎明前的巧克力](https://uoj.ac/problem/310)

如果一个子集 $S\subseteq [n]$ 的异或和为 $0$ 则会对答案造成 $2^{|S|}$ 的贡献。考虑将这个 $2$ 的贡献拆到每个元素上，考虑集合幂级数，在异或域满足 $x^i\times x^j=x^{i\oplus j}$，则原问题的答案写成生成函数的形式就是 $[x^0]\displaystyle\prod\limits_{i=1}^n(1+2x^{a_i})$。令 $F_i=1+2x^{a_i}$，考虑直接用 FWT 解决，乘积式变成 $\mathrm{IFWT}(\mathrm{FWT}(F_1)\cdot \mathrm{FWT}(F_2)\cdot \mathrm{FWT}(F_n))$，其中 $\cdot$ 表示点乘，但是这样要对每个 $F_i$ 都求出 FWT 数组，无法接受。

考虑 FWT 的定义式，$\hat{F}_j=\displaystyle\sum_{k=0}^{2^V-1}F_k\times (-1)^{|j\cap k|}$。取 $k=0$ 时会对所有 $i$ 造成 $1$ 的贡献，取 $k=a_i$ 时以 $(-1)^{|j\cap k|}$ 系数向 $j$ 作出 $2$ 点贡献，也就是说 $\hat{F}_i$ 中只会有 $-1,3$ 两种数。因此点乘后序列的第 $j$ 位可以被表示成 $(-1)^{c_j} 3^{n-c_j}$ 的形式，考虑如何解出 $c_j$。

考虑 $\mathrm{FWT}(F_i)$ 对位相加之后的和 $G=\mathrm{FWT}(F_1)+\mathrm{FWT}(F_2)+\dots+\mathrm{FWT}(F_n)$，则 $-x_j+3(n-x_j)=G_j$，解出 $x_j=\frac{3n-G_j}{4}$，那么我们只需要得到 $G$ 即可，之所以考虑 $G$ 是因为 FWT 是线性变换，有 $G=\mathrm{FWT}(F_1)+\mathrm{FWT}(F_2)+\dots+\mathrm{FWT}(F_n)=\mathrm{FWT}(F_1+F_2+\dots+F_n)$。于是就做完了，我们计算出 $F_1+F_2+\dots+F_n$ 进行一次 FWT 变换得到 $G$，以此反求出 $c_j$，进而得到点乘后序列的第 $j$ 位是 $(-1)^{c_j}3^{n-c_j}$，再做一遍 IFWT 就行了。

:::success[代码]
```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;
const int mod=998244353;
inline int Mod(int x) { return x<0 ? x+mod : (x>=mod ? x-mod : x); }
inline void adm(int &x,int y) { x=Mod(x+y); }
inline int qmi(ll a,int b=mod-2) { ll res=1; for (;b;b>>=1,a=a*a%mod) if (b&1) res=res*a%mod; return res; } 
const int N=(1<<20)|1;
int m,n,inv; int a[N]; int G[N],c[N],F[N];

void FWT(int f[N], int op)
{
	for (int mid=1;mid<n;mid<<=1)
	{
		for (int i=0;i<n;i+=(mid<<1))
		{
			for (int j=0;j<mid;j++)
			{
				int x=f[i|j], y=f[i|j|mid];
				f[i|j]=Mod(x+y), f[i|j|mid]=Mod(x-y); 
			}
		}
	}
	if (op==1) return;
	for (int i=0;i<n;i++) f[i]=1ll*f[i]*inv%mod;
}

int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	
	cin >> m; 
	for (int i=1;i<=m;i++) cin >> a[i], n=max(n,a[i]);
	int lim=1; while (lim<=n) lim<<=1; n=lim; inv=qmi(n); int inv4=qmi(4);
	for (int i=1;i<=m;i++) G[0]++, G[a[i]]+=2; FWT(G,1);
	for (int i=0;i<n;i++) 
	{
		c[i]=1ll*Mod(3ll*m%mod-G[i])*inv4%mod;
		//cout << i << " " << c[i] << "\n";
		int pw=qmi(3,m-c[i]); F[i]=(c[i]&1) ? mod-pw : pw;
		//cout << F[i] << " ";
	}
	//cout << "\n";
	FWT(F,-1);
	cout << Mod(F[0]-1) << "\n";
	
	return 0;
}
```
:::
