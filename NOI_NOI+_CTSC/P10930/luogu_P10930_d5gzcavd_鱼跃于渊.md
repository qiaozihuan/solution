## 解法

我们称呼有异象石的点为关键点。  
首先考虑如何处理询问，可以发现我们要尽可能的用长度短的边将所有关键点联通。  
由于这是一棵树，所以这些边是固定的，考虑如何快速计算出总边长。  
有一个结论，如果我们将所有的关键点按 dfs 序从大到小排一遍序，可以得到一个长为 $m$ 的序列 $p$，而答案正好是：  

$$ \dfrac{dis_{p_1,p_2}+dis_{p_2,p_3}+\ldots +  dis_{p_{n-1},p_m}+dis_{p_m,p_1}}{2}$$  

可以发现如果我们把 $dis_{x,y}$ 上的边列出来，每条边都恰好经过了两次，所以答案要除以 $2$。  
证明要涉及到虚树：  

+ 考虑随便钦定一个关键点为根，若一个点的子树内没有任何关键点，就删去它。  
+ 这样就生成了一颗新树，树上的边就是将所有关键点联通的最小边集，而这棵树的根和叶子结点必定是关键点。  
+ 考虑从根出发，用 dfs 遍历所有的叶子结点。  
+ 可以发现一条边只会在进/出子树时被经过，所以只会经过一条边两次。  
+ 如果我们把所有关键点按照 dfs 序排序，并将 $p$ 序列看成一个环，相邻的取 $dis$ 相加，就等价于用 dfs 遍历。  

考虑如何动态维护这个式子的结果，发现如果要加入或删除一个点，变化的贡献只涉及到它和左右两个点的 $dis$。  
直接用 set 来维护即可，时间复杂度 $O(m\log n)$。

## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
namespace fisher{
#define int long long
#define per(i,a,b) for(int i=(a);i<=(b);i++)
#define rep(i,b,a) for(int i=(b);i>=(a);i--)
#define epb emplace_back
#define bit(x) (1ll<<(x))
const int N=1e5+5;
struct edge{
    int v,w;
    edge(int _v=0,int _w=0){
        v=_v;w=_w;
    }
};
char op;
int n,m,sum;
int tot,lg[N],dfn[N],dep[N],dis[N],st[30][N];
vector <edge> e[N];
struct Node{
    int x;
    friend bool operator <(const Node &x,const Node &y){
        return dfn[x.x]>dfn[y.x];
    };
};
set <Node> node;
void dfs(int u,int fa){
    dfn[u]=++tot;
    st[0][dfn[u]]=fa;
    dep[u]=dep[fa]+1;
    for(auto x:e[u]) if(x.v!=fa){
        dis[x.v]=dis[u]+x.w;
        dfs(x.v,u);
    }
}
int get(int x,int y){
    return dep[x]<dep[y]?x:y;
}
int query(int l,int r){
    int k=lg[r-l+1];
    return get(st[k][l],st[k][r-bit(k)+1]);
}
int lca(int u,int v){
    if(u==v) return u;
    u=dfn[u];v=dfn[v];
    if(u>v) swap(u,v);
    return query(u+1,v);
}
int dist(int u,int v){
    return dis[u]+dis[v]-2*dis[lca(u,v)];
}
void update(int x,int op){
    if(node.size()==1) return;
    auto it=node.find({x});
    auto itl=it,itr=it;
    --(itl=(itl==node.begin()?node.end():itl));
    itr=((++itr)==node.end()?node.begin():itr);
    sum+=op*(dist((*itl).x,x)+dist(x,(*itr).x)-dist((*itl).x,(*itr).x));
}
void main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n;
    for(int i=1,u,v,w;i<n;i++){
        cin>>u>>v>>w;
        e[u].epb(v,w);
        e[v].epb(u,w);
    }
    dfs(1,0);
    per(i,2,n) lg[i]=lg[i>>1]+1;
    per(i,1,lg[n]) per(j,1,n-bit(i)+1)
        st[i][j]=get(st[i-1][j],st[i-1][j+bit(i-1)]);
    cin>>m;
    for(int i=1,x;i<=m;i++){
        cin>>op;
        if(op=='+'){
            cin>>x;
            node.insert({x});
            update(x,1);
        }
        else if(op=='-'){
            cin>>x;
            update(x,-1);
            node.erase({x});
        }
        else cout<<(sum>>1)<<'\n';
    }
}}
signed main(){
	fisher::main();
	return 0;
}
```
