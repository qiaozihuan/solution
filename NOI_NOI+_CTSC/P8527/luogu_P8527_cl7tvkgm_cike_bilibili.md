首先对 $a$ 分块，散块直接暴力加，整块可以做卷积。

时间复杂度 $O(mB + \frac{nm}{B} + \frac{n^2 \log n}{B})$，$B = \sqrt{\frac{n^2}{m } \log n}$ 最优，实际上取啥都能过。

这是题啊？

```cpp
#include <bits/stdc++.h>
#define ll long long
#define ull unsigned long long
using namespace std;
namespace Yukina{
    #define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin),p1==p2)?EOF:*p1++)
    char buf[1<<20],*p1=buf,*p2=buf;
    inline int read(){
        int ans=0,w=1;
        char ch=getchar();
        while(ch<48||ch>57){
           if(ch=='-')w=-1;
           ch=getchar();
        }
        while(ch>=48&&ch<=57){
           ans=(ans<<1)+(ans<<3)+ch-48;
           ch=getchar();
        }
        return w*ans;
    }
    int n,Q;
    int a[100005];
    int ans[100005],tmp[(1<<18)+5];
    const int B=3500,N=100000;
    const int mod=998244353,g=3,inv=332748118;
    ll Pow(ll x,ll y){
        ll ans=1,push=x;
        while(y){
            if(y&1)ans=ans*push%mod;
            push=push*push%mod;
            y>>=1;
        }
        return ans;
    }
    int st[100005],ed[100005],id[100005],cnt;
    void build(){
        for(int i=1;i<=n;i+=B){
            st[++cnt]=i,ed[cnt]=min(i+B-1,n);
            for(int j=i;j<=ed[cnt];j++)id[j]=cnt;
        }
    }
    int rev[1000005];
    void init(int n){
        int L=__lg(n);
        for(int i=0;i<n;i++)rev[i]=(rev[i>>1]>>1)|((i&1)<<L-1);
    }
    void NTT(int n,int *a,int opt){
        for(int i=0;i<n;i++)if(rev[i]<i)swap(a[i],a[rev[i]]);
        for(int d=2;d<=n;d<<=1){
            ll w=Pow(opt?g:inv,(mod-1)/d);
            for(int i=0;i<n;i+=d){
                for(int j=i,p=1;j<i+(d>>1);j++,p=p*w%mod){
                    ll x=a[j],y=a[j+(d>>1)];
                    a[j]=(x+y*p)%mod,a[j+(d>>1)]=(x-y*p%mod+mod)%mod;
                }
            }
        }
    }
    void mul(int n,int m,int *a,int *b,int *c){
        for(m+=n,n=1;n<=m;n<<=1);
        init(n);
        NTT(n,a,1),NTT(n,b,1);
        for(int i=0;i<n;i++)c[i]=1ll*a[i]*b[i]%mod;
        NTT(n,c,0);
        ll inv=Pow(n,mod-2);
        for(int i=0;i<n;i++)c[i]=c[i]*inv%mod;
    }
    int f[(1<<18)+5];
    int d[N/B+5][(1<<18)+5];
    void add(int l,int r,int s){
        if(id[l]==id[r]){
            for(int i=l;i<=r;i++)ans[s+i-l]+=a[i];
            return;
        }
        for(int i=l;i<=ed[id[l]];i++)ans[s+i-l]+=a[i];
        for(int i=r;i>=st[id[r]];i--)ans[s+i-l]+=a[i];
        for(int i=id[l]+1;i<id[r];i++)d[i][s+st[i]-l]++;
    }
    signed main(){
        n=read();
        for(int i=1;i<=n;i++)a[i]=read();
        build();
        Q=read();
        for(int i=1;i<=Q;i++){
            int l=read(),r=read(),s=read();
            add(l,r,s);
        }
        for(int i=1;i<=cnt;i++){
            memset(f,0,sizeof f);
            for(int j=st[i];j<=ed[i];j++)f[j-st[i]]=a[j];
            mul(n,B,d[i],f,tmp);
            for(int j=1;j<=n;j++)ans[j]+=tmp[j];
        }   
        for(int i=1;i<=n;i++)cout<<ans[i]<<'\n';
        return 0;
    }
}
signed main(){
    Yukina::main();
    return 0;
}
```
