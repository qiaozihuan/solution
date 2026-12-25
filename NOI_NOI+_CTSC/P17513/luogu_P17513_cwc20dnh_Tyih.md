# Solution

怎么说，感觉挺经典的。

首先 AC 自动机，然后发现转移可以用矩阵表示。

设字符串总长为 $M$，直接矩阵快速幂的复杂度是 $\mathcal{O}(KM^3\log L)$ 的，应该过不去。

然后发现一个 $1\times M$ 和 $M\times M$ 的矩乘的复杂度是 $\mathcal{O}(M^2)$ 的，所以可以预处理所有矩阵的 $2$ 次方幂，然后快速幂就是 $M^2\log L$ 的了。

总复杂度 $\mathcal{O}(M^3\log L+KM^2\log L)$。

# Code

```cpp
#include<bits/stdc++.h>
#define IOS cin.tie(0),cout.tie(0),ios::sync_with_stdio(0)
#define ll long long
#define db double
#define pb push_back
#define eb emplace_back
#define MS(x,y) memset(x,y,sizeof(x))
#define MC(x,y) memcpy(x,y,sizeof(x))
#define PLL pair<ll,ll>
#define PII pair<int,int>
//#define Tp template<typename T>
//#define Ts template<typename T,typename ...args>
#define lb(x) ((x)&(-x))
using namespace std;
const int N=1e2+20,M=1e5+20;
const ll INF=1ll<<60,mod=998244353;
inline int add(ll x){
    return x-mod*(x>=mod);
}
inline int del(ll x){
    return x+mod*(x<0);
}
int Mx;
struct Matrix{
    int s[N][N];
    Matrix(){MS(s,0);}
    inline Matrix operator * (const Matrix &xx) const{
        Matrix tp;
        for(int i=0;i<=Mx;i++){
            for(int j=0;j<=Mx;j++){
                for(int k=0;k<=Mx;k++){
                    tp.s[i][j]=add(tp.s[i][j]+1ll*s[i][k]*xx.s[k][j]%mod);
                }
            }
        }
        return tp;
    } 
}base,pw[N],zro;
struct Vector{
    int s[N];
    Vector(){MS(s,0);}
    inline Vector operator * (const Matrix &xx) const{
        Vector tp;
        for(int j=0;j<=Mx;j++){
            for(int k=0;k<=Mx;k++){
                tp.s[j]=add(tp.s[j]+1ll*s[k]*xx.s[k][j]%mod);
            }
        }
        return tp;        
    }    
}f;
namespace AC{
    struct node{
        int fail,s[30];
        #define son(p,ch) tr[p].s[ch]
        #define fail(p) tr[p].fail
    }tr[N];
    int cnt;
    vector<int> to[N];
    bool w[N];
    void insert(string t){
        int p=0;
        for(int i=0;i<t.size();i++){
            int ch=t[i]-'a'+1;
            if(!son(p,ch)) son(p,ch)=++cnt;
            p=son(p,ch);
        }
        w[p]=1;
    }
    void dfs(int u){
        for(int v:to[u]) w[v]|=w[u],dfs(v);
    }
    void Build(){
        queue<int> q;
        for(int u:tr[0].s) if(u) q.push(u);
        while(!q.empty()){
            int u=q.front();q.pop();
            for(int c=1;c<=26;c++){
                if(son(u,c)){
                    fail(son(u,c))=son(fail(u),c);
                    q.push(son(u,c));
                }
                else son(u,c)=son(fail(u),c);
            }
        }
        for(int i=1;i<=cnt;i++) to[fail(i)].pb(i);
        dfs(0);
        for(int i=0;i<=cnt;i++) zro.s[i][i]=1;
        for(int i=0;i<=cnt;i++){
            for(int c=1;c<=26;c++){
                base.s[i][son(i,c)]=add(base.s[i][son(i,c)]+(!w[son(i,c)]));
            }
        }
    }
    void calc(int c){
        Vector g;
        for(int i=0;i<=cnt;i++){
            if(!w[son(i,c)]) g.s[son(i,c)]=add(g.s[son(i,c)]+f.s[i]);
        }
        f=g;
    }
}
namespace H_H{
    ll L;
    int k,n;
    pair<ll,int> p[N*5];
    inline void qpow(Vector &f,ll x){
        if(!x) return ;
        int tp=1;
        for(;x;x>>=1,tp++) if(x&1) f=f*pw[tp];
    }
    int main(){
        cin>>L>>k>>n;
        for(int i=1;i<=k;i++){
            ll pos;char c;cin>>pos>>c;
            p[i]={pos,c-'a'+1};
        }
        sort(p+1,p+1+k);
        for(int i=1;i<=n;i++){
            string s;cin>>s;
            Mx+=s.size();
            AC::insert(s);
        }
        AC::Build();
        pw[1]=base;
        for(int i=2;i<=64;i++) pw[i]=pw[i-1]*pw[i-1];
        f.s[0]=1;
        for(int i=1;i<=k;i++){
            qpow(f,p[i].first-p[i-1].first-1);
            int c=p[i].second;
            AC::calc(c);
        }
        qpow(f,L-p[k].first);       
        ll ans=0;
        for(int i=0;i<=Mx;i++) ans=add(ans+f.s[i]);
        cout<<ans<<"\n";
        return 0;
    }
}
int main(){ 
    // freopen("1.in","r",stdin);
    // freopen("1.out","w",stdout);
    IOS;H_H::main();
    // cerr<<(db)clock()/CLOCKS_PER_SEC<<"\n";
    return 0;
}
```
