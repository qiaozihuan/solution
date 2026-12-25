### 题意：

对于一张 $n \times m$ 的棋盘，每个位置可以染成黑色或白色。求最后同色行与同色列的个数和是偶数，其他非同色行列的和是奇数的方案数。

### 做法：

首先明显行加列为偶数无解，先判掉。

然后这道题我们肯定是要去对同色行列计数的，不然根本计不了，下列代码算的是同色为奇数的情况，偶数同样是可做的。

首先发现起码要知道行和列的个数，所以我们设 $g(i,j)$ 表示恰好有 $i$ 行 $j$ 列同色的方案数，然后我们可以二项式反演。设 $f(i,j)$ 表示钦定有 $i$ 行 $j$ 列同色的方案数。那么我们有 $g(x,y)=\sum_{i=x}^{n} \sum_{j=y}^{m} f(i,j) \times (-1)^{i-x+j-y} \times \binom{i}{x} \times \binom{j}{y}$，现在我们要对 $x+y$ 为奇数的 $g$ 求和，我们发现求和只与行和列的和有关，于是我们可以把二维的压成一维，我们令 $g_i$ 表示行加列恰好为 $i$ 的方案数，$f_i$ 表示钦定。令 $\sum_{i=0}^{m} h_i \times \binom{m}{i} = [m \bmod 2 = 1]$，可以反演出 $h_i = (-2)^{i-1}$。

$$
\begin{aligned}
ANS &=\sum_{i=0}^{n+m} [i \bmod 2 = 1] \times g_i \\
&= \sum_{i=0}^{n+m} \sum_{j=0}^{i} h_j \times \binom{i}{j} \times g_i \\
&=\sum_{i=0}^{n+m} h_i \times \sum_{j=i}^{n+m} \binom{j}{i} \times g_j \\
&=\sum_{i=0}^{n+m} h_i \times f_i
\end{aligned}
$$

于是这样操作完我们只要快速求出 $f$ 就可以得到答案了。

我们分类讨论一下，令有 $r$ 行，$c$ 列。

- 当 $r=0,c=0$ 时，不是奇数可以直接不算。
- 当 $r>0,c>0$ 时，发现只有一种颜色才可能，于是先选行列，在随便选空位，最后乘上两种颜色，$ANS=2 \times \binom{n}{r} \times \binom{m}{c} \times (-2)^{r+c-1} \times 2^{(n-i) \times (m-j)}$。
- 当 $r>0,c=0$ 时，发现两种颜色都可以选，于是先选行，给他们分配颜色，再选空位，$ANS= (-2)^{r-1} \times \binom{n}{r} \times 2^{(n-r) \times m}$。
- 当 $r=0,c>0$ 时，同上。

这样可以得到 $56$ 分，考虑给第二种情况优化一下。

$$
\begin{aligned}
ANS&= \sum_{i=1}^{n} \sum_{j=1}^{m} 2 \times \binom{n}{i} \times \binom{m}{j} \times (-2)^{i+j-1} \times 2^{(n-i) \times (m-j)} \\
&= \sum_{i=1}^{n} 2 \times \binom{n}{i} \times (-2)^{i-1} \times \sum_{j=1}^{m} (-2)^j \times (2^{n-i})^{m-j} \times \binom{m}{j}
\end{aligned}
$$

仔细观察右边一半，发现上指标和是 $m$ 且存在一个 $\binom{m}{j}$ 的组合数，我们可以联想到二项式定理减掉第 $0$ 项。

$ANS= \sum_{i=1}^{n} 2 \times \binom{n}{i} \times (-2)^{i-1} \times [(-2+2^{n-i})^m -2^{(n-i) \times m}]$

然后直接求三个式子就做完了。

### 代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod=998244353;
const int MAXN=1e6+10;
const int N=1e6;
int fac[MAXN],inv[MAXN];
int ksm(int a,int b){
    int num=1;if(b>=mod-1) b%=(mod-1);
    while(b){
        if(b&1) num=1ll*num*a%mod;
        a=1ll*a*a%mod;b>>=1;
    }return num;
}
int C(int a,int b){
    return 1ll*fac[a]*inv[b]%mod*inv[a-b]%mod;
}
void add(int &x,int y){
    x+=y;if(x>=mod) x-=mod;
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(NULL),cout.tie(NULL);
    int T;cin>>T;fac[0]=inv[0]=1;
    for(int i=1;i<=N;i++) fac[i]=1ll*fac[i-1]*i%mod;
    inv[N]=ksm(fac[N],mod-2);
    for(int i=N-1;i>=1;i--) inv[i]=1ll*inv[i+1]*(i+1)%mod;
    while(T--){
        int n,m;cin>>n>>m;
        if((n+m)&1^1){cout<<0<<'\n';continue;}
        int ans=0;
        for(int i=1;i<=n;i++) add(ans,1ll*C(n,i)*ksm(2,i-1)%mod*((i-1)&1?mod-1:1)%mod*ksm(2,(n-i)*m)%mod*ksm(2,i)%mod);
        for(int i=1;i<=m;i++) add(ans,1ll*C(m,i)*ksm(2,i-1)%mod*((i-1)&1?mod-1:1)%mod*ksm(2,(m-i)*n)%mod*ksm(2,i)%mod);
        for(int i=1;i<=n;i++) add(ans,2ll*C(n,i)*((i-1)&1?mod-1:1)%mod*ksm(2,i-1)%mod*(ksm((ksm(2,n-i)-2+mod)%mod,m)%mod-ksm(2,(n-i)*m)+mod)%mod);
        cout<<(ksm(2,n*m)-ans+mod)%mod<<'\n';
    }
    return 0;
}
