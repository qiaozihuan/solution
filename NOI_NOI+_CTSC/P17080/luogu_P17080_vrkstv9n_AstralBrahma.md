出题人题解。

出的不咋滴，各位轻喷，小的知错了。

# 题解：「Miku $\times$ Nene」共鸣序列

先说暴力，对于 Subtask 1 而言，就是一个简单的递推，直接 $n^2$ 做即可，然后对于 Subtask 2 是留给一些乱搞的做法，可以用数据结构进行一定的优化，或者卡常卡过去。

然后对于 Subtask 3 4，其实就是简单的矩阵快速幂，毕竟看到这种递推的式子，我们肯定要往矩阵快速幂去思考。

---

考虑如何化简式子，注意到我们可以按照天数来进行分类，具体的，我们设 $F_k$ 表示第 $k$ 天能累积的共鸣值，那么有：

$$F_k=\sum_{i=0}^k (pf_i)(qf_{n-i})$$

而我们要求解的答案其实就是 $\sum_{i=0}^n F_i$。

对于 $F_k$，有一个非常裸的转换，注意到 $p,q$ 和 $i$ 是无关的，因此可以直接提出来，有：

$$\begin{aligned} F_k &= \sum_{i=0}^k (pf_i \times q f_{k-i})\\
&= pq\sum_{i=0}^k (f_i \times f_{k-i})
\end{aligned}$$

同样的，将上述式子代入 $\sum_{i=0}^n F_i$ 有：

$$\begin{aligned} \sum_{i=0}^n F_i &=\sum_{i=0}^n pq \sum_{j=0}^i (f_j \times f_{i-j})\\

&= pq \sum_{i=0}^n \sum_{j=0}^i (f_j \times f_{i-j})\\

\end{aligned}$$

因此，$p,q$ 其实是完全无用的，只需要在最后的答案乘上即可。那么我们要思考的部分其实就是 $\sum_{i=0}^n (f_i \times f_{n-i})$，我们不妨令这一部分为 $D_i$;

考虑一些经典的方法，由于我们要求的是一个前缀和，因此不难想到用一个 $S_n$ 表示 $\sum_{i=0}^n D_i$。那么 $S_n$ 很显然是可以由 $D_n$ 和 $S_{n-1}$ 递推出来的。那么我们现在就应该思考 $D_n$ 如何被推导出来。

思考一个最简单的方式，就是直接展开进行对比。因此我们考虑展开 $D_n$ 和 $D_{n-1}$，看一下二者有什么关系。下面为了方便写公式，我们整体向正方向平移一个，即展开 $D_n$ 和 $D_{n+1}$。

$$\begin{aligned} D_{n} &= f_0  f_n &+& f_1  f_{n-1} &+& f_2   f_{n-2} &+ \cdots &+& f_{n-1}   f_1 &+& f_n   f_0\\

D_{n+1}&= f_0   f_{n+1} &+& f_1   f_{n} &+& f_2   f_{n-1} &+ \cdots &+& f_{n-1}  f_2  &+& f_{n}  f_1  &+ f_{n+1}  f_0

\end{aligned}$$

注意到如果说给 $D_n$ 乘上一个 $p$，那么二者做差刚好可以有递推的效果，即：

$$\begin{aligned} p \times D_n  &= p   (f_0  f_n + f_1  f_{n-1} + f_2   f_{n-2} + \cdots + f_{n-1}   f_1 + f_n   f_0)\\

&= f_0  (pf_n) + f_1  (pf_{n-1}) + f_2   (pf_{n-2}) + \cdots + f_{n-1}   (pf_1) + f_n   (pf_0)\\

\end{aligned}$$

然后用 $D_{n+1}-pD_n$，有：

$$\begin{aligned} D_{n+1}-pD_n &= (f_0   f_{n+1} + f_1   f_{n} + f_2   f_{n-1} + \cdots + f_{n-1}  f_2  + f_{n}  f_1  + f_{n+1}  f_0)\\
&\quad - [f_0  (pf_n) + f_1  (pf_{n-1}) + f_2   (pf_{n-2}) + \cdots + f_{n-1}   (pf_1) + f_n   (pf_0)]\\ \\

&= [f_0   (f_{n+1}-pf_n)+f_1  (f_n-pf_{n-1})+f_2   (f_{n-1}-pf_{n-2})+\cdots \\

&\quad +f_{n-1}(f_2-pf_1)] + f_n (f_1-pf_0)+f_{n+1}f_0\\

\\

&= q(\underbrace {f_0f_{n-1}+f_1f_{n-2}+f_2f_{n-3}+\cdots + f_{n-1}f_0}_{D_{n-1}})+f_n(f_1-pf_0)+f_{n+1}f_0\\

