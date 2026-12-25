# Solution

今早模拟赛的题。

既然是模拟赛，肯定要整出点有意思的东西。

## 思路 $1$

考虑维护以 $[l,r]$ 的不降子序列个数。但是这样空间和时间上是 $O(kn^2)$ 的。

下面是几种可能可行的优化方案。
 
1. $n$ 的范围让人想到分块。于是存块内值域为 $[x,y]$ 的不降子序列个数，块内前缀后缀以及块与块间的不下降子序列。但是复杂度为 $O((n+q)k^4)$，不足以通过本题。

2. 考虑使用倍增。存长度为 $2^k$ 的区间内值域为 $[x,y]$ 的不降子序列个数。使用前缀和优化可以做到 $O((n+q)k^2\log n)$。还是不足通过本题。

3. 使用**猫树分治**。这样构建数的时候复杂度还是 $O(n k^2 \log n)$ 的，但是你查询的时候只需要合并一次，所以查询复杂度为 $O(q k^2)$。很显然，瓶颈是后者。

以上都是数据结构做法，但是我没有想到。

## 思路 $2$

考虑动态动态规划（$\text{DDP}$）。设状态为 $dp_{n,k}$ 表示前 $n$ 位，不降子序列的最后一个数是 $k$ 的方案数。那么对 $k \neq a_n$，有 $dp_{n,k}=dp_{n-1,k}$。否则 $dp_{n,k}=dp_{n-1,k}+1+\sum_{i=1}^k dp_{n-1,i}$。第一项表示第 $n$ 位不选，第二项表示 $n$ 是第一个数，第三项表示在之前某个位置之后转移。

这样可以写成一个 $21 \times 21$ 的矩阵。其中你可以认为 $1$ 是 $dp_{n,0}$。那么查询的时候是一段连续的矩阵区间。

这个很容易相当前缀和，复杂度 $O(n k^3)$。只有两个问题：

- 差分性的满足。可以对于每个 $pre$ 求出其逆矩阵。但是这样复杂度也是 $O(n k^3)$，而且常数巨大。所以你考虑 $(AT)^{-1}=T^{-1}A^{-1}$，那么每次求出新来的 $T$ 的逆矩阵。你会发现我们的矩阵本来就很稀疏，所以除了第 $a_n$ 列都不用高斯消元。于是你可以直接构造 $T^{-1}$ 而不是费劲去高斯消元。
- 矩阵乘法。我们有两种矩阵乘法：$AT$ 和 $T^{-1}A^{-1}$。虽然复杂度看似正确但是常数巨大难以通过。但是你考虑到 $T$ 和 $T^{-1}$ 里面绝大多数元素都是 $0$，所以你可以手动跳过不可能产生答案的乘法。比如，如果第二个矩阵的某一列只有一个元素，那么你大可以只用它去乘第一个矩阵中的特定元素。这样事实上做一次矩阵乘法的复杂度是 $O(k^2)$ 的。

然后计算答案。还是类似的，我们要求 $pre_{l-1}^{-1}pre_r$。事实上我们初始矩阵只有 $dp_{0,0}$ 是有值的，所以我们要的也只不过是 $pre_{l-1}^{-1} pre_r$ 中的一行。所以只算这一行即可。做一次矩阵乘法的复杂度也是 $O(k^2)$ 的。

所以你出色的在 $O((n+q)k^2)$ 的复杂度内完成了本题。没有 $\log$。

