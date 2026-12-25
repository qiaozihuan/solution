模拟赛同学搬的非常好题目，感觉可以写一发题解。

注意到 $n \le 4$，$m$ 也不算大（和加强版相比），那么考虑对着 $m$ 递推。

不妨设 $S_{n,k}$ 是共有 $n$ 个字母，求 $k$ 次方的和的结果。那么首先注意到，对于任意的 $n$，有：

+ $S_{n,0} = n$

+ $S_{n,1} = a_{1}$

+ $S_{n,2} = S_{n,1}^{2} - 2 \times a_{2}$

这三点都是证明的。那么考虑对 $k$ 推广。于是有：（为了方便，下文将 $n$ 个字母代表的值设为 $x_{1} \sim x_{n}$）

$\begin{aligned}
S_{n,k} &= \sum_{i=1}^{n} x_{i}^{k} \\
 &= a_{1} \cdot S_{n,k-1} - \sum_{1 \le i,j \le n,i \ne j} x_{i} x_{j}^{k-1} \\
\end{aligned}$

那么容易想到可以对后面的部分也进行类似的展开过程，最终得到：（以下对于下标大于 $n$ 的 $a_{k}$ 默认为 $0$）

$\begin{aligned}
S_{n,k} &= a_{1} \cdot S_{n,k-1} - a_{2} \cdot S_{n,k-2} + a_{3} \cdot S_{n,k-3} - \cdots + (-1)^{k} \cdot a_{k-1} \cdot S_{n,1} + (-1)^{k+1} \cdot k a_{k} \\
&= \sum_{i=1}^{k-1} a_{i} \cdot S_{n,k-i} + k a_{k}\\
\end{aligned}$

从而你可以轻松求得 $S_{n,m}$，只需递推即可。复杂度为 $O(nm)$。

代码如下：
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=1e5+5,P=1e7+29;
int n,m;
long long a[N],s[N];
inline int qp(long long a,int b,int p){
    long long res(1);
    for(a%=p;b;a=a*a%p,b>>=1) if(b&1) res=res*a%p;
    return res;
}
inline int qp_1(int b){return(b&1)?(-1):(1);}//对-1求幂的方便写法，降低您的复杂度
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin >> n >> m;
    for(int i(1);i<=n;++i) cin >> a[i];
    if(n==1){cout << qp(a[1],m,P);return 0;}
    s[0]=n,s[1]=a[1];
    for(int i(2);i<=m;++i){
        for(int j(1);j<min(i,n+1);++j) s[i]+=(a[j]*s[i-j]%P)*qp_1(j-1),s[i]+=P,s[i]%=P;
        s[i]+=(a[i]*i%P)*qp_1(i-1),s[i]+=P,s[i]%=P;
    }
    cout << s[m];
    return 0;
}
```
