### [P9510 『STA - R3』高维立方体](https://www.luogu.com.cn/problem/P9510)
[更多关于斐波那契数列的知识](https://www.cnblogs.com/Ishar-zdl/p/18259983)\
设 $f_i$ 表示斐波那契数列的第 $i$ 项。

引理一：$\sum_{i=1}^{n}f^2_i=f_nf_{n+1}$\
证明：显然 $\sum_{i=1}^{n}f^2_i=f_nf_{n+1}$ 对于 $n=3$ 成立，假设该引理对于 $n=k$ 成立，对于 $n=k+1$，有 
$$
\begin{aligned}
\sum_{i=1}^{k+1}f^2_i&=\sum_{i=1}^{k}f^2_i+f^2_{k+1}\\
&=f_{k}f_{k+1}+f^2_{k+1}\\
&=f_{k+1}f_{k+2}
\end{aligned}
$$
即 $\sum_{i=1}^{n}f^2_i=f_nf_{n+1}$，证毕。

简单整理下所求式子，得 $\sum_{i=1}^n(f_if_{i-1}f_{i-2}+f^3_i)+f_nf_{n+1}$\
对于 $\sum_{i=1}^n f_if_{i-1}f_{i-2}$，有
$$
\begin{aligned}
\sum_{i=1}^n f_if_{i-1}f_{i-2}&=\sum_{i=1}^n f_if_{i-1}(f_i-f_{i-1})\\
&=\sum_{i=1}^{n}f^2_if_{i-1}-f_if^2_{i-1}\\
&=f^2_nf_{n-1}-f_nf^2_{n-1}+f^2_{n-1}f_{n-2}-f_{n-1}f^2_{n-2}+\cdots+f^2_1f_0-f_1f^2_0\\
&=f^2_nf_{n-1}-(f_{n-1}+f_{n-2})f^2_{n-1}+f^2_{n-1}f_{n-2}-(f_{n-2}+f_{n-3})f^2_{n-2}+\cdots +0-0\\
&=f^2_nf_{n-1}-f^3_{n-1}-f^3_{n-2}-\cdots -0\\
&=f^2_nf_{n-1}-\sum_{i=1}^{n-1}f^3_i
\end{aligned}
$$
故答案可以整理为
$$
\begin{aligned}
\sum_{i=1}^n(f_if_{i-1}f_{i-2}+f^3_i)+f_nf_{n+1}&=f^2_nf_{n-1}-\sum_{i=1}^{n-1}f^3_i+\sum_{i=1}^{n}f^3_i+f_nf_{n+1}\\
&=f^2_nf_{n-1}+f^3_n+f_nf_{n+1}\\
&=f^2_nf_{n+1}+f_nf_{n+1}
\end{aligned}
$$
直接矩阵快速幂即可。\
另外，这题也可以数形结合，用立方体的体积表示乘积，发现所有的 $f_if_{i-1}f_{i-2}$ 和 $f^3_i$ 可以互补成一个长宽高为 $f_{n+1},f_n,f_n$ 的立方体，同样可以得出答案。
```cpp
#include<bits/stdc++.h>
#define int long long
#define ll long long
#define int long long
int mod;
using namespace std;
inline int read(){
    int x=0,f=1;char ch=getchar();
    for(;ch<'0'||ch>'9';ch=getchar())if(ch=='-')f=-1;
    for(;ch>='0'&&ch<='9';ch=getchar())x=(x<<1)+(x<<3)+(ch^48);
    return x*f;
}
inline int mo(int x){return x>=1e9?x%mod:x;}
struct mt{
    ll a[2][2];
    mt(){memset(a,0,sizeof a);}
    mt operator*(const mt&b)const{
        mt res;
        for(int i=0;i<=1;++i)
        	for(int k=0;k<=1;++k){
        		int zc=a[i][k];
            	for(int j=0;j<=1;++j)
                	res.a[i][j]=mo(res.a[i][j]+zc*b.a[k][j]);
        	}
        return res;
    }
}ans,base;
inline int qpow(int b){
	b--;
    ans.a[0][0]=0,ans.a[0][1]=1;
    base.a[0][1]=base.a[1][0]=base.a[1][1]=1;
    base.a[0][0]=0;
    while(b){
        if(b&1)ans=ans*base;
        base=base*base;b>>=1;
    }
    return ans.a[0][1];
}
signed main(){
	// freopen("in.in","r",stdin);freopen("out.out","w",stdout);
	int T=read();
	while(T--){
		int n=read();mod=read();
		int a=qpow(n),b=ans.a[0][0]+a;
		std::cout<<(a*a%mod*b%mod+b*a%mod)%mod<<'\n';
	}
}
```