&= q D_{n-1}+f_nf_1-f_n(pf_0)+(pf_n+qf_{n-1})f_0\\

&= q D_{n-1}+qf_0f_{n-1}+f_1f_n

\end{aligned}$$

将 $f_0=a,f_1=b$ 代入有：

$$\begin{aligned} D_{n+1}-pD_n&=q D_{n-1}+aqf_{n-1}+bf_n \\

D_{n+1} &= pD_n+qD_{n-1}+bf_n +aqf_{n-1}\\

\iff \quad D_n &=pD_{n-1}+qD_{n-2}+bf_{n-1}+aqf_{n-2}
\end{aligned}$$

那么递推转移就是显然的了。有了这个式子，转移矩阵也是显然的了。考虑我们求解 $S_n$ 需要什么，很显然需要 $S_{n-1},D_{n-1},D_{n-2},f_{n-1},f_{n-2}$，那么有：

$$\begin{bmatrix} S_n \\ D_n \\D_{n-1} \\f_n \\f_{n-1}  \end{bmatrix} = \begin{bmatrix} 1 & p & q & b &aq \\ 0 & p& q& b& aq \\ 0 &1 &0&0&0 \\ 0 & 0& 0& p& q\\0 &0 &0 & 1 &0  \end{bmatrix}\begin{bmatrix} S_{n-1}\\ D_{n-1} \\ D_{n-2}\\ f_{n-1}\\ f_{n-2} \end{bmatrix}$$

直接对着左边的式子进行矩阵快速幂，然后精细实现，可以过 $70$ 分。

:::info[Code]

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ld long double
using namespace std;
const int Mod=998244353;

