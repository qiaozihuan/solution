求树上选 $j$ 个点重心最大个数。

当 $2\nmid j$ 时答案为 $1$。$2\mid j$ 时有经典结论：可能的重心为一条链。不难证明。

考虑链 $(u,v)$ 的贡献，特判 $u=v$（对所有答案 chkmax $1$）。设两侧子树大小为 $s_u,s_v$，则会对 $ans_2,\dots,ans_{2\min(s_u,s_v)}$ chkmax $dis(u,v)$。

使用点分治，按 $s$ 排序后维护深度最大点和其余子树深度最大点即可。时间复杂度 $O(n\log^2n)$，使用桶排即可 $O(n\log n)$，但是我没写。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define TIME chrono::duration_cast<chrono::milliseconds>(chrono::high_resolution_clock::now().time_since_epoch()).count()
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
#define pb push_back
#define clr clear
using namespace std;
namespace ax_by_c{
typedef pair<int,int> pii;
constexpr int N=2e5+5;
inline int frint(){int n=0;char c=getchar();while(c<'0'||'9'<c)c=getchar();while('0'<=c&&c<='9')n=n*10+c-48,c=getchar();return n;}
void wrint(int x){if(x>9)wrint(x/10);putchar(x%10+48);}
inline void chkmax(int &x,int y){(x<y)?(x=y):(0);}
int n,ans[N];vector<int>g[N];
bool rem[N];int asz,rt,rtv,sz[N],de[N];
void dfs(int u,int fa){int w=0;sz[u]=1;for(auto v:g[u])if(v!=fa&&!rem[v])de[v]=de[u]+1,dfs(v,u),sz[u]+=sz[v],chkmax(w,sz[v]);chkmax(w,asz-sz[u]);if(w<rtv)rtv=w,rt=u;}
vector<pii>nds;void dfs1(int u,int fa,int o){nds.pb({u,o}),chkmax(ans[min(sz[rt]-sz[o],sz[u])],de[u]+1);for(auto v:g[u])if(v!=fa&&!rem[v])dfs1(v,u,o);}
inline bool cmp(const pii &p,const pii &q){return sz[p.first]>sz[q.first];}
void dfz(int p,int sz_){
    asz=sz_,rtv=n,dfs(p,0),p=rt,de[p]=0,dfs(p,0);
    nds.clr();for(auto v:g[p])if(!rem[v])dfs1(v,p,v);
    sort(nds.begin(),nds.end(),cmp);
    pii fi={-1,0},se={-1,0};for(auto it:nds){
        if(fi.second&&fi.second!=it.second)chkmax(ans[sz[it.first]],fi.first+de[it.first]+1);
        if(se.second&&se.second!=it.second)chkmax(ans[sz[it.first]],se.first+de[it.first]+1);
        pii t={de[it.first],it.second};
        if(fi.second==t.second){if(fi.first<t.first)fi=t;}
        else if(fi.first<t.first)se=fi,fi=t;
        else if(se.first<t.first)se=t;
    }
    rem[p]=1;for(auto v:g[p])if(!rem[v])dfz(v,sz[v]);
}
void main(){
    n=frint();rep(_,1,n-1){int u,v;u=frint(),v=frint();g[u].pb(v),g[v].pb(u);}
    dfz(1,n);chkmax(ans[n],1);per(i,n,1)chkmax(ans[i-1],ans[i]);
    rep(i,1,n)wrint((i&1)?(1):(ans[i>>1])),putchar('\n');
}
}
int main(){
    auto _Tst=TIME;
    ax_by_c::main();
    auto _Ted=TIME;
    cerr<<"\nTIME:"<<_Ted-_Tst<<'\n';
    return 0;
}
/*
ulimit -s 262144
g++ -O2 -std=c++14 -static A.cpp -o A.exe
g++ -O2 -std=c++14 -fsanitize=address,leak,undefined A.cpp -o A.exe
./A.exe
*/
```
:::
