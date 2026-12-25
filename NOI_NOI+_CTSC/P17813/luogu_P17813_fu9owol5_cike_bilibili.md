考虑记 $f_{i,[0,3],[0,3],[0,3]}$，表示前 $i$ 个元素，最后三个元素的状态的方案数，由于是一个环，我们需要枚举前三个元素并且由于要处理循环同构，每一个因数都要做一次，比较扯淡。

考虑这个可以矩阵快速幂，搞一个 $64 \times 64$ 的矩阵即可转移，我们把转移矩阵的 $2$ 的幂次次方搞出来，然后每一个因数向量乘矩阵即可，最后需要做一个容斥，设 $L = 64$，时间复杂度 $O(L^3 d(n) \log n )$，其中 $d(n)$ 表示 $n$ 的因数个数。

```cpp
#include <bits/stdc++.h>
#define ll long long
#define ull unsigned long long
using namespace std;
namespace Manaka_Ao{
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
    const int mod=998244353;
    ll Pow(ll x,ll y){
        ll ans=1,push=x;
        while(y){
            if(y&1)ans=ans*push%mod;
            push=push*push%mod;
            y>>=1;
        }
        return ans;
    }
    const int N=100005;
    int n,m;
    const int B=64;
    struct matrix{
        ll a[B+5][B+5];
        void clear(){memset(a,0,sizeof a);}
        void init(){
            clear();
            for(int i=0;i<B;i++)a[i][i]=1;
        }
        friend matrix operator*(matrix a,matrix b){
            matrix res;res.clear();
            for(int i=0;i<B;i++){
                for(int k=0;k<B;k++){
                    for(int j=0;j<B;j++)res.a[i][j]=(res.a[i][j]+a.a[i][k]*b.a[k][j])%mod;
                }
            }
            return res;       
        }
    };
    struct Vector{
        ll a[B+5];
        void clear(){memset(a,0,sizeof a);}
        friend Vector operator*(Vector a,matrix b){
            Vector res;res.clear();
            for(int i=0;i<B;i++)for(int j=0;j<B;j++)res.a[i]=(res.a[i]+a.a[j]*b.a[j][i])%mod;
            return res;
        }
    };
    matrix tmp;
    matrix P[25];
    int f[N];
    bool vis[N];
    int get(int a,int b,int c,int d){
        return a+(b<<2)+(c<<4)+(d<<6);
    }
    ll g[N];
    signed main(){
        n=read(),m=read();
        for(int i=0;i<64;i++){
            int x=i;
            for(int j=0;j<4;j++){
                int y=(x>>2)|(j<<4);
                tmp.a[x][y]=1;
            }
        }
        for(int i=1;i<=m;i++){
            int a=read(),b=read(),c=read(),d=read();
            vis[get(a,b,c,d)]=1;
            int x=(a+(b<<2)+(c<<4)),y=(b+(c<<2)+(d<<4));
            tmp.a[x][y]=0;
            // cerr<<x<<' '<<y<<'\n';
        }
        P[0]=tmp;for(int i=1;i<=20;i++)P[i]=P[i-1]*P[i-1];
        for(int i=1;i<=n;i++){
            if(n%i)continue;
            if(i==1){
                for(int j:{0,1,2,3})if(!vis[get(j,j,j,j)])++f[i];
                continue;
            }
            if(i==2){
                for(int j:{0,1,2,3})for(int k:{0,1,2,3})if(!vis[get(j,k,j,k)]&&!vis[get(k,j,k,j)])++f[i];
                continue;
            }
            for(int j:{0,1,2,3})for(int k:{0,1,2,3})for(int p:{0,1,2,3}){
                int now=get(j,k,p,0);
                Vector ans;ans.clear();
                ans.a[now]=1;
                int rst=i-3;
                for(int i=20;i>=0;i--)if(rst>=(1<<i))ans=ans*P[i],rst-=(1<<i);
                for(int a:{0,1,2,3})for(int b:{0,1,2,3})for(int c:{0,1,2,3}){
                    if(!vis[get(a,b,c,j)]&&!vis[get(b,c,j,k)]&&!vis[get(c,j,k,p)])f[i]=(f[i]+ans.a[get(a,b,c,0)])%mod;
                }
            }
        }
        ll ans=0;
        for(int i=1;i<=n;i++){
            if(n%i)continue;
            // cerr<<i<<' '<<f[i]<<'\n';
            g[i]=f[i];
            for(int j=1;j*j<=i;j++){
                if(i%j)continue;
                if(j!=i)g[i]=(g[i]-g[j]+mod)%mod;
                if(j*j!=i&&j!=1)g[i]=(g[i]-g[i/j]+mod)%mod;
            }
            // cerr<<g[i]<<'\n';
            ans=(ans+g[i]*Pow(i,mod-2))%mod;
        }
        cout<<ans<<'\n';
        return 0;
    }
}
signed main(){
    Manaka_Ao::main();
    return 0;
}
```
