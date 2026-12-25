## 思路分析

将“单次跳跃距离不超过 $k$”转化为逐边移动的等价形式：最多连续移动 $k$ 条边，移动过程中若未耗尽步数则不计落地代价，仅在步数耗尽时必须记录当前节点的颜色代价（黑为 $1$）。

维护状态 $rem$ 表示当前剩余可移动步数，$cost$ 表示累计踩黑次数。预处理 $fu_u$ 为节点 $u$ 到最近白点的最短距离，初始设为大于树直径的无穷大值，以所有白点为源点做多源 BFS 松弛更新，在 $O(n)$ 时间内求得。白点不增加代价，并且能将 $rem$ 重置为满值 $k$，是路径中的最优中转点。

从根节点开始 DFS 遍历整棵树。每经过一条边，先令 $rem \leftarrow rem-1$。若当前 $rem \ge fu_v$，表示从 $v$ 出发有足够步数到达最近白点，则更新 $rem = \max(k-fu_v, rem)$，使剩余跳跃步数尽可能大，延续最优状态。

若 $rem$ 减至 $0$，则必须在该节点落地：若该节点为黑点，$cost \leftarrow cost+1$，之后 $rem$ 重置为 $k$。若树中存在可达白点，白点处必然会在 $rem>0$ 时触发重置，因此实际落地时 $rem=0$ 的节点一定是黑点；若整棵树无白点，则退化为每 $k$ 步强制落地计数，逻辑依然成立。

DFS 结束后，若当前节点的最终 $rem$ 不等于 $k$（即没有在终点触发强制落地），需要补加该节点的颜色代价，因为最终停留位置也视作一次落地。最终得到的 $cost$ 即为对应节点的答案。

## 代码实现

```cpp
#include <bits/stdc++.h>
using namespace std;
const int MAXN=500005;
vector<int> g[MAXN];
int fu[MAXN];
char s[MAXN];
int ans[MAXN],rm[MAXN];
int n,k;
struct Node{
    int u,fa,rem,cost;
};
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    int t;cin>>t;
    while(t--){
        cin>>n>>k;
        cin>>(s+1);
        for(int i=1;i<=n;i++){
            g[i].clear();
            fu[i]=n+2; // 初始化为无穷大，修复全黑bug
        }
        for(int i=1;i<=n-1;i++){
            int u,v;cin>>u>>v;
            g[u].push_back(v);
            g[v].push_back(u);
        }
        queue<int> q;
        for(int i=1;i<=n;i++){
            if(s[i]=='1'){
                fu[i]=0;
                q.push(i);
            }
        }
        while(!q.empty()){
            int u=q.front();q.pop();
            for(int v:g[u]){
                if(fu[v]>fu[u]+1){ // 松弛更新，替代原-1判断
                    fu[v]=fu[u]+1;
                    q.push(v);
                }
            }
        }
        stack<Node> st;
        st.push({1,0,k,0});
        while(!st.empty()){
            auto cur=st.top();st.pop();
            int u=cur.u,fa=cur.fa,rem=cur.rem,cost=cur.cost;
            ans[u]=cost;
            rm[u]=rem;
            for(int v:g[u]){
                if(v==fa) continue;
                int cr=rem-1;
                int cc=cost;
                if(cr>=fu[v]){ // 全黑时fu[v]=n+2，条件不成立，不会误刷新
                    cr=max(k-fu[v],cr);
                }
                if(cr==0){
                    if(s[v]=='0') cc++;
                    cr=k;
                }
                st.push({v,u,cr,cc});
            }
        }
        for(int i=2;i<=n;i++){
            if(rm[i]==k) cout<<ans[i]<<' ';
            else cout<<ans[i]+(s[i]=='0')<<' ';
        }
        cout<<'\n';
    }
    return 0;
}
