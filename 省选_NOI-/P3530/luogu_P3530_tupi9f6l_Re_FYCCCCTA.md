[P3530 [POI 2012] FES-Festival](https://www.luogu.com.cn/problem/P3530)

用差分约束建出图。首先有负环无解。第一种限制代表一条双向边，第二种限制代表一条单项边。考虑一个强连通分量，**在此题中，强连通意味着这些点中任意两点的差值都是确定的，并且如果这个强连通分量有数字 $l,r$，可得 $[l,r]$ 中任意的数字都有**。原因是：双向边连接的两点在同一 SCC 中。如果单项边 $a\rightarrow b$ 连接的两点同一 SCC 且 $a,b$ 间无双向边连接，则 $b\rightarrow a$ 有一条双向边，此时两者代表的值相等。

简单推导可知 SCC 中任意两点的最短路就是这两个点的可能的最大差值。则数值种类数就是这个 SCC 中任意两点间的最短路的最大值。

两个不同 SCC 一定是用 $a\le b$ 的限制连接的，因此我们总是可以把不同 SCC 之间的差距拉的无穷大使两者中没有相同的数值。**因此答案就是所有 SCC 的最短路最大值之和。**

---

```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
#define FOR(i,a,b) for(int i=(a),E##i=(b);i<=E##i;i++)
#define REV(i,a,b) for(int i=(a),E##i=(b);i>=E##i;i--)
#define CLOSE_TIE ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
#define psbk push_back
#define endl '\n'
template <typename T>
void _outval(string s,int p,const T &t) {cout<<s.substr(p,s.length()-p)<<'='<<t<<endl; }
template <typename T, typename... Args>
void _outval(string s,int p,const T &t,const Args &...rest){
    string n=""; while(s[p]!=',') n+=s[p++]; cout<<n<<'='<<t<<", ";
    _outval(s,p+1,rest...);
}
#define outval(...) _outval(#__VA_ARGS__,0,__VA_ARGS__)
#define outarr(a,be,ed)\
{cout<<(#a)<<": ";\
FOR(iiii,be,ed)cout<<'['<<iiii<<"]="<<a[iiii]<<", "; cout<<endl;}
const int N=605;
int n,m1,m2,dfn[N],low[N],tot,bel[N],ans,f[N][N];
bool ins[N];
stack<int> s;
vector<int> e[N];
vector<int> p[N];
void dfs(int u){
    low[u]=dfn[u]=++dfn[0];
    s.push(u); ins[u]=1;
    for(int v:e[u]){
        if(!dfn[v]){
            dfs(v);
            low[u]=min(low[u],low[v]);
        }else if(ins[v]) low[u]=min(low[u],dfn[v]);
    }
    if(dfn[u]==low[u]){
        ++tot;
        while(s.top()!=u){
            ins[s.top()]=0,bel[s.top()]=tot,p[tot].psbk(s.top());
            s.pop();
		}
        ins[s.top()]=0,bel[s.top()]=tot,p[tot].psbk(s.top());
        s.pop();
    }
}
int main(){
    CLOSE_TIE
    cin>>n>>m1>>m2;
    memset(f,0x3f,sizeof f);
    FOR(i,1,n) f[i][i]=0;
    FOR(i,1,m1){
        int a,b; cin>>a>>b;
        e[b].psbk(a),e[a].psbk(b);
        f[b][a]=min(f[b][a],-1),f[a][b]=min(f[a][b],1);
    }
    FOR(i,1,m2){
        int a,b; cin>>a>>b;
        e[b].psbk(a);
        f[b][a]=min(f[b][a],0);
    }
    FOR(i,1,n)
        if(!dfn[i]) dfs(i);
    FOR(t,1,tot){
        for(int k:p[t]) for(int i:p[t]) for(int j:p[t])
            f[i][j]=min(f[i][j],f[i][k]+f[k][j]);
        int res=-0x3f3f3f3f;
        for(int i:p[t]) for(int j:p[t]) res=max(res,f[i][j]);
        ans+=res+1;
    }
    FOR(i,1,n)
        if(f[i][i]<0) return cout<<"NIE\n",0;
    if(ans<=0) cout<<"NIE\n";
    else cout<<ans<<endl;
    return 0;
}
```
