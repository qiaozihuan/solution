原根题。

下面令值域 $V=10^6$，模数 $p=998244353$。

首先注意到我们可以对 $m$ 次操作后，每个数在原数组中的指数进行预处理，转成矩阵，然后矩阵乘法，预处理 $1,2,4...2^{\lfloor\log_2 V\rfloor}$ 次操作之后的矩阵，然后每次查询的时候拆 $k$ 的二进制，即乘上相应 $2$ 的幂次矩阵，算一下每个数字的指数，然后就做完了。

但是我们发现，在进行矩阵乘法的时候会进行非常多次的幂运算，如果每次都用快速幂，每次查询时间复杂度会多个 $\log(n)$，会 TLE，所以，我们需要使用原根这个科技就可以过掉了（中间运算不再需要反复求幂），本题模数是 $998244353$，所以原根选择 $3$ 就可以了。

注意，$a$ 数组里可能有 $0$，遇到 $0$ 记得判一下这个 $0$ 到底在当前这个位置的答案上到底作不作用，如果不作用，不用管这个 $0$，而且也不应当去管（$0$ 没有离散对数），否则，当前这一位置上答案就是 $0$。

时间复杂度大约是 $O(nm+n^3\log V+qn^2\log k+qn\log p)$，可以通过。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const ll p=998244353,pp=998244352;
int tmp[205][205];
int n,m,q;
int a[205][205],ans[205][205];
pair<int,int> k[205];
inline ll qpow(ll a,ll b){
    ll sum=1ll;
    while(b){
        if(b&1ll) sum=sum*a%p;
        a=a*a%p;
        b>>=1;
    }
    return sum;
}
unordered_map<int,int> qwq,l,h,s;
int invlow[4096];
void initlog(){
    int g=qpow(3,119),ig=qpow(g,p-2);
    int gl=qpow(g,2048),gh=qpow(g,4096);
    ll x=1,y=1;
    for(int i=0;i<4096;i++){
        l[x]=i; 
		invlow[i]=y;
        x=x*gl%p; y=y*ig%p;
    }
    x=1;
    for(int i=0;i<2048;i++) h[x]=i,x=x*gh%p;
    x=1;
    int ss=qpow(3,1<<23);
    for(int i=0;i<119;i++) s[x]=i,x=x*ss%p;
    qwq[1]=0;
}
int getlog(int x){
    auto it=qwq.find(x);
    if(it!=qwq.end()) return it->second;
    int hh=qpow(x,119),lo=l[qpow(hh,2048)];
    int r=lo+4096*h[1ll*hh*invlow[lo]%p];
    int t=(s[qpow(x,1<<23)]-r%119+119)*2%119;
    return qwq[x]=r+(1<<23)*t;
}
int b[23][205][205];
bool vb[23][205][205];
inline void Next(int cs){
    for(register int i=1; i<=n; i++){
        for(register int j=1; j<=n; j++){
            for(register int k=1; k<=n; k++){
                b[cs][i][k]=(b[cs][i][k]+1ll*b[cs-1][i][j]*b[cs-1][j][k])%pp;
                if(vb[cs-1][i][j]&&vb[cs-1][j][k]) vb[cs][i][k]=1;
            }
        }
    }
}
ll c[205][205],d[205][205];
bool vc[205][205],vd[205][205];
inline void Mul(int cs){
    for(register int i=1; i<=n; i++){
        for(register int j=1; j<=n; j++){
            d[i][j]=c[i][j];
            c[i][j]=0;
            vd[i][j]=vc[i][j];
            vc[i][j]=0;
        }
    }
    for(register int i=1; i<=n; i++){
        for(register int j=1; j<=n; j++){
            for(register int k=1; k<=n; k++){
                c[i][k]=(c[i][k]+1ll*d[i][j]*b[cs][j][k])%pp;
                if(vd[i][j]&vb[cs][j][k]) vc[i][k]=1;
            }
        }
    }
}
int t[205],tmp2[205][205];
bool td[205];
int val[205],nval[205];
bool zero[205],nzero[205];
signed main(){
    cin.tie(0);
    ios::sync_with_stdio(false);
    initlog();
    cin>>n>>m>>q;
    for(register int i=1; i<=n; i++){
        tmp[i][i]=1;
        tmp2[i][i]=1;
    }
    while(m--){
        int x,u,v;
        cin>>x>>u>>v;
        for(register int i=1; i<=n; i++){
            t[i]=tmp[u][i];
            td[i]=tmp2[u][i];
        }
        for(register int i=1; i<=n; i++){
            tmp[x][i]=(t[i]+tmp[v][i])%pp;
            tmp2[x][i]=td[i]||tmp2[v][i];
        }
    }
    for(register int i=1; i<=n; i++){
        for(register int j=1; j<=n; j++){
            b[0][i][j]=tmp[i][j];
            vb[0][i][j]=tmp2[i][j];
        }
    }
    for(register int i=1; i<=20; i++) Next(i);
    for(register int i=1; i<=q; i++){
        int kk;
        cin>>kk;
        for(register int j=1; j<=n; j++){
            cin>>a[i][j];
            zero[j]=(a[i][j]==0);
            val[j]=zero[j]?0:getlog(a[i][j]);
        }
        for(register int bit=0; bit<20; bit++){
            if(!((kk>>bit)&1)) continue;
            for(register int j=1; j<=n; j++){
                nzero[j]=0;
                for(register int t=1; t<=n; t++){
                    if(vb[bit][j][t]&&zero[t]){
                        nzero[j]=1;
                        break;
                    }
                }
                nval[j]=0;
                if(nzero[j]) continue;
                unsigned long long sum=0;
                for(register int l=1; l<=n; l+=16){
                    unsigned long long s=0;
                    int r=min(n,l+15);
                    for(register int t=l; t<=r; t++) s+=1ull*b[bit][j][t]*val[t];
                    sum+=s%pp;
                }
                nval[j]=sum%pp;
            }
            for(register int j=1; j<=n; j++){
                val[j]=nval[j];
                zero[j]=nzero[j];
            }
        }
        for(register int j=1; j<=n; j++) cout<<(zero[j]?0:qpow(3,val[j]))<<" ";
        cout<<"\n";
    }
    return 0;
}
```
