设 $f_{i,j}^k$ 表示初始在字符 $i$，输完 $k$ 个单词后在停字符 $j$ 的最小时间。

$f^1$ 是容易求出的，答案是 $\min f^k$。

显然有 $\displaystyle f_{i,j}^k=\min_{p,q} f_{i,p}^k+d(p,q)+f_{q,j}^{k-x}$。

转移式给出了一个通过 $f^x,f^y$  求出 $f^{x+y}$ 的方法，套上个快速幂状物就可以了。

但转移和普通的 $\min+$ 矩阵乘法不一样，正确性并不显然。

通过暴力展开推式子肯定是可以证明有结合律的，这里讲个直观的理解方式：

将字符看作点，输入一个单词看作距离为 $1$ 的边，单词间的移动看作距离为 $0$ 的边。

题目相当于找一条长度为 $k$ 的路径使得耗时最小，经典做法是构建出走 $1$ 距离的转移矩阵 $A$，求 $\min+$ 矩阵乘法下的 $A^k$。

而转移式相当于每次都重新构建了 $A$。这也说明了完全可以提前构建好 $A$ 做到 $\mathcal O(\sum |s|+|\Sigma|^3\log k)$，而不是下面我写的 $\mathcal O(\sum |s|+|\Sigma|^4\log k)$（$\Sigma$ 为字符集）。

```cpp
#include<bits/stdc++.h>
#define rep(i) for(int i=0;i<26;i++)
using namespace std;int n,k,X[26],Y[26];string s[100005];
int d(int i,int j){return abs(X[i]-X[j])+abs(Y[i]-Y[j]);}
struct Mat{
	long long a[26][26];void operator*=(Mat x){
		Mat v;rep(i) rep(j){v.a[i][j]=1e18;rep(p) rep(q)
			v.a[i][j]=min(v.a[i][j],a[i][p]+x.a[q][j]+d(p,q));}*this=v;
	}
}f,A;
int main(){
	scanf("%d%d",&n,&k),memset(f.a,0x3f,5408);
	for(int i=0;i<n;cin>>s[i++]);scanf("\n\r");for(int i=0,j;i<3;i++)
		{getline(cin,s[n]),j=0;for(int p:s[n]) p^32?X[p-=97]=i,Y[p]=j++:j++;}
	for(int i=0,q,w;i<n;i++){auto A=f.a[q=s[i][w=0]-97];
		for(int p:s[i]) w+=d(p-=97,q),q=p;A[q]=min(A[q],1ll*w);}
	for(A=f,k--;k;k&1?A*=f,0:0,f*=f,k>>=1);auto ans=1ll<<60;
	rep(i) rep(j) ans=min(ans,A.a[i][j]);printf("%lld",ans);
	return 0;
}
```
