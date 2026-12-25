> Observation: 最小的权值只有 $0$，$1$ 和 $n-1$。

> Proof.  
> 首先，如果存在一种类型 $x$ 只出现过一次，那么答案显然是 $0$，因为无论可以把它放在 $a_1$，然后我们如何排列都无法匹配 $a_1$。  
> 再考虑另一种平凡的情形：整个序列只有一种类型，那么答案显然是 $n-1$，区间 $[2,n]$ 将满足条件。  
> 接下来考虑存在至少两种类型，并且所有类型都出现了 $\ge 2$ 次的情况。显然答案下界是 $1$。我们可以构造证明下界可达：我们可以将一个元素 $x$ 放在 $a_1$，之后将所有的 $x$ 放在序列末尾，中间随意地放置 $x$ 以外的类型的元素。

$n-1$ 的情形的计数是平凡的。

$0$ 的情形，显然任何权值为 $0$ 的重排都必然要在 $a_1$ 放置一个恰好出现过一次的类型的元素，所以也是平凡的。

接下来考虑 $1$ 的情形。我们不妨枚举 $a$ 的前两个元素 $a_1,a_2$。

对于 $a_1\ne a_2$ 的情形：此时这两个元素不会影响后面 $a_1,a_2$ 的出现，并且任意一对相邻的 $a_1,a_2$ 不会交叉。方案数可以这样组合得到：我们直接多重集排列数 $a_1$ 以外的类型，最后再插入 $a_1$ 这种类型——只需同时保证任何一个 $a_2$ 类型的前面都不存在 $a_1$ 类型。这相当于把 $c_{a_1}-1$ 个本质相同的球放进 $n-c_{a_1}-(c_{a_2}-1)$ 个不同的盒子里。

于是组合式是：

$$
\frac{(n-c_{a_1}-1)!}{(c_{a_2}-1)!\prod\limits_{i\ne a_1\land i\ne a_2}^k c_i!}{n-c_{a_2}-1\choose n-c_{a_1}-c_{a_2}}
$$

不难发现这个式子的底部 prod 可以用除法获得，所以我们实际上只关心 $c_{a_1},c_{a_2}$ 的值。不难想到打包计算，由经典自然根号，$c$ 的个数不会超过 $\mathcal O(\sqrt{\sum c})$，所以我们暴力枚举计算的复杂度实际上是 $\mathcal O(\sum c)$！

注意计算时需要计算 $c_{a_1}=c_{a_2}$ 的情形，但最后要抠掉其中的 $a_1=a_2$。

因为对于 $a_1=a_2$ 的情形需要特殊处理。我们考虑直接一来就把所有 $a_1$ 铺成一排，之后我们再插入其它类型的元素。不难发现这实际上是 $c_{a_1}-1$ 个盒子，除了最后一个盒子可以放或者不放以外其他盒子都需要有至少一个其它类型的元素。我们可以先确定其它类型元素的多重集排列，再往盒子当中分割。注意需要在末尾添加一个虚拟元素模拟最后一个盒子不放的情形。

于是组合式是：

$$
\frac{(n-c_{a_1})!}{\prod\limits_{i\ne a_1}^k c_i!}{n-c_{a_1}\choose c_{a_1}-2}
$$

这里的复杂度是 $\mathcal O(k)$。

于是我们在 $\mathcal O(T\sum c)$ 时间内解决了问题。这个写出来跑得很快，我也很震惊。

```cpp
const int N=2e5+10;
const int M=5e7+10;
const int mod=998244353;
int tc;
int k;
int c[N];
int fac[M],ifac[M];
int n;
int bol[N];
vector <pii> ele;
ll qpow(ll b,int p){
    if(!p) return 1;
    ll d=qpow(b,p>>1);
    if(p&1) return d*d%mod*b%mod;
    else return d*d%mod;
}
void init(int n=5e7){
    fac[0]=1;
    fr1(i,1,n) fac[i]=1ll*fac[i-1]*i%mod;
    ifac[n]=qpow(fac[n],mod-2);
    fr2(i,n-1,0) ifac[i]=1ll*ifac[i+1]*(i+1)%mod;
}
int C(int n,int m){
    return 1ll*fac[n]*ifac[m]%mod*ifac[n-m]%mod;
}
void solve(){
    ele.clear();
    n=0;
    cin>>k;
    fr1(i,1,k) cin>>c[i],n+=c[i];
    int type=2;
    if(k==1) type=0;
    fr1(i,1,k){
        if(c[i]==1) type=1;
    }
    if(type==0){//minn=n-1
        cout<<1<<'\n';
    }
    else if(type==1){//minn=0
        int prod=fac[n-1];
        int cnt=0;
        fr1(i,1,k) cnt+=(c[i]==1);
        fr1(i,1,k) prod=1ll*prod*ifac[c[i]]%mod;
        cout<<1ll*cnt*prod%mod<<'\n';
    }
    else{
        fr1(i,1,n) bol[i]=0;
        fr1(i,1,k) bol[c[i]]++;
        fr1(i,1,n){
            if(bol[i]) ele.pb(mp(i,bol[i]));
        }
        int ans=0;
        int prod=1;
        fr1(i,1,k) prod=1ll*prod*ifac[c[i]]%mod;
        for(auto i:ele){
            for(auto j:ele){
                int nowpd=1ll*prod*fac[i.fi]%mod*fac[j.fi]%mod;
                int coef=1ll*fac[n-i.fi-1]*ifac[j.fi-1]%mod*nowpd%mod;
                (ans+=1ll*coef*C(n-j.fi-1,n-i.fi-j.fi)%mod*i.se%mod*j.se%mod)%=mod;
            }
        }
        fr1(i,1,k){
            int nowpd=1ll*prod*fac[c[i]]%mod*fac[c[i]]%mod;
            int coef=1ll*fac[n-c[i]-1]*ifac[c[i]-1]%mod*nowpd%mod;
            (ans+=mod-1ll*coef*C(n-c[i]-1,n-c[i]-c[i])%mod)%=mod;
        }
        // cout<<"!"<<ans<<endl;
        fr1(i,1,k){
            int nowpd=1ll*prod*fac[c[i]]%mod;
            int coef=1ll*fac[n-c[i]]*nowpd%mod;
            (ans+=1ll*coef*C(n-c[i],c[i]-2)%mod)%=mod;
        }
        cout<<ans<<'\n';
    }
}
int main(){
    init();
    ios::sync_with_stdio(false);
    cin>>tc;
    while(tc--) solve();
    cerr<<clock()<<endl;
    ET;
}
//ALL FOR Zhang Junhao.
```
