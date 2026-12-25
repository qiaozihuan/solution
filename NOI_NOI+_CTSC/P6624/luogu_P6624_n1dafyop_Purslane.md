# Solution

首先，考虑莫比乌斯反演，得到：

$$
\begin{aligned}
\sum_{T} (\sum_{e \in T} w_e) \gcd_{e \in T}( w_e) & = \sum_{d=1}^V d \sum_{T} (\sum_{e \in T} w_e) [\gcd_{e \in T}( w_e)=d] \\
&= \sum_{d=1}^V d \sum_{t=1}^V \mu(t) f(dt) \\
&= \sum_{i=1}^V f(i) (\mu \times Id)(i) \\
&= \sum_{i=1}^V f(i) \varphi(i)
\end{aligned}
$$

其中，$f(x)$ 表示只考虑所有边权为 $x$ 的整数倍的边，其所有生成树的边权和的和。

考虑矩阵树定理求的是所有生成树边权积的和。如何把转化为边权和的和？

> 写给自己的：如果仅求生成树的个数，可以把重边的数量当做这条边的边权。于是就把不同形式的矩阵树定理统一了。

下面一步操作是我想不到的。考虑一次函数 $h_i(x) = w_i x +1$。那么得到

$$[x]\prod_{i=1}^m h_i(x) = \sum_{i=1}^m w_i$$

利用基本的多项式，我们实现了加与和之间的转化。

那么我们只需要把 $w_ex+1$ 当做边 $e$ 的边权，套用矩阵树定理。

不过还有一个问题：再求行列式的时候，我们利用了“逆元操作”，然而一般意义下一次多项式的逆元是一个无穷级数，很显然无法在本题中套用。但是容易发现，我们只需要求出这些多项式的积对 $x^2$ 取模的结果。

一个一次函数 $ax+b$ 在模 $x^2$ 意义下的逆元是 $\dfrac{-ax+b}{b^2}$。特别地，当 $b=0$ 的时候我们认为它没有逆元。

本质上你定义了一个“数对”$(a,b)$ 满足这样的性质：

$(a_1,b_1) \pm (a_2,b_2) = (a_1 \pm b_1,a_2 \pm b_2)$，$(a_1,b_1) \times (a_2,b_2) = (a_1 b_2 + a_2 b_1 , b_1 b_2)$ 以及 $\dfrac{1}{(a,b)} = (-\dfrac{a}{b^2},\dfrac{1}{b})$。我们刚才就是在这个数对的域中求行列式的值。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MOD=998244353,MAXN=30+5,MAXV=160000+10;
int n,m,ans,phi[MAXV],flg[MAXV];
vector<int> pr;
void init(int Mx) {
	phi[1]=1;
	ffor(i,2,Mx) {
		if(!flg[i]) phi[i]=i-1,pr.push_back(i);
		for(auto v:pr) {
			if(i*v>Mx) break ;
			flg[i*v]=1;
			if(i%v==0) {phi[i*v]=phi[i]*v;break ;}
			phi[i*v]=phi[i]*(v-1);
		}
	}
	return ;
}
vector<pair<int,int>> ed[MAXV];
struct Pair {int a,b;}mat[MAXN][MAXN];
int qpow(int base,int p) {
	int ans=1;
	while(p) {
		if(p&1) ans=ans*base%MOD;
		base=base*base%MOD,p>>=1;
	}
	return ans;
}
Pair inv(Pair v) {
	int _inv=qpow(v.b,MOD-2);
	return {-v.a*_inv%MOD*_inv%MOD,_inv};	
}
Pair operator +(Pair A,Pair B) {return {(A.a+B.a)%MOD,(A.b+B.b)%MOD};}
Pair operator -(Pair A,Pair B) {return {(A.a-B.a)%MOD,(A.b-B.b)%MOD};}
Pair operator *(Pair A,Pair B) {return {(A.a*B.b+B.a*A.b)%MOD,A.b*B.b%MOD};}
Pair operator /(Pair A,Pair B) {assert(((A*inv(B))*B-A).a==0&&((A*inv(B))*B-A).b==0); return A*inv(B);}
int solve() {
	Pair ans={0,1};
	ffor(i,1,n-1) {
		if(mat[i][i].b==0) {
			ffor(j,i+1,n-1) if(mat[j][i].b) {
				swap(mat[i],mat[j]),ans.b=-ans.b;
				break ;
			}
			if(mat[i][i].b==0) return 0;
		}
		ffor(j,i+1,n-1) if(mat[j][i].a||mat[j][i].b) {
			Pair mul=mat[j][i]/mat[i][i];
			ffor(k,i,n-1) mat[j][k]=(mat[j][k]-(mat[i][k]*mul));
		}
	}
	ffor(i,1,n-1) ans=ans*mat[i][i];
	return ans.a;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	ffor(i,1,m) {
		int u,v,w;
		cin>>u>>v>>w;
		ed[w].push_back({u,v});	
	}
	init(160000);
	ffor(i,1,160000) {
		vector<pair<pair<int,int>,int>> vc;
		ffor(j,1,160000/i) for(auto pr:ed[i*j]) vc.push_back({pr,i*j});
		if(vc.size()>=n-1) {
			memset(mat,0,sizeof(mat));
			for(auto id:vc) mat[id.first.first][id.first.second]=mat[id.first.second][id.first.first]={-id.second,-1},mat[id.first.first][id.first.first]=mat[id.first.first][id.first.first]+Pair{id.second,1},mat[id.first.second][id.first.second]=mat[id.first.second][id.first.second]+Pair{id.second,1};	
			ans=(ans+phi[i]*solve())%MOD;
		}
	}
	cout<<(ans%MOD+MOD)%MOD;
	return 0;
}
```

注意：所谓的“度数矩阵”更加准确的说应该是“所有临边边权之和”。
