# Solution

根据期望的线性性，我们只需要计算最后每个位置有标记的概率。

分类讨论区间 $[l,r]$，其父区间 $[L,R]$，以及修改区间 $[x,y]$ 产生的影响。

1. 如果 $[x,y] \cap [L,R] = \varnothing$ 或 $[L,R] \subseteq[x,y]$则不会有任何影响。
2. 如果 $[l,r] \subseteq [x,y]$，且 $[L,R] \not \subseteq [x,y]$，那么 $[l,r]$ 所有父区间的标记全部被清空，且 $[l,r]$ 被打上标记。
3. 如果 $[l,r] \cap [x,y] \neq \varnothing$，且 $[l,r] \not \subseteq [x,y]$，那么 $[l,r]$ 和所有父区间的标记全部被清空。
4. 如果 $[l,r] \cap [x,y] = \varnothing$，且 $[x,y] \cap [L,R] \neq \varnothing$，则 $[l,r]$ 所有父节点的标记被全部清空，并且 $[l,r]$ 被下传标记（如果存在）。

因此我们眼中状态很少：都没标记，$[l,r]$ 有标记，$[l,r]$ 没有标记但是某个祖先有标记。

这样得到了一个 $3 \times 3$ 的矩阵，可以使用矩阵快速幂优化。

```cpp
#include<bits/stdc++.h>
#define int long long 
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2e5+10,MOD=998244353;
int n,k,ans,inv;
int qpow(int base,int p) {
	int ans=1;
	while(p) {
		if(p&1) ans=ans*base%MOD;
		base=base*base%MOD,p>>=1;	
	}
	return ans;
}
struct Matrix {
	int v[3][3];	
};
Matrix operator *(Matrix A,Matrix B) {
	Matrix res;
	memset(res.v,0,sizeof(res.v));
	ffor(i,0,2) ffor(j,0,2) ffor(k,0,2) res.v[i][k]=(res.v[i][k]+A.v[i][j]*B.v[j][k])%MOD;
	return res;	
}
Matrix operator ^(Matrix A,int p) {
	Matrix res;
	ffor(i,0,2) ffor(j,0,2) res.v[i][j]=(i==j);
	while(p) {
		if(p&1) res=res*A;
		A=A*A,p>>=1;
	}
	return res;
}
void build(int l,int r,int L,int R) {
	Matrix trans;
	ffor(i,0,2) ffor(j,0,2) trans.v[i][j]=0;
	int cnt=((L-1)*L/2+(n-R)*(n-R+1)/2)%MOD;
	ffor(i,0,2) trans.v[i][i]=cnt*inv%MOD;
	cnt=(l*(n-r+1)-L*(n-R+1))%MOD;
	ffor(j,0,2) trans.v[j][1]=(trans.v[j][1]+cnt*inv)%MOD;
	cnt=(n*(n+1)/2-(l-1)*l/2-(n-r)*(n-r+1)/2-l*(n-r+1))%MOD;
	ffor(j,0,2) trans.v[j][0]=(trans.v[j][0]+cnt*inv)%MOD;
	cnt=L*(n-R+1)%MOD;
	trans.v[0][2]=(trans.v[0][2]+cnt*inv)%MOD,trans.v[1][1]=(trans.v[1][1]+cnt*inv)%MOD,trans.v[2][2]=(trans.v[2][2]+cnt*inv)%MOD;
	cnt=((l-1)*l/2+(n-r)*(n-r+1)/2-(L-1)*L/2-(n-R)*(n-R+1)/2)%MOD;
	trans.v[0][0]=(trans.v[0][0]+cnt*inv)%MOD,trans.v[1][1]=(trans.v[1][1]+cnt*inv)%MOD,trans.v[2][1]=(trans.v[2][1]+cnt*inv)%MOD;
	trans=trans^k;
	ans=(ans+trans.v[0][1])%MOD;
	if(l==r) return ;	
	int p;
	cin>>p;
	build(l,p,l,r),build(p+1,r,l,r); 
	return ;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>k,inv=qpow(n*(n+1)/2%MOD,MOD-2);
	build(1,n,1,n+1);
	cout<<(ans%MOD+MOD)%MOD;
	return 0;
}
``
