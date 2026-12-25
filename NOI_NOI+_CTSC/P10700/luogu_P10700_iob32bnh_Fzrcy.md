诈骗题。将 $f(x,y)$ 拆开后可以得到：$f(x,y)=u[\gcd(x,y)=1]-xy[\gcd(x,y)=x]$。

有

$$
\begin{aligned}
\sum_{i=1}^{10^6}score(i,l,r)&=\sum_{i=1}^{10^6}\sum_{j=l}^{r}f(i,a_j)\\
&=\sum_{i=l}^{r}\sum_{j=1}^{10^6}f(j,a_i)
\end{aligned}
$$

由 $a_i\le 10^6$ 可知：

$$
\sum_{i=1}^{10^6}f(i,x)=\sum_{i=1}^{10^6}u[\gcd(i,x)=1]-ix[\gcd(i,x)=i]=\varphi(x)u-d(x)x
$$

其中 $d(x)$ 为 $x$ 的约数之和。

$\sum_{j=1}^{10^6}f(j,a_i)$ 可以 $O(n\log n)$ 或 $O(n)$ 预处理。设 $p_i=\sum_{j=1}^{i}\varphi(a_j)$，$q_i=\sum_{j=1}^{i}d(a_j)$，有 $\sum_{i=1}^{10^6}score(i,l,r)=(p_r u-q_r)-(p_{l-1} u-q_{l-1})$，于是问题变为求使 $p_r u-q_r$ 最大的 $r$。

由于 $p_r u-q_r$ 的形式是一次函数，所以我们可以用李超线段树，单次查询复杂度为 $O(\log V)$。

于是我们可以将询问离线，按照 $l$ 从大到小的顺序依次求解即可，总复杂度为 $O(q\log V)$。

如果题目强制在线，可以用树套树，时空复杂度均为 $O(n\log n\log V)$（视 $n,q$ 同阶）。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e6+9,M=1.8e7+2;
int phi[N],pr[N],pc;ll G[N];
bitset<N>vis;
inline void sieve(int n){
    phi[1]=1;
    for(int i=2;i<=n;i++){
        if(!vis[i])pr[++pc]=i,phi[i]=i-1;
        for(int j=1;j<=pc&&i*pr[j]<=n;j++){
            vis[i*pr[j]]=1;
            if(i%pr[j])phi[i*pr[j]]=phi[i]*(pr[j]-1);
            else{phi[i*pr[j]]=phi[i]*pr[j];break;}
        }
    }
    for(int i=1;i<=n;i++)for(int j=i;j<=n;j+=i)G[j]+=(ll)i*j;
}
struct Line{ll k,b;}L[N];
inline ll get(int i,int x){return (ll)x*L[i].k+L[i].b;}
bool cmp(int i,int j,int x){
    ll P=get(i,x),Q=get(j,x);
    return (P^Q)?P>Q:i<j;
}
struct LCtree{
    int id[M<<2];
    inline void ins(int k,int l,int r,int x){
        int mid=l+r>>1;
        if(cmp(x,id[k],mid))swap(id[k],x);
        if(l==r)return;
        if(cmp(x,id[k],l))ins(k<<1,l,mid,x);
        if(cmp(x,id[k],r))ins(k<<1|1,mid+1,r,x);
    }
    inline int q(int k,int l,int r,int x){
        int cur=id[k],t;if(l==r)return cur;int mid=l+r>>1;
        if(x<=mid)return t=q(k<<1,l,mid,x),cmp(cur,t,x)?cur:t;
        return t=q(k<<1|1,mid+1,r,x),cmp(cur,t,x)?cur:t;
    }
}tr;
inline int in(){
    static char c; static int x; x=0;
    while(c=getchar(),c<'0'||c>'9');
    while(c>='0'&&c<='9')x=(x<<3)+(x<<1)+(c^48),c=getchar();
    return x;
}
template<typename T>inline void wr(T x){
    if(x<0)putchar('-'),x=-x;
    if(x>=10)wr(x/10);
    putchar('0'+x%10);
}
int n,q,a[N],mx,U[N],R[N]; ll ans[N]; vector<int>e[N];
int main(){
    n=in(),q=in(),L[0]={0,(ll)-2e18};
    for(int i=1;i<=n;i++)mx=max(mx,a[i]=in());
    sieve(mx);
    for(int i=1;i<=n;i++){
        L[i]={phi[a[i]],-G[a[i]]};
        if(i>1)L[i].k+=L[i-1].k,L[i].b+=L[i-1].b;
    }
    mx=1;
    for(int i=1,l;i<=q;i++)
        U[i]=in(),e[l=in()].push_back(i),mx=max(mx,U[i]);
    for(int i=n;i;i--){
        tr.ins(1,1,mx,i);
        for(int x:e[i]){
            int cur=tr.q(1,1,mx,U[x]);
            R[x]=cur,ans[x]=get(cur,U[x])-get(i-1,U[x])*(i>1);
        }
    }
    for(int i=1;i<=q;i++)
        wr(ans[i]),putchar(' '),wr(R[i]),putchar('\n');
    return 0;
}
```
