## 做法


首先考虑 $O(n^2\log^2 V)$ 做法，枚举 $a_i,a_j$ 并钦定 $a_i$ 为式子中的 $\min(a_i \oplus k,a_j \oplus k)$。那么我们要求 $a_i \oplus k<a_j \oplus k$。发现当我们已知 $a_i,a_j$ 时，$k$ 的取值仅与 $a_i$ 和 $a_j$ 在二进制上的第一个不同的位有关，会要求 $k$ 的这一位为一个给定值。

然后再拆位，对每一位统计其贡献。枚举一位并钦定 $a_i \oplus k$ 的这一位为 $1$，发现这也相当于要求 $k$ 的某一位为一个给定值。

现在问题为钦定了 $k$ 的某两位为给定值，计数 $\leq m$ 的 $k$。考虑从高位往低位 DP，分别记当前是否顶着 $m$ 的方案数（即前面是否已经有一位比 $m$ 小了），转移见代码。以上是 $O(n^2\log^2 V)$ 做法。

继续优化，发现我们只需要枚举 $i,j$ 二进制下第一个不同位，然后用 Trie 计算有多少个二进制下第一个不同位等于 $x$ 的 $j$ 即可。发现此时复杂度是 $O(n\log^3 V)$。然而总共的钦定两位的方案只有 $O(\log^2 V)$ 个，预处理即可做到 $O(\log^3 V+n\log^2 V)$。总时间复杂度 $O(n\log^2 V)$。

## 代码

