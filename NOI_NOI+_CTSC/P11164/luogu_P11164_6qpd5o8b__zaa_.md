首先可以判掉原来就无解的情况。然后考虑一件事情，就是我们如果在前面放了个数 $x$ 那么所有没填的小于 $x$ 的数就必须从小到大填。

于是我们就有一个显然的 DP，就是 $dp_{l,r}$ 表示还有 $l$ 个数是大于当前填的最大的数，$r$ 是小于最大的数的个数。转移也是容易的 $dp_{l,r}=dp_{l,r-1}+\sum_{i=1}^l{dp_{l-i,r+i-1}}=\sum_{i=0}^l dp_{l-i,r+i-1}=dp_{l,r-1}+\sum_{i=0}^{l-1} dp_{l-1-i,r+1+i-1}=dp_{l,r-1}+dp_{l-1,r+1}$。

所以我们变成了问一个网格左上角是 $(0,0)$ 从 $(i,j)$ 每次可以向左走一格，或者向右上角走一格且坐标一直非负的方案数。

可以算出往左走有 $i+j$ 次，往右上走有 $i$ 次，由于我们不能走到负数,于是考虑将往左走看成 $-1$,往右走看成 $+1$,那么某一个前缀不能 $\le -j$,考虑反射容斥,于是可以推出来答案为 $\binom{2*i+j}{i}-\binom{2*i+j}{i-1}$。

最后你用 ST 表随便维护一下就可以了。

## Code
```cpp
#include<bits/stdc++.h>
#define int long long
#define fi first
#define se second
#define pii pair<int,int>
#define ls(x) ((x)*2)
#define rs(x) ((x)*2+1)
#define Debug(...) fprintf(stderr, __VA_ARGS__)
#define For(i,a,b) for(int i=a,i##end=b;i<=i##end;i++)
#define Rof(i,a,b) for(int i=a,i##end=b;i>=i##end;i--)
#define rep(i,  b) for(int i=1,i##end=b;i<=i##end;i++)
using namespace std;
const int N=1e6+5,Mod=1e9+7;
//char buf[(1<<21)+5],*p1,*p2;
//#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
inline void chmx(int &x,int y){(x<y)&&(x=y);}
inline void chmn(int &x,int y){(x>y)&&(x=y);}
//typedef __int128_t i128;
//i128 _base=1;
//inline int mol(int x){return x-Mod*(_base*x>>64);}
//inline void Add(int &x,int y){x=mol(x+y+Mod);}
inline int read(){
    int f=0,x=0;
    char ch=getchar();
    while(!isdigit(ch)){f|=(ch=='-');ch=getchar();}
    while(isdigit(ch)){x=(x<<3)+(x<<1)+(ch^48);ch=getchar();}
    return f?-x:x;
}
int n;
int a[N];
int sta[N],tp,nxt[N];
int lst[N];
int st[N][21];
int ST[N][21];
int lg[N];
inline int calc(int l,int r){
    int k=lg[r-l+1];
    return min(st[l][k],st[r-(1<<k)+1][k]);
}
inline int CALC(int l,int r){
    int k=lg[r-l+1];
    return max(ST[l][k],ST[r-(1<<k)+1][k]);
}
int premx[N],premn[N];
int id[N];
vector<pii>qu[N];
int qmx[N],qL[N],qR[N];
int TR[N];
inline int lowbit(int x){return x&(-x);}
inline void add(int x,int k){
    while(x){
        TR[x]=max(TR[x],k);
        x-=lowbit(x);
    }
}inline int qry(int x){
    int res=0;
    while(x<=n) res=max(res,TR[x]),x+=lowbit(x);
    return res;
}int fac[N],inv[N];
inline int ksm(int a,int b){
    int res=1;
    while(b){
        if(b&1) res=res*a%Mod;
        a=a*a%Mod;
        b>>=1;
    }return res;
}inline int C(int n,int m){
    if(n<m||m<0) return 0;
    return fac[n]*inv[m]%Mod*inv[n-m]%Mod;
}
signed main(){
    //_base=(_base<<64)/Mod;
//  freopen("ex_2.in","r",stdin);
//  freopen("1.out","w",stdout);
    // ios::sync_with_stdio(false);
    // cin.tie(0); cout.tie(0);
    lg[0]=-1;
    For(i,1,N-5) lg[i]=lg[i/2]+1;
    fac[0]=inv[0]=1;
    For(i,1,N-5) fac[i]=fac[i-1]*i%Mod;
    inv[N-5]=ksm(fac[N-5],Mod-2);
    Rof(i,N-6,1)inv[i]=inv[i+1]*(i+1)%Mod;
    n=read();
    For(i,1,n) a[i]=read(),id[a[i]]=i;
    a[n+1]=0;
    sta[++tp]=n+1;
    Rof(i,n,1){
        while(tp&&a[sta[tp]]>a[i])tp--;
        nxt[i]=sta[tp];sta[++tp]=i;
    }sta[tp=1]=n+1;
    For(i,1,n){
        while(tp&&a[sta[tp]]<a[i])tp--;
        lst[i]=sta[tp];sta[++tp]=i;
    }
    For(i,1,n) st[i][0]=1e16,ST[i][0]=a[i];
    For(i,1,n){
        st[lst[i]][0]=min(st[lst[i]][0],nxt[i]);
    }For(j,1,20)For(i,1,n-(1<<j)+1){
        st[i][j]=min(st[i][j-1],st[i+(1<<(j-1))][j-1]);
    }For(j,1,20)For(i,1,n-(1<<j)+1){
        ST[i][j]=max(ST[i][j-1],ST[i+(1<<(j-1))][j-1]);
    }
    int Q=read();
    For(i,1,Q) qL[i]=read(),qR[i]=read(),qu[qR[i]].push_back({qL[i],i});
    For(i,1,n){
        add(lst[i],a[i]);
        for(auto v:qu[i]){
            qmx[v.se]=qry(v.fi);
        }
    }premn[0]=1e16;
    For(i,1,n){
        premx[i]=max(premx[i-1],id[i]);
        premn[i]=min(premn[i-1],id[i]);
    }
    For(ii,1,Q){
        int l=qL[ii],r=qR[ii];
        if(calc(l,r)<=r){
             
            puts("0");
            continue;
        }if(premx[qmx[ii]]>r||premn[qmx[ii]]<l){
            puts("0");
            continue;
        }
        int i=n-CALC(l,r),j=n-i-(r-l+1);
        printf("%lld\n",(C(2*i+j,i)-C(2*i+j,i-1)+Mod)%Mod);
    }
#ifdef LOCAL
    Debug("\nMy Time: %.3lfms\n", (double)clock() / CLOCKS_PER_SEC);
#endif
    return 0;
}

```
