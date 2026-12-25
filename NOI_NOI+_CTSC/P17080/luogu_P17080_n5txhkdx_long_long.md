~~出题人卡时间卡了滚木。~~

尝试一下可以发现 $f_if_j$ 分开不好处理，那我们不如就把它们合在一起处理。

这种东西看起来不是直接算的，写成一个递推式比较好，令 $S_n=\sum_{0\le i,j,\,i+j\le n}f_if_j$，那么有 $S_n=S_{n-1}+\sum_{0\le i,j,\,i+j=n}f_if_j$。看起来仍然不好算，那么我们再令 $A_n=\sum_{0\le i,j,\,i+j=n}f_if_j$，去找一下 $A$ 的递推式。

我们列几项观察：

$A_3=f_0f_3+f_1f_2+f_2f_1+f_3f_0$

$A_4=f_0f_4+f_1f_3+f_2f_2+f_3f_1+f_4f_0$

$A_5=f_0f_5+f_1f_4+f_2f_3+f_3f_2+f_4f_1+f_5f_0$

我们发现，对于 $A_3,A_4,A_5$ 的前 $4$ 项的和（记作 $B_3,B_4,B_5$），满足 $B_5=pB_4+qB_3$，易想象出对于任意的 $A_{n-2},A_{n-1},A_n$ 的前 $n-1$ 项都是成立的，而剩下来的 $3$ 项中一定都有 $f_0,f_1$，因此也容易计算。

于是我们就有：

$\begin{cases}f_0=a
\\f_1=b
\\A_0=S_0=a^2
\\A_1=2ab
\\f_n=pf_{n-1}+qf_{n-2}
\\A_n=pA_{n-1}+qA_{n-2}+f_0f_n+(f_1-pf_0)f_{n-1}
\\S_n=S_{n-1}+A_n
\end{cases}$

然后就是列矩阵了，列出来是这样的：

$\begin{bmatrix}
S_{n-1}&A_{n-1}&A_{n-2}&f_n&f_{n-1}\\
\end{bmatrix}\begin{bmatrix}
1&0&0&0&0\\
p&p&1&0&0\\
q&q&0&0&0\\
a&a&0&p&1\\
b-pa&b-pa&0&q&0
\end{bmatrix}=\begin{bmatrix}
S_n&A_n&A_{n-1}&f_{n+1}&f_n\\
\end{bmatrix}$

交上去发现 T 了，不过我们只需要把矩阵乘法中 $k$ 的循环放在外面，然后加上两行非 0 的判定就可以 A。

好久没贴代码了，贴一下：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define mod 998244353
#define L 5
struct Matrix{
	int M[L][L];
	void clear(){
		memset(M,0,sizeof(M));
	}
	void reset(){
		clear();
		for(int i=0;i<L;i++)M[i][i]=1;
	}
	Matrix friend operator*(const Matrix &A,const Matrix &B){
		Matrix Ans;
		Ans.clear();
		for(int k=0;k<L;k++)
			for(int i=0;i<L;i++){
				if(!A.M[i][k])continue;
				for(int j=0;j<L;j++){
					if(!B.M[k][j])continue;
					Ans.M[i][j]=(Ans.M[i][j]+A.M[i][k]*B.M[k][j])%mod;
				}
			}
		return Ans;
	}
}A,B;
Matrix expow(Matrix T,int P){
	Matrix R;
	R.reset();
	while(P){
		if(P&1)R=R*T;
		T=T*T,P>>=1;
	}
	return R;
}
void solve(){
	int a,b,p,q,n;cin>>a>>b>>p>>q>>n;
	A.M[0][0]=(a*a+2*a*b)%mod;
	A.M[0][1]=(2*a*b)%mod;
	A.M[0][2]=(a*a)%mod;
	A.M[0][3]=(p*b+q*a)%mod;
	A.M[0][4]=b;
	B.M[0][0]=1;
	B.M[1][0]=B.M[1][1]=p;B.M[1][2]=1;
	B.M[2][0]=B.M[2][1]=q;
	B.M[3][0]=B.M[3][1]=a;B.M[3][3]=p;B.M[3][4]=1;
	B.M[4][0]=B.M[4][1]=((b-p*a)%mod+mod)%mod;B.M[4][3]=q;
	A=A*expow(B,n-1);
	cout<<p*q%mod*A.M[0][0]%mod<<'\n';
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);
	int T;cin>>T;while(T--)solve();
	return 0;
}
```
