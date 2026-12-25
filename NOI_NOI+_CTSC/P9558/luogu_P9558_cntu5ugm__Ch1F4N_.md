打杭电时发现的 $O(n \log n)$ 做法。

考虑自下而上地给每个点的所有儿子定序，当你决策儿子 $u,v$ 之间的顺序时，考虑将 $u,v$ 子树内已经定好序的所有字符串记为 $S_{u,1},S_{u,2},\dots,S_{u,k}$ 与 $S_{v,1},S_{v,2},\dots,S_{v,l}$，如果两个字符串序列不构成前后缀关系，找到第一个不同的位置 $S_{u,i},S_{v,i}$，显然哪个小就应该把其所在的子树放在前面，而若构成前后缀关系就会把序列长度更长的放在前面。

注意到我们可以借助字典树的结构刻画这个比较过程，比较节点 $u,v$ 时先按照顺序一一比较其对应位置上的儿子，如果儿子子树完全相同（利用树哈希可以快速实现判断）则跳过，并向第一个不同的儿子子树去递归，如果没有找到不同的儿子子树就比完了就认为儿子数量多的优先，不难发现这么比较和上文的比较方法完全等价。

下面来分析复杂度：记录 $w_u$ 表示点 $u$ 的儿子数，记录 $g_u$ 表示选出一条从 $u$ 出发向子树内节点的链最大的链上点 $w$ 和，注意到比较 $u,v$ 优先级的复杂度不超过 $\min(g_u,g_v)$，也就是可以把比较代价挂到 $u,v$ 中任意一个点上，注意到对儿子归并排序的过程中不难构造出除去一个最大的 $g$ 以外其他所有的 $g$ 上都挂了 $O(\log n)$ 次比较代价的方案，结合长剖的结论以及 $O(\sum w_u) = O(n)$，可以得到总时间复杂度为 $O(n \log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll unsigned long long
const int maxn = 2e5+114;
int fa[maxn];
vector<int> son[maxn];
int n,m;
int leaf[maxn];
int vis[maxn];
void dfs1(int u){
    for(int v:son[u]){
        dfs1(v);
        leaf[u]+=leaf[v];
    }
}
ll val[maxn];
mt19937_64 rd(time(0));
ll C1,C2;
ll g(ll x){
    return (x^C1)*(x^C1)+(x^C2);
}
ll C3,C4;
bool cmp(int x,int y){
    if(val[x]==val[y]) return x<y;
    if((vis[x]^vis[y])==1) return vis[x]>vis[y];
    for(int i=0;i<min(son[x].size(),son[y].size());i++){
        if(val[son[x][i]]!=val[son[y][i]]){
            return cmp(son[x][i],son[y][i]);
        }
    }
    return son[x].size()>son[y].size();
}
char ans[maxn];
void dfs2(int u){
    for(int v:son[u]) dfs2(v);
    sort(son[u].begin(),son[u].end(),cmp);
    for(int v:son[u]) val[u]+=g(val[v]);
    val[u]+=(vis[u]==1?C3:C4);
    char c='a';
    for(int v:son[u]){
        ans[v]=c;
        c++;
    }
}
void work(){
    cin>>n>>m;
    C1=rd(),C2=rd(),C3=rd(),C4=rd();
    for(int i=1;i<=n;i++){
        cin>>fa[i];
        son[fa[i]].push_back(i);
    }
    for(int i=1;i<=m;i++){
        int x;
        cin>>x;
        leaf[x]=1;
        vis[x]=1;
    }
    dfs1(0);
    dfs2(0);
    for(int i=1;i<=n;i++) cout<<ans[i];
    cout<<"\n";
    for(int i=0;i<=n;i++){
        leaf[i]=vis[i]=0;
        son[i].clear();
        fa[i]=0;
        val[i]=0;
    }
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    int t;
    cin>>t;
    while(t--) work(); 
    return 0;
}
```
