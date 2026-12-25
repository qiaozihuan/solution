鲜花：看不懂楼下题解，所以给一个目前全网最优解。（大嘘）

---

注意到，对于给定 $n$ 和位置 $p$，检索到它的路径是唯一的。设右走了 $a_p$ 次，左走了 $b_p$ 次，则方案数

$$\dfrac{(K-1)!}{(K-1-a_p)!} \cdot \dfrac{(N-K)!}{(N-K-b_p)!} \cdot (N-1-a_p-b_p)!$$

答案就是对所有 $p$ 求和，得到

$$\sum\limits_{p=1}^n \dfrac{(K-1)!}{(K-1-a_p)!} \cdot \dfrac{(N-K)!}{(N-K-b_p)!} \cdot (N-1-a_p-b_p)!$$

简单整理：

$$(K-1)!(N-K)! \sum\limits_{p=1}^n \binom{N-1-a_p-b_p}{K-1-a_p}$$

得到了 $\mathcal O(TN)$ 的式子。

---

> 根据二项式定理，$\binom{n}{k}$ 是 $(1+x)^n$ 中 $x^k$ 的系数。

令 $d_p=a_p+b_p$ 为 $p$ 的深度。我们发现原式为

$$f_N(x)=\sum\limits_{p=1}^N x^{a_p} (1+x)^{N-1-d_p}$$

中 $x^{K-1}$ 的系数（乘上 $(K-1)!(N-K)!$ 即为答案）。那怎么预处理呢？

考虑设 $g_N(x)$ 为长度为 $N$ 的子树的多项式：

$$g_N(x) = \sum\limits_{p \in \text{Tree}(N)} x^{a_p}(1+x)^{h_N-d_p}$$

其中 $h_N$ 为树的高度 $\lfloor \log_2 N \rfloor$。怎么求解？

+ 考虑根结点，$a=d=0$，所以贡献为 $(1+x)^{h_N}$；
+ 左子树，$a$ 不变，$d$ 变大 $1$，所以贡献为

$$g_{L}(x) \cdot (1+x)^{h_N-h_L-1}$$

+ 右子树，$a$ 变大 $1$，$d$ 变大 $1$，所以贡献为

$$g_{R}(x) \cdot x(1+x)^{h_N-h_R-1}$$

综上，我们可以预处理出所有 $N$ 对应的 $g_N(x)$。而

$$f_N(x) = (1+x)^{N-1-h_N} g_N(x)$$

故系数为

$$\sum\limits_{i} [x^i]g_N(x) \binom{N-1-h_N}{K-1-i}$$

不要忘记乘上 $(K-1)!(N-K)!$。由于 $g_N(x)$ 是一个 $\lfloor \log_2 N \rfloor$ 次的多项式，所以求解和预处理总复杂度是 $\mathcal O((N+T) \log N)$。

我们发现可以做得更好，预处理出 $[1,2.5 \times 10^5]$ 对应的 $g_N(x)$，这样对于任意询问，我们至多只需要计算 $3$ 个不在表中的 $g_N(x)$ 的值（注意记忆化）。所以复杂度大致可以看作大常数的 $\mathcal O(T \log N)$。

---

代码改完巴雷特取模还更慢了，我是真没招了。

```cpp
#include<bits/stdc++.h>
#define doi\
    for(int k=0;k<=h;k++)g[N].p[k]=C(h,k);\
    if(h==__lg(m-1)+1)for(int k=0;k<=h;k++)add(g[N].p[k],g[m-1].p[k]);\
    else{\
        for(int k=0;k<=h;k++)add(g[N].p[k],g[m-1].p[k]);\
        for(int k=1;k<=h;k++)add(g[N].p[k],g[m-1].p[k-1]);\
    }\
    if(h==__lg(N-m)+1)for(int k=1;k<=h;k++)add(g[N].p[k],g[N-m].p[k-1]);\
    else{\
        for(int k=1;k<=h;k++)add(g[N].p[k],g[N-m].p[k-1]);\
        for(int k=2;k<=h;k++)add(g[N].p[k],g[N-m].p[k-2]);\
    }
using namespace std;
typedef long long ll;

const int V=1e6+5,p=998244353;
struct poly{int p[21];}g[V];
ll fac[V],invfac[V];
bitset<V>vis;

int qp(ll a,int b){
    ll ret=1;
    for(;b;b>>=1,(a*=a)%=p)
        if(b&1)(ret*=a)%=p;
    return ret;
}

inline void add(int&x,int y){
    x=p-x>y?x+y:x+y-p;
}

inline int C(int n,int m){
    if(n<m||n<0||m<0)return 0;
    return fac[n]*invfac[m]%p*invfac[n-m]%p;
}

void init(int n,int v){
    fac[0]=invfac[0]=1;
    for(int i=1;i<=v;i++)
        fac[i]=fac[i-1]*i%p;
    invfac[v]=qp(fac[v],p-2);
    for(int i=v-1;i;i--)
        invfac[i]=invfac[i+1]*(i+1)%p;
    g[1].p[0]=g[2].p[0]=1;g[2].p[1]=2;
    for(int N=3,m,h;N<=n;N++){
        m=(N+1)/2,h=__lg(N);
        doi
    }
}

inline void solve(int N){
    if(N<=250000)return;
    if(vis[N])return;vis[N]=1;
    int m=(N+1)/2,h=__lg(N);
    solve(m-1),solve(N-m);
    doi
}

signed main(){
    cin.tie(0)->sync_with_stdio(false);
    init(250000,1000000);
    int T,n,k;cin>>T;while(T--){
        cin>>n>>k;solve(n);
        int ans=0,h=__lg(n);
        for(int i=0;i<=h;i++)
            add(ans,(ll)g[n].p[i]*C(n-1-h,k-1-i)%p);
        cout<<fac[k-1]*fac[n-k]%p*ans%p<<'\n';
    }
}
```
