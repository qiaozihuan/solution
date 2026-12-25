看着很像区间 dp，假设序列最后没被删完，那么对于一个没被删去的位置 $k$，它的左右两边就独立了。所以设 $f_{l,r}$ 为 $[l,r]$ 的答案，首先有一个转移就是 $f_{l,r}\gets f_{l,k}+f_{k+1,r}$。

然后考虑序列被删完的情况，最后答案形式大概是 $\frac 1d\sum a_i-xr$，所以需要最小化 $x$。设 $g_{l,r}$ 表示 $[l,r]$ 内最多能操作多少次，转移同 $f$。那么 $x$ 需要满足 $x\le g_{l,r}$ 且 $\sum_{i=l}^r a_i-xr\equiv r\pmod{d}$，最后 $g_{l,r}$ 对 $x+1$ 取 $\max$。

```cpp
const int N=510,mod=998244353;
ll n,d,r,a[N],f[N][N],g[N][N];
void misaka(int _ID){
    n=read(),d=read(),r=read();
    rep(i,1,n) a[i]=a[i-1]+read();
    rep(i,0,n)rep(j,i,n) f[i][j]=g[i][j]=0;
    rep(l,1,n)rep(i,1,n-l+1){
        int j=i+l-1;
        ll s=a[j]-a[i-1];
        rep(k,i,j-1){
            f[i][j]=max(f[i][j],f[i][k]+f[k+1][j]);
            g[i][j]=max(g[i][j],g[i][k]+g[k+1][j]);
        }
        int x=g[i][j];
        rep(k,0,x)if((s-r*k)%d==r){
            f[i][j]=max(f[i][j],s-r*(k+1));
            g[i][j]=max(g[i][j],(ll)k+1);
        }
    }
    printf("%lld\n",f[1][n]/d);
}
```
