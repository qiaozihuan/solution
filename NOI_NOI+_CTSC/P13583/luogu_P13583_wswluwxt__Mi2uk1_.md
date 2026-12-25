发现我们实际需要求的是一个大小为 $n$，且包含每种颜色恰一个点的连通块。

这个东西并不好直接刻画，我们考虑把一个节点作为根，并钦定这个点必选，则一个点 $u$ 的限制可以描述为：若 $u$ 被选，则其父亲一定被选；若 $u$ 不被选，则其孩子一定不被选；若 $u$ 被选，则与其同色的另一个点一定不被选；若 $u$ 不被选，则与其同色的另一个点一定被选。

这就变成了一个典型的 2-SAT 问题。

接下来考虑如何选根节点，这里做法就比较多了。若存在方案，则合法的根节点数量必定 $\ge n$，所以可以随机选点，或者找重心作为根。同时由于一种颜色中两个节点必定至少有一个在方案中被选，所以也可以随便找一个颜色，让其对应的两个节点作为根，分别算一次。

以下代码采用最后一种方法，时间复杂度 $O(n)$。
```
#include<bits/stdc++.h>
using namespace std;
#define INF (int)(1e9)
#define int long long

inline int read(){
   char ch=getchar(); int f=1;
   while(ch>'9'||ch<'0'){ if(ch=='-') f=-1; ch=getchar();}
   int sum=ch-'0';
   while((ch=getchar())>='0'&&ch<='9') sum=(sum<<3)+(sum<<1)+ch-'0';
   return sum*f;
}
inline void write(int x){
   if(x<0)putchar('-'),x=-x;
   if(x>9)write(x/10);
   putchar(x%10+'0');
}

const int N=1e5+9,M=1e5+9;
const int mod=1e9+7;
#define fir first
#define sec second

int n,col[N][2];
vector<int> G[N<<2],F[N<<2];
int dfn[N<<2],low[N<<2],idx;
int bel[N<<2],scc,d;
int s[N<<2],top;
bool in[N<<2];
void tarjan(int u){
    dfn[u]=low[u]=++idx;
    s[++top]=u; in[u]=1;
    for(auto v:G[u]){
        if(!dfn[v]){
            tarjan(v);
            low[u]=min(low[u],low[v]);
        }else if(in[v]) low[u]=min(low[u],dfn[v]);
    }
    if(low[u]==dfn[u]){
        ++scc;
        while(s[top+1]!=u){
            int now=s[top]; top--;
            in[now]=0;
            bel[now]=scc;
        }
    }
}
void dfs(int u,int fa){
    if(fa){
    	G[u].push_back(fa);
    	G[fa+d].push_back(u+d);
	}
    for(auto v:F[u]){
        if(v!=fa) dfs(v,u);
    }
}
bool calc(int rt){
    for(int i=1;i<=(n<<2);++i) G[i].clear();
    G[d+rt].push_back(rt);
    for(int i=1;i<=n;++i){
        G[col[i][0]+d].push_back(col[i][1]);
        G[col[i][1]+d].push_back(col[i][0]);
     	G[col[i][0]].push_back(col[i][1]+d);
     	G[col[i][1]].push_back(col[i][0]+d);
    }
    dfs(rt,0);
    
    for(int i=1;i<=(n<<2);++i) s[i]=0; 
    top=0; scc=0; idx=0;
    for(int i=1;i<=(n<<2);++i) dfn[i]=low[i]=0;
    for(int i=1;i<=(n<<2);++i) in[i]=0,bel[i]=0;
    for(int i=1;i<=(n<<2);++i)
        if(!dfn[i]) tarjan(i);
    
    for(int i=1;i<=(n<<1);++i){
        if(bel[i]==bel[i+d])
            return 0;
    }
    return 1;
}
void solve(){
    for(int i=1;i<=(n<<1);++i) F[i].clear();

    n=read();
    for(int i=1;i<=n;++i) col[i][0]=0;
    for(int i=1;i<=(n<<1);++i){
        int x=read();
        if(!col[x][0]) col[x][0]=i;
        else col[x][1]=i;
    }
    for(int i=1;i<(n<<1);++i){
        int u=read(),v=read();
        F[u].push_back(v);
        F[v].push_back(u);
    }
    d=(n<<1);
    if(calc(col[1][0])){
        for(int i=1;i<=(n<<1);++i){
          	if(bel[i]<bel[i+d]) cout<<i<<' '; 
        }
        cout<<'\n';
        return ;
    }
    if(calc(col[1][1])){
        for(int i=1;i<=(n<<1);++i){
            if(bel[i]<bel[i+d]) cout<<i<<' '; 
        }
        cout<<'\n';
        return ;
    }
    cout<<-1<<'\n';
}
signed main(){ 
    int T; cin>>T;
    while(T--) solve();
}
```
