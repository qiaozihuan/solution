咋大家都在莫反，来个简单的不用脑子做法。

首先答案显然等于 $\sum\limits_{i=1}^n\sum\limits_{j=i}^n\gcd(i,i\oplus j)^k$。对每个 $\gcd$ 分别求方案数，可以先统计所有 $d\mid\gcd$ 的方案数然后减掉已经求过的倍数的方案数。

现在我们要求 $\sum\limits_{d\mid i}^n\sum\limits_{j=i}^n[d\mid(i\oplus j)]$。对右边的求和符号差分一下，然后对上界的每个二进制下为 $1$ 的位求出如果 $j$ 在这一位及更高位都和上界一致且低位随便放的答案，显然这对应了一段区间，直接算即可。

时间复杂度显然为 $O(n\log^2n+n\log k)$。

```cpp
void solve(){
    cin>>n>>k;
    Z ans=0;
    per(i,n,1){
        f[i]=0;
        auto calc=[&](int l,int r){return l?r/i-(l-1)/i:r/i+1;};
        rep(j,1,n/i){
            int v=i*j,lim=n+1;
            per(k,18,0)if(lim>>k&1){
                int l=v>>k<<k,r=l+(1<<k)-1;
                f[i]+=calc(l,r),v^=1<<k;
            }
            v=i*j,lim=v;
            per(k,18,0)if(lim>>k&1){
                int l=v>>k<<k,r=l+(1<<k)-1;
                f[i]-=calc(l,r),v^=1<<k;
            }
        }
        rep(j,2,n/i)f[i]-=f[i*j];
        ans+=f[i]*(Z(i)^k);
    }
    cout<<ans<<'\n';
}
```
