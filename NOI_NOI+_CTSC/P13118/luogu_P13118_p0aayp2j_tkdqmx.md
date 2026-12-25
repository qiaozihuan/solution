将 $i$ 向 $a_i$ 和 $b_i$ 连有向边，表示 $i$ 能生产出 $a_i$ 和 $b_i$。

先考虑如果一个点能被一个环到达，由于这个环的金属可以无限产生，所以如果这个环上有金属能被产生或本来就有，那这个点自然答案是 $-1$。

接下来考虑环上的点，分两种情况，边数大于点数和边数等于点数。

边数等于点数时，环上点可以无限循环，但不能环内无限产生，始终是一换一，所以环上点答案就是所有点能被产生的金属和，但如果环上有后继金属节点仍然应该为 $-1$。

边数大于点数，不停将所有金属往一个两条边都在环上的点扔就能无限，所以环及后继节点在有金属时都应为 $-1$。

对于剩下的点，就不可能是无限，拓扑递推就可以了。

对于找环，我们实际上找的是强连通分量，只需判断内部边数就能分清环的两种情况。

特别地，本题有 hack，环上节点的 $G$ 之和取模后有可能刚好是 $0$，如果用分量内部 $G$ 的取模和是否为 $0$ 来判断，$-1$ 就会多判，还是应该单开一个 $vis$ 数组判断才行。

~~~cpp
#include<bits/stdc++.h>
using namespace std;
#define N 100005
#define int long long
bool vis[N];
queue<int> q;
stack<int> st;
vector<int> v[N],vs[N];
const int mod=1000000007;
int t,n,cnt,dfn,tot,a[N],dfl[N],low[N],scc[N],rd[N],ans[N],dot[N],edg[N];
void dfs(int x){
    st.push(x),dfl[x]=low[x]=++dfn;
    for(auto y:v[x]){
        if(!dfl[y])  dfs(y),low[x]=min(low[x],low[y]);
        else if(!scc[y])  low[x]=min(low[x],dfl[y]);
    }
    if(dfl[x]==low[x]){
        cnt++;
        while(1){
            int y=st.top();
            st.pop(),scc[y]=cnt,dot[cnt]++;
            ans[cnt]=(ans[cnt]+a[y])%mod,vis[cnt]|=bool(a[y]);
            if(x==y)  break;
        }
    }
}
signed main(){
    scanf("%lld",&t);
    while(t--){
        scanf("%lld",&n),dfn=cnt=0;
        for(int i=1;i<=n;i++)  v[i].clear(),vs[i].clear();
        for(int i=1;i<=n;i++)  rd[i]=dfl[i]=dot[i]=edg[i]=ans[i]=scc[i]=vis[i]=0;
        for(int i=1,x,y;i<=n;i++){
            scanf("%lld%lld",&x,&y);
            v[i].push_back(x),v[i].push_back(y);
        }
        for(int i=1;i<=n;i++)  scanf("%lld",a+i);
        for(int i=1;i<=n;i++)  if(!dfl[i])  dfs(i);
        for(int i=1;i<=n;i++){
            for(auto x:v[i]){
                if(scc[x]==scc[i])  edg[scc[x]]++;
                else  vs[scc[i]].push_back(scc[x]),rd[scc[x]]++;
            }
        }
        for(int i=1;i<=cnt;i++)  if(!rd[i])  q.push(i);
        while(!q.empty()){
            int x=q.front();q.pop();
            if(edg[x]>dot[x]&&vis[x])  ans[x]=-1;
            for(auto y:vs[x]){
                vis[y]|=vis[x];
                if(ans[x]==-1||ans[y]==-1||edg[x]==dot[x]&&vis[x])  ans[y]=-1;
                else  ans[y]=(ans[y]+ans[x])%mod;
                if(!--rd[y])  q.push(y);
            }
        }
        if(ans[scc[1]]==-1)  printf("Case #%lld: UNBOUNDED\n",++tot);
        else  printf("Case #%lld: %lld\n",++tot,ans[scc[1]]);
    }
}
~~~
