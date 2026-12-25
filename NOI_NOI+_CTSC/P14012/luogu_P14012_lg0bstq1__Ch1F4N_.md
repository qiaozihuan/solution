这里是本题在 luogu POCamp 2023 Unofficial Mirror 上的首 A。

考虑以 $1$ 为根，按照 $dis_{u,1}$ 给所有 $u$ 排序，得到原树作为外向树的一个 topo 序，然后按照 topo 序从前往后加点，注意到加入点 $u$ 时其父亲一定在已经加入的点构成的树 $T$ 上，考虑在 $T$ 上将其父亲找出来，我们可以使用边分治，对于一条边 $x,y$ 容易通过一次询问得到点 $u$ 的父亲究竟在哪边，由于所有点度数小于等于 $3$ 所以总询问次数是 $O(n \log n)$ 的，常数不大而且卡不满所以过了。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 1e3+114;
int p[maxn];
int n;
bool cmp(int x,int y){
    cout<<"? "<<x<<" "<<y<<" "<<1<<endl;
    char c;
    cin>>c;
    if(c=='A') return true;
    else return false;
}
vector<int> E[maxn];
int vis[maxn];
int sz[maxn];
int fa[maxn];
void dfs(int u){
    sz[u]=1;
    for(int v:E[u]){
        if(vis[v]==1&&v!=fa[u]){
            fa[v]=u;
            dfs(v);
            sz[u]+=sz[v];
        }
    }
}
vector<int> nxt;
void find(int u,int lst){
    nxt.push_back(u);
    for(int v:E[u]){
        if(vis[v]==1&&v!=lst) find(v,u);
    }
}
void ins(vector<int> vec,int u){
    if(vec.size()==1){
        E[u].push_back(vec[0]);
        E[vec[0]].push_back(u);
        return ;
    }
    for(int x:vec){
        vis[x]=1;
    }
    dfs(vec[0]);
    int v=-1;
    int mi=1e9;
    for(int x:vec){
        if(fa[x]!=0){
            if(max(sz[x],(int)vec.size()-sz[x])<mi){
                mi=max(sz[x],(int)vec.size()-sz[x]);
                v=x;
            }
        }
    }
    cout<<"? "<<v<<" "<<fa[v]<<" "<<u<<endl;
    char c;
    cin>>c;
    if(c=='A'){
        //v 所在子树
        vis[fa[v]]=0;
        find(v,0);
    }else{
        vis[v]=0;
        find(fa[v],0);
    }
    for(int x:vec){
        vis[x]=sz[x]=fa[x]=0;
    }
    swap(nxt,vec);
    nxt.clear();
    ins(vec,u);
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++) p[i]=i;
    stable_sort(p+1,p+n+1,cmp);
    for(int i=2;i<=n;i++){
        vector<int> vec;
        for(int j=1;j<i;j++) vec.push_back(p[j]);
        ins(vec,p[i]);
    }
    cout<<"!"<<endl;
    for(int i=1;i<=n;i++){
        for(int j:E[i]){
            if(j>i) cout<<i<<" "<<j<<endl;
        }
    }
    return 0;
}
```