代码：

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=22+1,MAXM=5e4+10,MOD=1e9+7;
using LL=long long;
LL qpow(LL base,int p) {
	LL ans=1;
	while(p) {
		if(p&1) ans=ans*base%MOD;
		base=base*base%MOD,p>>=1;
	}
	return ans;
}
int n,K,q,a[MAXM];
struct Matrix {int v[MAXN][MAXN];}pre[MAXM],anti[MAXM];
int pmod(int v) {
	if(v<0) v+=MOD;
	if(v>=MOD) v-=MOD;
	return v;
}
Matrix operator *(Matrix A,Matrix B) {
	Matrix res; memset(res.v,0,sizeof(res.v));
	ffor(i,1,K) ffor(j,1,K) ffor(k,1,K) res.v[i][k]=pmod(res.v[i][k]+1ll*A.v[i][j]*B.v[j][k]%MOD);
	return res;
}
int Inv[MAXN];
Matrix Anti_Matrix(Matrix tsk) {
	Matrix res; memset(res.v,0,sizeof(res.v));
	ffor(i,1,K) res.v[i][i]=1;
	ffor(i,1,K) {
		if(!tsk.v[i][i]) {
			ffor(j,i+1,K) if(tsk.v[i][j]) {
				ffor(k,1,K) swap(tsk.v[k][i],tsk.v[k][j]),swap(res.v[k][i],res.v[k][j]);
				break;	
			}
		}
		int inv=qpow(tsk.v[i][i],MOD-2);
		Inv[i]=inv;
		ffor(j,i+1,K) {
			int mul=1ll*tsk.v[i][j]*inv%MOD;
			if(mul) ffor(k,1,K) tsk.v[k][j]=pmod(tsk.v[k][j]-1ll*mul*tsk.v[k][i]%MOD),res.v[k][j]=pmod(res.v[k][j]-1ll*mul*res.v[k][i]%MOD);
		}
	}
	ffor(i,2,K) {
		int inv=Inv[i];
		ffor(j,1,i-1) {
			int mul=1ll*tsk.v[i][j]*inv%MOD;
			if(mul) ffor(k,1,K) tsk.v[k][j]=pmod(tsk.v[k][j]-1ll*mul*tsk.v[k][i]%MOD),res.v[k][j]=pmod(res.v[k][j]-1ll*mul*res.v[k][i]%MOD);
		}
	}
	ffor(i,1,K) {
		int inv=Inv[i];
		ffor(j,1,K) res.v[j][i]=(1ll*res.v[j][i]*inv)%MOD;	
	}
	return res;
}
Matrix mul(Matrix A,Matrix B,int id) { //只有 B 的 id 列比较特别
	Matrix res;
	ffor(i,1,K+1) ffor(j,1,K+1) {
		if(j!=id) res.v[i][j]=A.v[i][j];
		else {
			res.v[i][j]=0;
			ffor(k,1,K+1) res.v[i][j]=pmod(res.v[i][j]+1ll*A.v[i][k]*B.v[k][j]%MOD);
		}
	}
	return res;
}
Matrix Mul(Matrix A,Matrix B,int id) { //只有 A 的 id 列比较特别
	Matrix res;
	ffor(i,1,K+1) ffor(j,1,K+1) {
		res.v[i][j]=(1ll*A.v[i][i]*B.v[i][j])%MOD;
		if(i!=id) res.v[i][j]=pmod(res.v[i][j]+1ll*A.v[i][id]*B.v[id][j]%MOD);
	}
	return res;
}
signed main() {
	//freopen("subsequence.in","r",stdin);
	//freopen("subsequence.out","w",stdout);
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>K,K++; int _2=(MOD+1)/2;
	ffor(i,1,K) pre[0].v[i][i]=anti[0].v[i][i]=1;
	double st=clock();
	ffor(i,1,n) {
		cin>>a[i];
		Matrix nw; memset(nw.v,0,sizeof(nw.v));
		ffor(j,1,K) nw.v[j][j]=1;	
		ffor(j,1,a[i]) nw.v[j][a[i]]=1;
		nw.v[K][a[i]]=1,nw.v[a[i]][a[i]]=2;
		pre[i]=mul(pre[i-1],nw,a[i]);
		ffor(j,1,a[i]-1) nw.v[j][a[i]]=-_2;
		nw.v[K][a[i]]=-_2,nw.v[a[i]][a[i]]=_2;
		anti[i]=Mul(nw,anti[i-1],a[i]);
	}
	// cout<<clock()-st<<'\n';
	cin>>q;
	ffor(i,1,q) {
		int l,r; cin>>l>>r;
		int ans=0;
		ffor(k,1,K) ffor(id,1,K) ans=pmod(ans+1ll*anti[l-1].v[K][id]*pre[r].v[id][k]%MOD);
		cout<<(ans%MOD+MOD)%MOD<<'\n';
	}
	return 0;
}
```

在想到 $O(k^3)$ 的矩阵乘法可以变成 $O(k^2)$ 之前我尝试了很多常数优化。事实证明优化算法比优化常数来的快得多。
