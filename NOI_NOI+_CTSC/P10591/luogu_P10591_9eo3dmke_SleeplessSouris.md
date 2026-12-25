看到这种图计数题就先枚举点做法，尝试一些状压做法，但是发现所有边的异或是同步进行的，出现很多问题。

在若干尝试之后容易想到强制钦定一些点集 $S_1,S_2,\dots,S_k$，他们两两之间没有连边，而内部则任意。

这种情况下，我们可以将点集之间的边作为状态的一个二进制位，那么一个方案满足要求当且仅当选中的边的状态异或和为 $0$，可以用线性基解决。

比较关键的是如何考虑一种点集的系数。设 $f_i$ 为钦定 $i$ 个连通块的方案数，$g_i$ 为恰好 $i$ 个连通块的方案数，那么容易得到 $f_i=\sum\limits_{i\le j\le n}S2(j,i)g_j$，其中 $S2$ 为第二类斯特林数。可以直接做一步斯特林反演，得到 $g_{i}=\sum\limits_{i\le j\le n}(-1)^{j-i}S1(j,i)f_{j}$，其中 $S1$ 为第一类斯特林数。

现在要求 $g_1$，代入容易得到，$g_1=\sum\limits_{1\le j\le n}(-1)^{j-1}(j-1)!f_j$。

时间复杂度 $\mathcal O(\mathrm{bell}(n)\mathrm{poly}(n))$。

```cpp
#include<bits/stdc++.h>
typedef long long ll;
typedef long double ld;
typedef unsigned long long ull;
#define pii pair<ll,ll>
#define rep(i,a,b) for(ll i=(a);i<=(b);++i)
#define per(i,a,b) for(ll i=(a);i>=(b);--i)
using namespace std;
bool Mbe;
ll read(){
    ll x=0,f=1;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
    return x*f;
}
void write(ll x){
    if(x<0)putchar('-'),x=-x;
    if(x>9)write(x/10);
    putchar(x%10+'0');
}
ll m,n,sta[69],ch[69],bin[69],tot,ans,rsta[69],id[12][12],fac[11];
struct Basis{
    ll d[69],cnt;
    void clear(){
        memset(d,0,sizeof(d));
        cnt=0;
    }
    void Ins(ll x){
        per(i,46,0){
            if(!((x>>i)&1))continue;
            if(!d[i])return d[i]=x,cnt++,void();
            x^=d[i];
        }
    }
}B;
void calc(ll ct){
    rep(i,0,ct+1)bin[i]=0;
    B.clear();
    rep(i,1,n)bin[ch[i]]++;
    memset(rsta,0,sizeof(rsta));
    rep(i,1,n){
        rep(j,i+1,n){
            if(ch[i]==ch[j])continue;
            rep(k,1,m){
                rsta[k]<<=1;
                if((sta[k]>>(id[i][j]-1))&1)rsta[k]++;
            }
        }
    }
    rep(k,1,m)B.Ins(rsta[k]);
    ll coef=(1ll<<(m-B.cnt))*fac[ct-1];
    if(ct&1)ans+=coef;
    else ans-=coef;
}
void dfs(ll x,ll ct){
    if(x==n+1){
        calc(ct);
        return;
    }
    rep(i,1,ct+1){
        ch[x]=i;
        dfs(x+1,max(ct,i));
    }
}
char s[60];
bool Med;
int main(){
    cerr<<fabs(&Med-&Mbe)/1048576.0<<"MB\n";
    m=read();
    rep(i,1,m){
        scanf("%s",s+1);
        ll len=strlen(s+1);
        n=0;
        while(n*(n-1)/2<len)n++;
        rep(j,1,len){
            if(s[j]=='1')sta[i]|=(1ll<<(j-1));
        }
    }
    fac[0]=1;
    rep(i,1,n)fac[i]=fac[i-1]*i;
    rep(i,1,n){
        rep(j,i+1,n)id[i][j]=++tot;
    }
    dfs(1,0);
    write(ans);
    return 0;
}
```
