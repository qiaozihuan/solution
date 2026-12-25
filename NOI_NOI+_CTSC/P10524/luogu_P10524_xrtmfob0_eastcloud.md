题目要求我们求出三个式子的最大值，但是可以发现 $ i|j=i+j-(i\& j)$ 和 $i\oplus j =i+j -2(i \& j)$，所以我们只要求出 $\sum a_i\&i$ 的最大值和最小值即可。

位运算考虑拆位算贡献，关注一个数的某一位，我们把该位为 1 的数看作黑色块否则是白色块，考虑和它对应的数，只有对应的数是黑色块才可能有贡献。

接着我们可以观察到若干性质，比如和它对应的数的颜色随着循环移位也是周期性变化的，且有若干小区间自己循环且本质相同。

然后你可以按每个数的下标对小区间长度取模的方式分类，然后计算每个类有多少数对应位为 1（注意这里都是只考虑一个位的贡献），如果循环移位的长度在某些区间里那就有对应贡献，暴力找出区间并维护就可以，因为不难发现总区间个数是 $\sum 2^i $ 的，代码很好写。

```cpp
ll a[N];
vector<ll> cnt[25];
int main(){
    #ifdef EAST_CLOUD
    freopen("a.in","r",stdin);
    freopen("a.out","w",stdout);
    #endif
    ll ans=0,n=read(),ansmin=inf,sum=0;
    ll res=0;
    for(ll i=0;i<(1<<n);i++)a[i]=read(),sum+=a[i],sum+=i;
    for(ll i=0;i<n;i++){
        ll mod=(1<<(i+1));
        cnt[i].resize(mod);
        for(ll j=0;j<(1<<n);j++){
            if(a[j]&(1<<i))cnt[i][j%mod]++;
        }
        for(ll j=0;j<mod;j++)if(j>=mod/2)res+=(1<<i)*cnt[i][j];
    }
    ans=res;ansmin=res;
    for(ll i=1;i<(1<<n);i++){
        for(ll j=0;j<n;j++){
            ll mod=(1<<(j+1));
            ll p=((i-1)%mod+mod/2)%mod;
            ll p2=(i-1)%mod;
            res+=(1<<j)*(cnt[j][p2]-cnt[j][p]);
        }
        ans=max(ans,res);ansmin=min(ansmin,res);
    }
    write(sum-2*ansmin);putchar(' ');write(ans);putchar(' ');write(sum-ansmin);
}

```
