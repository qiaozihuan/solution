设认为第 $i$ 题难的人的集合为 $S_i$，选择的题目是 $p_1,\dots,p_k$，则要求 $S_{p_i}\subseteq S_{p_i+1}$。

考虑 DP，设 $f_S$ 为 $p_k=S$ 的方案数，$cnt_x=\sum[S_i=x]$，转移即为 $f_S=(1+\sum_{x\subsetneq S}f_x)(\sum_{i=1}^{cnt_S}\binom{cnt_S}{i}i!)$。

这是半在线高维前缀和的形式，后面的转移系数直接暴力算就是 $O(n)$，时间复杂度 $O(nm+m2^m)$。

半在线高维前缀和：

考虑分治，每次先计算左半边，然后计算左半边对右半边的贡献，最后计算右半边。

但是这样会有问题，左半部分的贡献到了右边后可能还会产生多次贡献。

于是利用左半边前缀和确定右半边值后，在右半边内部计算，计算完再计算左半边对右半边前缀和的贡献即可。

结合代码可能更好理解。

```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define per(i,r,l) for(int i=(r);i>=(l);i--)
#define repll(i,l,r) for(ll i=(l);i<=(r);i++)
#define perll(i,r,l) for(ll i=(r);i>=(l);i--)
#define pb push_back
#define ins insert
#define clr clear
using namespace std;
namespace ax_by_c{
typedef long long ll;
const ll mod=1e9+7;
const int N=1e5+5;
const int M=25;
const int S=(1<<20)+5;
ll ksm(ll a,ll b,ll p){
    a=a%p;
    ll r=1;
    while(b){
        if(b&1)r=r*a%p;
        a=a*a%p;
        b>>=1;
    }
    return r%p;
}
int n,m,a[N],msk;
char s[N];
ll fac[N],inv[N],cnt[S],f[S],fs[S];
void Init(int n){
    fac[0]=1;
    rep(i,1,n)fac[i]=fac[i-1]*i%mod;
    inv[n]=ksm(fac[n],mod-2,mod);
    per(i,n,1)inv[i-1]=inv[i]*i%mod;
}
ll C(int n,int m){
    if(n<0||m<0||n<m)return 0;
    return fac[n]*inv[m]%mod*inv[n-m]%mod;
}
ll F(int x){
    ll res=0;
    rep(i,1,x)res=(res+C(x,i)*fac[i]%mod)%mod;
    return res;
}
void cdq(int l,int r){
    if(l==r){
        f[l]=(fs[l]+1)*F(cnt[l])%mod;
        fs[l]=f[l];
        return ;
    }
    int mid=l+((r-l)>>1);
    cdq(l,mid);
    for(int x=l,y=mid+1;x<=mid;x++,y++)fs[y]=(fs[y]+fs[x])%mod;
    cdq(mid+1,r);
    for(int x=l,y=mid+1;x<=mid;x++,y++)fs[y]=(fs[y]+fs[x])%mod;
}
void slv(int _csid,int _csi){
    scanf("%d %d",&n,&m);
    Init(n);
    rep(i,1,m){
        scanf("%s",s+1);
        rep(j,1,n)if(s[j]=='H')a[j]|=1<<(i-1);
    }
    msk=(1<<m)-1;
    rep(i,1,n)cnt[a[i]]++;
    cdq(0,msk);
    ll ans=0;
    rep(i,0,msk)ans=(ans+f[i])%mod;
    printf("%lld\n",ans);
}
void main(){
	int T=1,csid=0;
	// scanf("%d",&csid);
	// scanf("%d",&T);
	rep(i,1,T)slv(csid,i);
}
}
int main(){
	string __name="";
	if(__name!=""){
		freopen((__name+".in").c_str(),"r",stdin);
		freopen((__name+".out").c_str(),"w",stdout);
	}
	ax_by_c::main();
	return 0;
}
```