struct Matrix{
    ll a[5][5],n,m,Mod;
    Matrix(){memset(a,0,sizeof(a));}
    inline void init(ll n1,ll m1,ll Mod1){
        n=n1,m=m1,Mod=Mod1;
        memset(a,0,sizeof(a));
    }
    inline void init_qp(){if (n==m)for (int i=0;i<n;i++)a[i][i]=1;}
    inline Matrix operator *(const Matrix &B)const{
        Matrix C;C.init(n,B.m,Mod);
        for (int i=1;i<=n;i++){
            for (int k=1;k<=m;k++){
                if (!a[i-1][k-1])continue;
                for (int j=1;j<=B.m;j++)if (B.a[k-1][j-1])C.a[i-1][j-1]=(C.a[i-1][j-1]+a[i-1][k-1]*B.a[k-1][j-1]%Mod)%Mod;
            }
        }
        return C;
    }
};
namespace Tool{
    inline Matrix matrix_quick_pow(Matrix a,ll b,ll Mod){
        Matrix res;res.init(5,5,Mod),res.init_qp();
        while (b){
            if (b&1)res=res*a;
            a=a*a;
            b>>=1;
        }
        return res;
    }
}
namespace yixing{
    inline void Main(){
        ll a,b,p,q,n;cin>>a>>b>>p>>q>>n;
        a%=Mod,b%=Mod;
        if (n==0)return cout<<p*q%Mod*a%Mod*a%Mod<<"\n",void();
        if (n==1)return cout<<p*q%Mod*(a*a%Mod+2*a%Mod*b%Mod)%Mod<<"\n",void();
        Matrix A,B;A.init(5,5,Mod),B.init(5,1,Mod);
        A.a[0][0]=A.a[2][1]=A.a[4][3]=1;
        A.a[0][1]=A.a[1][1]=A.a[3][3]=p;
        A.a[0][2]=A.a[1][2]=A.a[3][4]=q;
        A.a[0][3]=A.a[1][3]=b;
        A.a[0][4]=A.a[1][4]=(a*q%Mod);
        B.a[0][0]=(a*a%Mod+2*a%Mod*b%Mod)%Mod,B.a[1][0]=2*a%Mod*b%Mod,B.a[2][0]=a*a%Mod,B.a[3][0]=b,B.a[4][0]=a;
        Matrix ans=Tool::matrix_quick_pow(A,n-1,Mod);
        ans=ans*B;
        cout<<p*q%Mod*ans.a[0][0]%Mod<<"\n";
    }
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    int T;cin>>T;
    while(T--)yixing::Main();
    return 0;
}
```

:::

此处没有卡使用重载运算符的写法，~~因为出题人写的就是重载~~。

此时的时间复杂度是：

$$\cal O(k^3 \log n + k^3 \text{popcount(n)})$$
---

考虑继续优化，有一个比较经典的优化策略，令我们计算的矩阵的长宽为 $k$。很显然，一个矩阵乘上一个矩阵的时间复杂度是 $k^3$ 的，但是一个矩阵乘上一个向量的时间复杂度是 $k^2$ 的。

注意到上方的求解过程中，每次都是两个矩阵相乘，这个其实是不优的。我们考虑直接拿 $B$ 进行操作，因为 $B$ 是一个向量。考虑直接用 $B$ 对着 $A$ 进行左乘，即 $A\times B$，这样就是一个 $k^2$ 的操作。然后 $A\times A$ 仍然保持不变，为 $k^3$。那么此时一次询问的时间复杂度就应该是：

$$\cal O(k^3 \log n + k^2 \text{popcount(n)})$$

但是感觉上来说仍然是过不了的，因为大头仍然没变，仍然有一个 $k^3 \log n$，当 $k=5$ 的时候，这个 $k^3$ 是等于 $125$ 的，然后 $\log n \approx 60$，$\text{popcount(n)}$ 期望为 $30$，单次操作大概是 $8000$，似乎仍然要炸。

回忆初学矩阵的时候，有种矩阵叫做稀疏矩阵，即一个矩阵中 $0$ 的数量很多。然后你再观察一下 $70$ 分不写运算符重载的得分，发现其实时间已经比较逼近 1200ms 了。

思考一下原因。注意到我们的转移矩阵在初始的情况只有 $13$ 个**非零位置**，然后在平方后，并不会变成满矩阵，而是会稳定在这样的一个情况：

$$\begin{bmatrix}
* & * & * & * & * \\
0 & * & * & * & * \\
0 & * & * & * & * \\
0 & 0 & 0 & * & * \\
0 & 0 & 0 & * & *
\end{bmatrix}$$

其中只有 $17$ 个非零位置。如果说我们判掉所有的 $0$，那么一次矩阵乘矩阵的实际有效乘法数只有 $49$ 次。考虑在不做上述优化的前提下，所需的时间会变成我们估计的 $39.2\%$，即大概在 $4.38 \times 10^8$ 这个量级，加上读入的常数，大概能在 1.5s 完成。

然后考虑上述优化带来的效率影响，我们仍然考虑 $\text{popcount(n)} \approx 30$，那么就会在 $4.38\times 10^8$ 这个量级上再少 $22.82\%$，约为 $3.34 \times 10^8$。就堪堪能过了。

此处应该是卡了重载运算符的代码。

:::info[Code]

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int Mod=998244353;
struct Matrix{int a[5][5];};
struct Vec{int a[5];};

namespace Tool{
    inline Matrix mul(Matrix A,Matrix B){
        Matrix C;
        memset(C.a,0,sizeof(C.a));
        for(int i=0;i<5;i++){
           for(int k=0;k<5;k++){
                if(!A.a[i][k])continue;
                ll x=A.a[i][k];
                for(int j=0;j<5;j++)if(B.a[k][j])C.a[i][j]=(C.a[i][j]+x*B.a[k][j])%Mod;
            }
        }
        return C;
    }
    inline Vec mul(Matrix A,Vec B){
        Vec C;
        for(int i=0;i<5;i++){
            ll s=0;
            for(int k=0;k<5;k++)if (B.a[k])s+=1ll*A.a[i][k]*B.a[k];
            C.a[i]=s%Mod;
        }
        return C;
    }
}

namespace yixing{
    inline void Main(){
        ll aa,bb,pp,qq,n;cin>>aa>>bb>>pp>>qq>>n;
        int a=aa%Mod,b=bb%Mod,p=pp%Mod,q=qq%Mod;
        if (n==0)return cout<<1ll*p*q%Mod*a%Mod*a%Mod<<'\n',void();
        Matrix A;
        memset(A.a,0,sizeof(A.a));
        A.a[0][0]=A.a[2][1]=A.a[4][3]=1;
        A.a[0][1]=A.a[1][1]=A.a[3][3]=p;
        A.a[0][2]=A.a[1][2]=A.a[3][4]=q;
        A.a[0][3]=A.a[1][3]=b;
        A.a[0][4]=A.a[1][4]=1ll*a*q%Mod;
        Vec B;
        B.a[0]=(1ll*a*a+2ll*a*b)%Mod;
        B.a[1]=2ll*a*b%Mod;
        B.a[2]=1ll*a*a%Mod;
        B.a[3]=b;
        B.a[4]=a;
        n--;
        while(n){
            if(n&1)B=Tool::mul(A,B);
            n>>=1;
            if(n)A=Tool::mul(A,A);
        }
        cout<<1ll*p*q%Mod*B.a[0]%Mod<<'\n';
    }
}

int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    int T;cin>>T;
    while(T--)yixing::Main();
    return 0;
}   
```

:::

---

题外话：其实这道题可以用生成函数然后直接线性递推快速幂做，如果会 Bostan-mori 的话也是裸题，但是这两个并不在提高组的大纲内部，而矩阵快速幂是在的。
