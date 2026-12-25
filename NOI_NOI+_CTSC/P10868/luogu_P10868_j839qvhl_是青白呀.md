用线性性拆期望，那么每个点的坐标对最终答案的贡献都会带一个系数 $k_i$。

考虑 dp 求系数。设 $dp_{i,j}$ 表示左边有 $i$ 个点，右边有 $j$ 个点的贡献。首先有 $dp_{0,0}=1$，转移时枚举下一步删掉的是哪两个点，有：

$$
\begin{aligned}
dp_{i,j}&=\frac{i-1}{i+j}dp_{i-1,j}+\frac 12 \frac 1{i+j}dp_{i-1,j}+\frac{j-1}{i+j}dp_{i,j-1}+\frac 12\frac 1{i+j}dp_{i,j-1}\\
&=\frac{i-\frac12}{i+j}dp_{i-1,j}+\frac{j-\frac12}{i+j}dp_{i,j-1}\\
(i+j)!dp_{i,j}&=(i-\frac12)(i+j-1)!dp_{i-1,j}+(j-\frac12)(i+j-1)!dp_{i,j-1}\\
\end{aligned}
$$

不妨设 $f_{i,j}=(i+j)!dp_{i,j}$，有 $f_{i,j}=(i-\frac12)f_{i-1,j}+(j-\frac12)f_{i,j-1}$。

这是一个经典的网格图优化形式，等价于一个带权路径和问题：一条路径从 $(i-1,j)$ 走到 $(i,j)$，会乘上一个权值 $i-\frac12$，从 $(i,j-1)$ 走到 $(i,j)$，会乘上一个权值 $j-\frac12$，所有路径初始权值均为 $1$，$f_{i,j}$ 就表示从 $(0,0)$ 走到 $(i,j)$ 的所有路径的权值和。

不难发现从 $(0,0)$ 到 $(i,j)$ 的所有路径权值均为 $\prod_{x=1}^i(x-\frac12)\prod_{y=1}^j(y-\frac12)$，总合法路径数量为 $\binom{i+j}{i}$。于是预处理 $\prod_{x=1}^i(x-\frac12)$ 之后，$f$ 和 $dp$ 都可以 $O(1)$ 求了。复杂度瓶颈在预处理阶乘逆元，为 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define rep(i,j,k) for(int i=j;i<=k;i++)
#define repp(i,j,k) for(int i=j;i>=k;i--)
#define ls(x) (x<<1)
#define rs(x) ((x<<1)|1)
#define mp make_pair
#define sec second
#define fir first
#define pii pair<int,int>
#define lowbit(i) i&-i
#define int long long
#define qingbai 666
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
const int N=1e6+5,M=6,S=(1<<15)+5,inf=(ll)8e18+7,mo=998244353;
const double eps=1e-8;
void read(int &p){
	int x=0,w=1;
	char ch=0;
	while(!isdigit(ch)){
		if(ch=='-')w=-1;
		ch=getchar();
	}
	while(isdigit(ch)){
		x=(x<<1)+(x<<3)+ch-'0';
		ch=getchar();
	}
	p=x*w;
}
int n,a[N];
int jc[N],qj[N],val[N];
int quick_power(int base,int x){
    int res=1;
    while(x){
        if(x&1)res*=base,res%=mo;
        base*=base,base%=mo;
        x>>=1;
    }
    return res;
}
int C(int x,int y){
    if(x<y)return 0;
    return jc[x]*qj[y]%mo*qj[x-y]%mo;
}
int inv2;
signed main(){
    read(n),inv2=quick_power(2,mo-2);
    rep(i,1,n)
        read(a[i]);
    jc[0]=qj[0]=val[0]=1;
    rep(i,1,n){
        val[i]=val[i-1]*(i-inv2+mo)%mo;
        jc[i]=jc[i-1]*i%mo;
        qj[i]=quick_power(jc[i],mo-2);
    }
    int ans=0;
    rep(i,1,n){
        int le=i-1,ri=n-i;
        int k=val[le]*val[ri]%mo*C(le+ri,le)%mo*qj[le+ri]%mo;
        ans+=k*a[i]%mo,ans%=mo;
    }
    printf("%lld\n",ans);
    return 0;
}
```
