问题相当于问有多少个 $k$ 满足 $\exists a_i,b_j,a_i+kP \equiv b_j(\bmod Q),a_i+kP<T$。

对于 $a_i+kP<T$ 的限制，会发现根据 $a_i$ 的大小，对于一部分较小的 $a_i$，对应的 $k$ 的上界是 $\lfloor\frac{T}{P}\rfloor$，而较大的 $a_i$ 对应的则是 $\lfloor\frac{T}{P}\rfloor-1$。

于是把 $a_i$ 分成两个子问题，转而对 $k$ 的上界有限制。设上界为 $M$。

当 $M$ 是 $P,Q$ 的公倍数时，我们只需考虑 $M=\text{lcm}(P,Q)$ 时的答案，因为合法的 $P$ 一定有 $\text{lcm}(P,Q)$ 的循环节。

考虑对式子变形，$a_i-b_j\equiv kP(\bmod Q)$，而在 $k\in [0,\text{lcm}(P,Q))$ 中，设 $g=\gcd(P,Q)$，$kP \bmod Q$ 的取值一定会将 $g$ 的倍数全部恰取一遍。

而也就是说，对于所有 $a_i\equiv b_j (\bmod g)$，在 $k\in [0,M)$ 中恰有一个 $k$ 满足条件，那么对于 $a_i \bmod g$ 开个桶统计即可。

之后考虑当 $M$ 不是 $P,Q$ 的公倍数的情况。此时只需考虑 $M=M\bmod \text{lcm}(P,Q)$ 的答案，因为多出来的部分可以和上面一样统计。

此时需要考虑的就是每个 $a_i$ 加上 $k\in[0,M),kP$ 后模 $Q$ 意义下与哪些 $b_j$ 相等，注意到每个 $a_i$ 加上的都是一段区间内连续的 $kP$，所以可以对于每种 $a_i \bmod  g$ 的取值预处理它加上 $k\in [0,\frac{\text{lcm}(P,Q)}{g})$ 之后对应的值，相当于在一个环上跳的结果。

根据对应的值，可以得到跳 $k$ 步后是否有 $b_j$ 和其相等。前缀和后，对于每个 $a_i$ 相当于询问环上一段区间内的权值和，可以 $O(1)$ 处理。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define pb push_back
int read(){int x=0,f=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}while(c>='0'&&c<='9')x=(x<<1)+(x<<3)+(c^48),c=getchar();return x*f;}
const int MAXN=1000010;
int ans,p,q,g,n,m,k,t,a[MAXN],c[MAXN],b[MAXN];
int gcd(int x,int y){return !x?y:gcd(y%x,x);}
int s[MAXN],sm[MAXN],to[MAXN];
bool is[MAXN];
vector<int>G[MAXN];
void sol(int x){
    if(x<0||!k)return;
    int Q=q/g;
    int y=x/Q,z=x%Q,res=0;
    for(int i=1;i<=k;i++)G[c[i]%g].pb(c[i]);
    for(int i=1;i<=k;i++)sm[c[i]%g]++;
    for(int i=1;i<=m;i++)res+=sm[b[i]%g];
    for(int i=1;i<=k;i++)sm[c[i]%g]--;
    ans+=res*y;
    for(int i=0;i<g;i++){
        for(int j=0;j<Q;j++)s[j]=is[(i+j*p)%q],to[(i+j*p)%q]=j;
        for(int j=1;j<Q;j++)s[j]+=s[j-1];
        for(auto o:G[i]){
            int v=to[o];
            if(v+z<Q)ans+=s[v+z]-(v?s[v-1]:0);
            else ans+=s[(v+z)%Q]+s[Q-1]-(v?s[v-1]:0);
        }
        G[i].clear();
    }
}
void slv(){
    p=read(),q=read(),n=read(),m=read(),t=read()-1;
    for(int i=1;i<=n;i++)a[i]=read();
    for(int i=1;i<=m;i++)b[i]=read();
    if(p>q){
        swap(p,q),swap(n,m);
        for(int i=1;i<=max(n,m);i++)swap(a[i],b[i]);
    }
    for(int i=1;i<=m;i++)is[b[i]]=1;
    g=gcd(p,q);
    int x=t/p;
    for(int i=1;i<=n;i++)if(x*p+a[i]<=t)c[++k]=a[i];
    sol(x);
    k=0;
    for(int i=1;i<=n;i++)if(x*p+a[i]>t)c[++k]=a[i];
    sol(x-1);
    printf("%lld",ans);
}
signed main(){
    freopen("num.in","r",stdin);freopen("num.out","w",stdout);
    slv();
    cerr<<(clock()*1.0)/CLOCKS_PER_SEC<<"s\n";
    return 0;
}
```
