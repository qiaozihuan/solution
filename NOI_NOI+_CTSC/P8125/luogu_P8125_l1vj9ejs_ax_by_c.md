对于 $t_i\le T$，有 $\forall j\in[i,\min(i+T-t_i,n)],t_j\le T$。相当于被这些区间的交覆盖的 $j$ 会造反，而放置床垫则相当于将跨过该位置的区间截断。

考虑判断能否使一些 $j$ 不造反。设 $w_j$ 为包含 $j$ 的区间左端点最大值，则要求 $[w_j,j)$ 中放置床垫，或不存在 $w_j$。

注意到不存在 $w_p<w_q<p<q$，那么 $[w_j,j)$ 只会相交或相离。令每个区间向包含其的最小区间连边，则会形成森林。

此时放置床垫相当于给某条到根链打标记，不造反个数即为有标记点数加不存在 $w_j$ 的个数，需要在 $D$ 次打标记后最大化有标记个数。

注意到最长链一定会选（调整法易证），可以将其切除后递归进行。不难发现这等价于长链剖分，于是长链剖分后选择前 $D$ 长的链即可。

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
constexpr int N=2e6+5;
inline int frint(){int n=0;char c=getchar();while(c<'0'||'9'<c)c=getchar();while('0'<=c&&c<='9')n=n*10+c-48,c=getchar();return n;}
void wrint(int x){if(x>9)wrint(x/10);putchar(x%10+48);}
int n,m,k,a[N];
int w[N],nxt[N];int getnxt(int u){return (nxt[u]==u)?(u):(nxt[u]=getnxt(nxt[u]));}
int idx;pii as[N];inline bool cmp(const pii &x,const pii &y){return x.second<y.second||(x.second==y.second&&x.first>y.first);}
vector<int>g[N];int stk[N],top;
vector<int>ws;
int dfs(int u){
    vector<int>ls;for(auto v:g[u])ls.pb(dfs(v));sort(ls.begin(),ls.end(),greater<int>());
    while(ls.size()>1)ws.pb(ls.back()),ls.pop_back();
    if(ls.empty())ls.pb(0);return ls[0]+1;
}
void main(){
    n=frint(),m=frint(),k=frint();rep(i,1,n)a[i]=frint();
    rep(i,1,n+1)nxt[i]=i,w[i]=n+1;per(i,n,1){
        if(a[i]>k)continue;int r=min(i+k-a[i],n),p=i;
        while((p=getnxt(p))<=r)w[p]=i,nxt[p]=p+1;
    }
    as[++idx]={0,n+1};rep(i,1,n)if(w[i]<i)as[++idx]={w[i],i-1};sort(as+1,as+1+idx,cmp);
    rep(i,1,idx){
        while(top&&as[i].first<=as[stk[top]].first&&as[stk[top]].second<=as[i].second)g[i].pb(stk[top--]);
        stk[++top]=i;
    }
    ws.pb(dfs(idx)-1),sort(ws.begin(),ws.end(),greater<int>());
    int ans=0;rep(i,0,min((int)ws.size()-1,m-1))ans+=ws[i];
    rep(i,1,n)if(w[i]==n+1)ans++;wrint(n-ans),putchar('\n');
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
ulimit -s 524288
g++ -O2 -std=c++14 -static A.cpp -o A.exe
g++ -O2 -std=c++14 -fsanitize=address,leak,undefined A.cpp -o A.exe
./A.exe
*/
```
:::
