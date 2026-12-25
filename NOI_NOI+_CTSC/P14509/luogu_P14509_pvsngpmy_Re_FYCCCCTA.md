[P14509 树上求值 tree](https://www.luogu.com.cn/problem/P14509)

思路半小时，调试三小时，这就是数据结构。

---

直接统计答案似乎没有什么前途，不妨换一种思路：钦定。对于一个确定的点 $x$，假设它与另一个点 $y$ 的 $\operatorname{LCA}$ 为点 $u$，则点 $y$ 需要满足它在以 $u$ 根的子树内且不在以 $x$ 为根的子树内，特别地，当 $x=u$ 时，点 $y$ 需要在以 $x$ 为根的子树内。因此对于以 $u$ 的一个子节点 $v$ 为根的子树内的所有点，$u$ 对它们的贡献即为 $\sum_{i \in subtree_u} f(i+d_u)-\sum_{i \in subtree_v} f(i+d_v-1)$，$u$ 对它本身的贡献为 $\sum_{i \in subtree_u} f(i+d_u)$。

于是我们就希望可以快速计算 $\sum_{i \in subtree_u} f(i+d_u)$，运用 [P6623 [省选联考 2020 A 卷] 树](https://www.luogu.com.cn/problem/P6623) 的 trick，我们考虑使用 01-Trie 维护，从子节点合并信息。因为子节点的深度是原点深度减去 $1$，故我们需要实现 01-Trie 插入、合并和全局减 $1$。全局减 $1$ 可类比全局加 $1$，可看作每个数二进制最低位的 $1$ 及之前的所有位反转。至于子树加就用 dfs 序转区间加用差分即可。

---

01-Trie 是真难写。还有这题 01-Trie 尽量不使用递归和 stl！

::::success[代码]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
#define FOR(i,a,b) for(int i=(a),E##i=(b);i<=E##i;i++)
#define REV(i,a,b) for(int i=(a),E##i=(b);i>=E##i;i--)
#define CLOSE_TIE ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
#define psbk push_back
#define endl '\n'
#define gc() getchar_unlocked()
template <typename T>
void _outval(string s,int p,const T &t) {cout<<s.substr(p,s.length()-p)<<'='<<t<<endl; }
template <typename T, typename... Args>
void _outval(string s,int p,const T &t,const Args &...rest){
    string n="";
    while(s[p]!=',') n+=s[p++];
    cout<<n<<'='<<t<<", ";
    _outval(s,p+1,rest...);
}
#define outval(...) _outval(#__VA_ARGS__,0,__VA_ARGS__)
#define outarr(a,be,ed)\
{cout<<(#a)<<": ";\
FOR(iiii,be,ed)cout<<'['<<iiii<<"]="<<a[iiii]<<(iiii<ed?", ":"\n");}
const int N=2e5+5;
const int D=20;
int T,n,R,cnt,tot,dfn[N],sz[N],rt[N],tmp[D+5];
ll mod,a[2][D+5],sum[N],d[N];
vector<int> e[N];
struct Trie{
    #define ls(p) son[p][0]
    #define rs(p) son[p][1]
    int son[N<<5][2];
    ll val[N<<5];
    bool typ[N<<5];
    int newNode(int t){
        ++cnt;
        son[cnt][0]=son[cnt][1]=val[cnt]=0;
        typ[cnt]=t;
        return cnt;
    }
    void pushUp(int p,int dep){
        if(!dep) val[p]=(val[ls(p)]+val[rs(p)])%mod;
        else val[p]=(val[ls(p)]+val[rs(p)])*a[typ[p]][dep-1]%mod;
    }
    void insert(int u,int x){
        if(!rt[u]) rt[u]=newNode(0);
        int p=rt[u];
        FOR(dep,0,D+1){
            if(dep==D+1){
                val[p]=a[typ[p]][dep-1]%mod;
                break;
            }
            tmp[dep]=p;
            if(!son[p][(x>>dep)&1]) son[p][(x>>dep)&1]=newNode(x>>dep&1);
            p=son[p][(x>>dep)&1];
        }
        REV(dep,D,0) pushUp(tmp[dep],dep);
    }
    int merge(int a,int b){
        if(!a||!b) return a|b;
        val[a]=(val[a]+val[b])%mod;
        ls(a)=merge(ls(a),ls(b));
        rs(a)=merge(rs(a),rs(b));
        return a;
    }
    void sub1(int p){
        int dep=0;
        for(;p;p=rs(p),++dep){
            tmp[dep]=p;
            swap(ls(p),rs(p));
            if(ls(p)) typ[ls(p)]=0;
            if(rs(p)) typ[rs(p)]=1;
        }
        --dep;
        for(;~dep;--dep){
            int p=tmp[dep];
            pushUp(ls(p),dep+1);
            pushUp(p,dep);
        }
    }
    ll query(int p){return val[p];}
}tri;
void add(int l,int r,ll x){
    d[l]=(d[l]+x)%mod,d[r+1]=(d[r+1]-x+mod)%mod;
}
void dfs(int u,int fa,int dep){
    dfn[u]=++tot; sz[u]=1;
    tri.insert(u,u+dep);
    for(int v:e[u]){
        if(v==fa) continue;
        dfs(v,u,dep+1);
        sz[u]+=sz[v];
        rt[u]=tri.merge(rt[u],rt[v]);
    }
    int qu=tri.query(rt[u]);
    for(int v:e[u]){
        if(v==fa) continue;
        add(dfn[v],dfn[v]+sz[v]-1,(qu-sum[v]+mod)%mod);
    }
    add(dfn[u],dfn[u],qu);
    tri.sub1(rt[u]);
    sum[u]=tri.query(rt[u]);
}
void solve(){
    tot=cnt=0;
    memset(d,0,sizeof d);
    memset(rt,0,sizeof rt);
    cin>>R>>mod;
    FOR(i,0,20) cin>>a[0][i];
    FOR(i,0,20) cin>>a[1][i];
    dfs(R,0,1);
    FOR(i,1,n) d[i]=(d[i]+d[i-1]+mod)%mod;
    ll ans=0;
    FOR(i,1,n) ans^=((ll)i*d[dfn[i]]);
    cout<<ans<<endl;
}
signed main(){
    CLOSE_TIE
    cin>>n;
    FOR(i,1,n-1){
        int u,v;
        cin>>u>>v;
        e[u].psbk(v),e[v].psbk(u);
    }
    cin>>T;
    while(T--) solve();
    return 0;
}
```
::::