可能要注意常数。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define pii pair<ll,ll>
#define fi first
#define se second
#define i128 __int128
#define ALL(x) x.begin(),x.end()
#define popcount(x) __builtin_popcountll(x)
#ifdef LOCAL
#include "debug.h"
#else
#define debug(...) 42
#endif
using namespace std;
const int INF=1e18;
const int N=200005;
const int MOD1=1e9+7,MOD2=998244353;
const int MOD=MOD1;
template<class T>
using must_int=enable_if_t<is_integral<T>::value,int>;
template<int P>
struct modint{
    static constexpr signed mod=P;
    unsigned v;
    modint():v(0){}
    template<class T,must_int<T> =0>
    modint(T x){x%=mod;v=x<0?x+mod:x;}
    modint operator+()const{return *this;}
    modint operator-()const{modint res;res.v=v?mod-v:0;return res;}
    friend int raw(const modint&self){return self.v;}
    friend ostream& operator<<(ostream& os,const modint&self){return os<<self.v;}
    modint& operator+=(modint rhs){v+=rhs.v;if(v>=mod)v-=mod;return *this;}
    modint& operator-=(modint rhs){v-=rhs.v;if(v>=mod)v+=mod;return *this;}
    modint& operator*=(modint rhs){v=1ull*v*rhs.v%mod;return *this;}
    modint& operator/=(modint rhs){return *this*=qpow(rhs,mod-2);}
    template<class T,must_int<T> =0>
    friend modint qpow(modint a,T b){
        modint r=1;
        for(;b;b>>=1,a*=a)if(b&1)r*=a;
        return r;
    }
    friend modint operator+(modint lhs,modint rhs){return lhs+=rhs;}
    friend modint operator+(modint lhs,int rhs){return lhs+=(modint)rhs;}
    friend modint operator+(int lhs,modint rhs){return (modint)lhs+=rhs;}
    friend modint operator-(modint lhs,modint rhs){return lhs-=rhs;}
    friend modint operator-(modint lhs,int rhs){return lhs-=(modint)rhs;}
    friend modint operator-(int lhs,modint rhs){return (modint)lhs-=rhs;}
    friend modint operator*(modint lhs,modint rhs){return lhs*=rhs;}
    friend modint operator*(modint lhs,int rhs){return lhs*=(modint)rhs;}
    friend modint operator*(int lhs,modint rhs){return (modint)lhs*=rhs;}
    friend modint operator/(modint lhs,modint rhs){return lhs/=rhs;}
    friend modint operator/(modint lhs,int rhs){return lhs/=(modint)rhs;}
    friend modint operator/(int lhs,modint rhs){return (modint)lhs/=rhs;}
    bool operator==(modint rhs)const{return v==rhs.v;}
    bool operator!=(modint rhs)const{return v!=rhs.v;}
    explicit operator unsigned()const{return v;}
};
template <int P>
string to_string(modint<P> x) { return std::to_string(x.v); }
using mint = modint<MOD2>;
int n,m;
int a[N];
int w[N];
unordered_map<int,int> mp;
struct IO{char buf[(1<<20)],*p1,*p2;char pbuf[(1<<20)],*pp;IO():p1(buf),p2(buf),pp(pbuf){}~IO(){fwrite(pbuf,1,pp-pbuf,stdout);}char gc(){if(p1==p2)p2=(p1=buf)+fread(buf,1,(1<<20),stdin);return p1==p2?' ':*p1++;}bool blank(char ch){return ch==' '||ch=='\n'||ch=='\r'||ch=='\t';}template<class T>void read(T&x){double tmp=1;bool sign=0;x=0;char ch=gc();for(;!(ch>='0'&&ch<='9');ch=gc())if(ch=='-')sign=1;for(;(ch>='0'&&ch<='9');ch=gc())x=x*10+(ch-'0');if(ch=='.')for(ch=gc();(ch>='0'&&ch<='9');ch=gc())tmp/=10.0,x+=tmp*(ch-'0');if(sign)x=-x;}void read(char*s){char ch=gc();for(;blank(ch);ch=gc());for(;!blank(ch);ch=gc())*s++=ch;*s=0;}void read(char&c){for(c=gc();blank(c);c=gc());}void push(const char&c){if(pp-pbuf==(1<<20))fwrite(pbuf,1,(1<<20),stdout),pp=pbuf;*pp++=c;}template<class T>void write(T x){if(x<0)x=-x,push('-');static T sta[35];T top=0;do{sta[top++]=x%10,x/=10;}while(x);while(top)push(sta[--top]+'0');}template<class T>void write(T x,char lastChar){write(x),push(lastChar);}}io;
mint calc(int pos1,int v1,int pos2,int v2){
    mint s0=0,s1=1;
    for(int l=29;l>=0;l--){
        if(l==pos1){
            if(v1){
                if(!((m>>l)&1)){
                    s1=0;
                }
            }else{
                if((m>>l)&1){
                    s0+=s1;
                    s1=0;
                }
            }
            continue;
        }
        if(l==pos2){
            if(v2){
                if(!((m>>l)&1)){
                    s1=0;
                }
            }else{
                if((m>>l)&1){
                    s0+=s1;
                    s1=0;
                }
            }
            continue;
        }
        if((m>>l)&1){
            s0=s0+s0+s1;
        }else{
            s0=s0+s0;
        }
    }
    return s0+s1;
}
mint f[35][2][35][2];
struct Trie{
    int tr[30*N][2];
    int siz[30*N][2];
    int tot=0;
    void insert(int x){
        int now=0;
        for(int i=29;i>=0;i--){
            if(!tr[now][(x>>i)&1]){
                tr[now][(x>>i)&1]=++tot;
            }
            siz[now][(x>>i)&1]++;
            now=tr[now][(x>>i)&1];
        }
    }
    int query(int x,int k){
        int now=0;
        for(int i=29;i>k;i--){
            if(!tr[now][(x>>i)&1]){
                tr[now][(x>>i)&1]=++tot;
            }
            now=tr[now][(x>>i)&1];
        }
        return siz[now][!((x>>k)&1)];
    }
}T;
void solve_(){
    io.read(n),io.read(m);
    for(int i=1;i<=n;i++){
        io.read(a[i]);
        T.insert(a[i]);
        mp[a[i]]++;
    }
    sort(a+1,a+n+1);
    n=unique(a+1,a+n+1)-(a+1);
    for(int i=1;i<=n;i++){
        w[i]=mp[a[i]];
    }
    mint ans=0;
    for(int i=1;i<=n;i++){
        for(int k=29;k>=0;k--){
            mint s0=0,s1=1;
            for(int l=29;l>=0;l--){
                if(l==k){
                    if(((a[i]>>k)&1)){
                        if((m>>l)&1){
                            s0+=s1;
                            s1=0;
                        }
                    }else{
                        if(!((m>>l)&1)){
                            s1=0;
                        }
                    }
                    continue;
                }
                if((m>>l)&1){
                    s0=2*s0+s1;
                }else{
                    s0=2*s0;
                }
            }
            ans+=(mint)(1<<k)*(s0+s1)*w[i]*w[i];
        }
    }
    for(int i=0;i<=29;i++){
        for(int j=0;j<=1;j++){
            for(int k=i+1;k<=29;k++){
                for(int l=0;l<=1;l++){
                    f[i][j][k][l]=calc(i,j,k,l);
                    f[k][l][i][j]=f[i][j][k][l];
                }
            }
        }
    }
    for(int i=1;i<=n;i++){
        for(int lcp=0;lcp<=29;lcp++){
            int cnt=T.query(a[i],lcp);
            for(int k=0;k<=29;k++){
                if(k==lcp)continue;
                ans+=(1<<k)*f[lcp][((a[i]>>lcp)&1)][k][!((a[i]>>k)&1)]*w[i]*cnt*2;
            }
        }
    }
    io.write(ans.v);
}
signed main(){
    int testcase,multitest=0;
    if(multitest)cin>>testcase;
    else testcase=1;
    while(testcase--){
        solve_();
    }
    return 0;
}
```
