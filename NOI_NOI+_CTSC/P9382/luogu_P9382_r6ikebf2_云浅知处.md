题目的约束相当于：对每个 $1\le i,j\le n$，都有
$$
\sum_{k=1}^na_{i,k}b_{k,j}=a_{i,j}b_{i,j}
$$
发现 $b$ 的每一列是独立的。这里加法可以看作 xor。

依次考虑每一列，如果当前在第 $p$ 列，那么有以下方程组：
$$
\sum_{k=1}^na_{i,k}b_{k,p}=a_{i,p}b_{i,p}
$$
其中 $i=1,2,\cdots,n$。移项就可以得到一个右侧常数均为 $0$ 的方程组，其系数矩阵形如
$$
\begin{bmatrix}
a_{1,1}-a_{1,p}&a_{1,2}&\cdots&a_{1,n}\\
a_{2,1}&a_{2,2}-a_{2,p}&\cdots&a_{2,n}\\
\vdots&\vdots&\ddots&\vdots\\
a_{n,1}&a_{n,2}&\cdots&a_{n,n}-a_{n,p}
\end{bmatrix}
$$
这里减法也是 xor。然后由于 $a$ 是随机的，可以证明这样的矩阵自由元很少。

>$(n-1) \times n$ 矩阵秩为 $n-1-k$ 的概率可以这样估计，考虑这些向量都在对应的空间中的概率为 $\frac{1}{2^{kn}}$，而这样的空间数量和零空间数量相同，后者可以用零空间的任意张成组来简单估计上界为 $\binom{2^n}{k}$，因此是 $O(\frac{1}{k!})$ 级别的。

那么每一行解数很少，可以暴力处理出所有解。

还需要满足恰好有 $k$ 个 $1$，那么背包即可。使用 bitset 优化消元，复杂度 $O(\frac{n^4}{w})$。

```cpp
#include<bits/stdc++.h>

#define ll long long
#define fi first
#define se second
#define mk make_pair

using namespace std;

inline int read(){
	int x=0,f=1;char c=getchar();
	for(;(c<'0'||c>'9');c=getchar()){if(c=='-')f=-1;}
	for(;(c>='0'&&c<='9');c=getchar())x=x*10+(c&15);
	return x*f;
}
const int N=205;
#define bs bitset<N> 

vector<bs>getSol(vector<bs>A,int n){
	auto Gauss=[&](vector<bs>&f,int n){
		vector<bs>w(n+1);
		for(int i=1;i<=n;i++){
			for(int j=1;j<=n;j++)if(f[i][j]){
				if(!w[j][j]){w[j]=f[i];break;}
				f[i]^=w[j];
			}
		}
		for(int i=1;i<=n;i++)if(w[i][i]){
			for(int j=1;j<i;j++)if(w[j][i])w[j]^=w[i];
		}
		f=w;
	};
	
	Gauss(A,n);vector<int>pos;
	for(int i=1;i<=n;i++)if(A[i][i]==0)pos.emplace_back(i);
	int V=pos.size();
	vector<bs>Res;
	for(int S=0;S<(1<<V);S++){
		vector<bs>F(V);
		vector<int>ans(n+V+1,0);bs B;
		for(int j=0;j<V;j++)F[j][pos[j]]=1,ans[n+j+1]=((S>>j)&1);
		auto tA=A;
		for(int j=0;j<V;j++)for(int i=1;i<=n;i++)if(A[i][pos[j]])A[i]^=F[j],ans[i]^=ans[n+j+1];
		for(int i=1;i<=n;i++)if(A[i][i])B[i]=ans[i];
		for(int j=0;j<V;j++)B[pos[j]]=ans[n+j+1];
		Res.emplace_back(B);
		A=tA;
	}
	return Res;
}

bitset<N*N>dp[N];
void ins(int i,int x){dp[i]|=(dp[i-1]<<x);}

void solve(){
	int n=read();int k=read();
	vector<bs>A(n+1);
	for(int i=1;i<=n;i++)for(int j=1;j<=n;j++)A[i][j]=read();
	
	dp[0][0]=1;
	vector<vector<bs> >W(n+1);
	for(int p=1;p<=n;p++){
		vector<bs>B(n+1);
		for(int i=1;i<=n;i++)B[i]=A[i];
		for(int i=1;i<=n;i++)B[i][i]=(B[i][i]^A[i][p]);
		W[p]=getSol(B,n);
		for(auto t:W[p])ins(p,t.count());
	}
	if(dp[n][k]!=1)return puts("-1"),void();
	puts("1");
	
	vector<bs>Ans(n+1);
	function<void(int,int)>getans=[&](int i,int j){
		if(i==0)return ;
		for(auto t:W[i]){
			int cnt=t.count();
			if(cnt<=j&&dp[i-1][j-cnt]){
				for(int p=1;p<=n;p++)Ans[p][i]=t[p];
				getans(i-1,j-cnt);return ;
			}
		}
	};
	getans(n,k);
	for(int i=1;i<=n;i++)for(int j=1;j<=n;j++)cout<<Ans[i][j]<<" \n"[j==n];
}

signed main(void){

	solve();

	return 0;
}
```
