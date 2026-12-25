首先，我们先想一些两次方的暴力。我们对于每一个 $T$，暴力枚举三段的分界 $i,j$，那么我们只需要判断 $T[1\dots i],T[i+1\dots j],T[j+1\dots n]$ 是否都是某个 $S$ 的前缀或后缀即可。维护每个 $S$ 的前缀和后缀的哈希值，判断这三段是否都在这个哈希值集合里即可。

注意到前后缀都具有单调性，即若一个字符串 $S$ 是一个字符串 $T$ 的前缀，那么 $S$ 的前缀也一定是 $T$ 的前缀。因此，我们可以对于每一个第一段结尾位置 $i$，二分找出最大的下标 $r_i$ 使得 $T[i\dots r_i]$ 是某一个 $S$ 的前缀，也可以对每一个最后一段开始的位置 $j$ 求出最小的 $l_j$ 使得 $T[l_j\dots j]$ 是某一个 $S$ 的后缀。我们只需要求出每个区间里有多少个对应的前缀或后缀是合法的，这只需要提前处理出前缀和就可以回答了。

下面就是去重，因为我们会在中间一段既是前缀也是后缀的情况算重。注意到我们要求的东西本质上是对每一个 $i$ 求出有多少 $j$ 满足 $i\le j\le r_i$，且 $l_j\le i$，这是一个二维数点的形式，提前处理好每个 $i$ 满足 $l_j\le i$ 的 $j$，顺序扫描拿树状数组维护就过了。

::::success[AC Code，但是几乎最劣解]
```cpp
#include<bits/stdc++.h>
#ifndef __linux__
#define gc getchar
#define pc putchar
#else
#define gc getchar_unlocked
#define pc putchar_unlocked
#endif
#define ll long long
#define i128 __int128
#define ull unsigned long long
#define ui unsigned int
#define pii pair<int,int>
#define pll pair<ll,ll>
#define pull pair<ull,ull>
#define db double
#define ld long double
#define fi first
#define se second
#define vi vector<int>
#define rep(i,a,b) for(int i=a;i<=b;++i)
#define per(i,a,b) for(int i=a;i>=b;--i)
#define debug(x) cerr<<#x<<'='<<x<<'\n'
using namespace std;
namespace IO{
    template<typename T>
    inline void read(T &x){
        x=0;bool f=1;
        char c=gc();
        while(c<'0'||c>'9'){if(c=='-')f=0;c=gc();}
        while(c>='0'&&c<='9') x=(x<<1)+(x<<3)+(c^48),c=gc();
        x=f?x:-x;
    }
    template<typename T>
    void write(T x){
        if(x<0) pc('-'),x=-x;
        if(x>9) write(x/10);
        pc(x%10+'0');
    }
    inline void read(char &x){while(isspace(x=gc()));}
    inline void read(string &x){
        x.clear();
        char c=gc();
        while(isspace(c)&&c!=EOF) c=gc();
        while(!isspace(c)&&c!=EOF) x.push_back(c),c=gc();
    }
    inline void write(char x){pc(x);}
    inline void write(string x){for(auto c:x) pc(c);}
};using namespace IO;
const int N=5e5+5;
const ull bse=2539;
int n,m;
int sum[N];
string s[N],t[N];
unordered_set<ull>vis,v1,v2;
ull hsh[N],pw[N];
inline ull gethsh(int l,int r){
    return hsh[r]-hsh[l-1]*pw[r-l+1];
}
struct BIT{
    ll c[N],n;
    inline void clear(int len){n=len;rep(i,1,n)c[i]=0;}
    inline int lb(int x){return x&-x;}
    inline void add(int x,int k){for(;x<=n;x+=lb(x))c[x]+=k;}
    inline ll ask(int x){ll ans=0;for(;x;x-=lb(x))ans+=c[x];return ans;}
    inline ll ask(int l,int r){return ask(r)-ask(l-1);}
}bit;
struct node{
    int p1,p2;
}o[N];
vector<int>v[N];
signed main(){
    pw[0]=1;rep(i,1,N-5) pw[i]=pw[i-1]*bse;
    read(n),read(m);
    rep(i,1,n){
        read(s[i]);int len=s[i].size();s[i]=" "+s[i];
        rep(j,1,len) hsh[j]=hsh[j-1]*bse+s[i][j];
        rep(j,1,len){
            vis.insert(hsh[j]),vis.insert(gethsh(j,len));
            v1.insert(hsh[j]),v2.insert(gethsh(j,len));
        }
    }
    rep(k,1,m){
        read(t[k]);int len=t[k].size();t[k]=" "+t[k];
        rep(i,1,len) hsh[i]=hsh[i-1]*bse+t[k][i];
        ll ans=0;
        //pre
        rep(i,1,len-1) sum[i]=sum[i-1]+(vis.count(gethsh(i+1,len)));
        rep(i,1,len-2){
            if(!vis.count(hsh[i])) continue;
            int l=i+1,r=len-1;o[i].p1=i;
            while(l<=r){
                int mid=(l+r)>>1;
                if(v1.count(gethsh(i+1,mid))) l=mid+1,o[i].p1=mid;
                else r=mid-1;
            }
            // debug(p1);
            ans+=sum[o[i].p1]-sum[i];
        }
        //suf
        sum[len+1]=0;
        per(i,len,2) sum[i]=sum[i+1]+(vis.count(hsh[i-1]));
        per(i,len,3){
            if(!vis.count(gethsh(i,len))) continue;
            int l=2,r=i-1;o[i].p2=i;
            while(l<=r){
                int mid=(l+r)>>1;
                if(v2.count(gethsh(mid,i-1))) r=mid-1,o[i].p2=mid;
                else l=mid+1;
            }
            // debug(p2);
            ans+=sum[o[i].p2]-sum[i];
        }
        //pre and suf
        bit.clear(len);
        rep(i,1,len) v[i].clear();
        rep(i,2,len-1){
            if(vis.count(gethsh(i+1,len))&&o[i+1].p2<=i) v[o[i+1].p2].push_back(i);
        }
        rep(i,2,len){
            for(int r:v[i]) bit.add(r,1);
            if(vis.count(hsh[i-1])&&o[i-1].p1>=i) ans-=bit.ask(i,min(len-1,o[i-1].p1));
        }
        write(ans),pc('\n');
    }
    return 0;
}
```

::::
