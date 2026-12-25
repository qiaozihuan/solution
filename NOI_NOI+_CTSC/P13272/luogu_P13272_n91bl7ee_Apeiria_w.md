记对 $i$ 操作表示将 $a_i$ 和 $a_{i-1}$ 都减去 $\min(a_i,a_{i-1})$，尝试对一个最简单的 dp 去转移，即设 $f_i$ 表示前缀 $i$ 的答案，然后转移的思路大概是讨论 $i$ 有没有被操作过。

不对 $i$ 操作的话直接从 $f_{i-1}$ 转移过来。否则考虑一种简单的情况：$i$ 是第一个被操作的。如果 $a_{i-1}\le a_i$ 那就爽了，再操作 $i-1$ 就没用了，直接从 $f_{i-2}$ 转移。否则的话我们可以选择钦定不操作 $i-1$ 然后从 $f_{i-2}$ 转移过来，也可以操作 $i-1$ 继续往前推。

于是可以像这样一直往前推到出现 $0$，记 $l_i$ 表示从 $i$ 往左最多能推到哪个位置。

接着考虑 $i$ 不是第一个操作的情况，那么一类情况是某个 $j<i$ 依次操作 $j+1,j+2\dots i$，并且这之间没有出现 $0$，然后就能从 $f_{j-1}$ 转移过来。同样地，记 $r_j$ 表示 $j$ 往右最多能推到哪。

最后剩下的情况是一对 $j<k<i$，从 $j$ 推到 $k$ 再从 $i$ 推到 $k$，则 $k\in[r_j,l_i]$ 且最后 $a_k\ge 0$。手玩一下可以发现最后 $a_k$ 的取值只跟 $j,k$ 的奇偶性是否相等有关，可以通过 $[j,i]$ 内奇数位的和以及偶数位的和求出，所以每个奇偶性相同的 $k$ 要么都能用来转移要么都不能。那么对 $b$ 和 $c$ 分奇偶位维护区间 $\min$ 以及区间倒数和就能 $O(1)$ 转移了。注意特殊处理最后 $a_k=0$ 的情况。

这种情况可以把上面两种情况包含，让 $k$ 能和 $i,j$ 取等就行了。

代码比较丑。

```cpp
const int N=5010,mod=1e9+7;
ll n,a[N],b[N],c[N],s[N],l[N],r[N],iv[N],f[N],g[N];
ll _b[N][N][2],ic[N][2];
ll qp(ll a,ll b){
    ll r=1;
    for(;b;b>>=1,a=a*a%mod)
        if(b&1) r=r*a%mod;
    return r;
}
void misaka(){
    rep(i,1,n){
        a[i]=b[i]=c[i]=l[i]=r[i]=iv[i]=f[i]=g[i]=0;
        rep(j,0,1){
            ic[i][j]=0;
            rep(k,i,n) _b[i][k][j]=0;
        }
    }
    n=read();
    rep(i,1,n) a[i]=read();
    rep(i,1,n){
        b[i]=read();
        _b[i][i][i&1]=b[i];
        _b[i][i][~i&1]=1e9;
        b[i]+=b[i-1];
    }
    rep(l,2,n)rep(i,1,n-l+1){
        int j=i+l-1;
        rep(k,0,1) _b[i][j][k]=min(_b[i][j-1][k],_b[i+1][j][k]);
    }
    rep(i,1,n){
        ll x=read();
        c[i]=c[i-1]*x%mod;
        ll inv=qp(x,mod-2);
        iv[i]=iv[i-1]*inv%mod;
        ic[i][i&1]=inv;
        rep(j,0,1) ic[i][j]=(ic[i][j]+ic[i-1][j])%mod;
    }
    rep(i,1,n) s[i]=s[i-1]+((i&1)?-a[i]:a[i]);
    rep(i,1,n){
        ll nw=a[i],j=i;
        while(j<n&&a[j+1]>=nw&&nw) nw=a[++j]-nw;
        r[i]=j,nw=a[i],j=i;
        while(j>1&&a[j-1]>=nw&&nw) nw=a[--j]-nw;
        l[i]=j;
    }
    f[0]=0,g[0]=1;
    rep(i,1,n){
        f[i]=f[i-1],g[i]=g[i-1];
        rep(j,1,i-1){
            ll L=max(l[i],(ll)j),R=min(r[j],(ll)i);
            if(L>R) continue;
            ll x=j&1?s[j-1]-s[i]:s[i]-s[j-1],X=0,Y=1;
            if(x==0){
                X=b[i]-b[j-1];
                Y=c[i]*iv[j-1]%mod;
            }
            else{
                int t=(j&1)^(x<0);
                X=b[i]-b[j-1]-_b[L][R][t];
                Y=c[i]*iv[j-1]%mod*(ic[R][t]-ic[L-1][t]+mod)%mod;
            }
            f[i]=max(f[i],f[j-1]+X);
            g[i]=(g[i]+g[j-1]*Y)%mod;
        }
    }
    printf("%lld %lld\n",f[n],g[n]);
}
```
