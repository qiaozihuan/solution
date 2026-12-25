贪心好题。

简单转换后的题意为选择若干条点不交的祖先链最大化覆盖的边的权值和。

首先这个题存在网络流建模，所以全局答案和一个子树内的答案都是凸的。

不妨考虑从子树的答案合并到父亲的答案，设 $dp_{u,i}$ 表示考虑 $u$ 子树选出 $i$ 条链时第 $i$ 条链覆盖的边的权值和。

考虑这样一个事情，如果 $u$ 到其儿子 $v$ 之间的边没有贡献那么 $dp_u$ 就是所有 $dp_v$ 归并后的结果，而考虑 $u$ 到其儿子 $v$ 的边的贡献无非是修改一些 $dp_{v,1}$ 的贡献。

看上去还是不好设计合并策略，**考虑先研究简单的情况**，具体而言 $dp_{u,1}$ 肯定等于 $\max_{v \in son_u} dp_{v,1}+w_{u,v}$，注意这里的 $dp_{v,*}$ 是有凸性的，所以不妨**利用一些贪心的策略求解 dp 转移式**，具体而言考虑如下贪心：取出所有 $dp_{v,1}$ 按照 $dp_{v,1}+w_{u,v}$ 排序得到 $v_1,v_2,v_3,\dots,v_k$，然后让 $w_{u,v_i} \gets \max(0,w_{u,v_i}-\max_{j<i} w_{u,v_j})$，再让 $dp_{u,v_i}+w_{u,v_i}$ 构成的序列和 $dp_{v_i,2},dp_{v_i,3},\dots$ 构成的序列归并排序。

容易发现这个策略等价于不断取出 $dp_{v,i}$ 实际造成收益最大的再动态调整别的 $dp_{v,i}$ 的实际收益，可以通过调整法证明该策略的正确性。

使用优先队列启发式合并维护即可做到 $O(n \log^2 n)$，常数很小无压力通过。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 5e5+114;
#define int long long
vector< array<int,2> > E[maxn];
int n,k;
priority_queue<int> S[maxn];
bool cmp(array<int,3> x,array<int,3> y){
    return x>y;
}
int W[maxn];
void dfs(int u,int fa){
    int son=(int)E[u].size()-(fa!=0);
    if(son==0){
        S[u].push(0);
        return ;
    }else{
        vector< array<int,3> > spec;
        for(array<int,2> now:E[u]){
            int v=now[0],w=now[1];
            if(v!=fa){
                dfs(v,u);
                spec.push_back({S[v].top()+w,v,w});
            }
        }
        sort(spec.begin(),spec.end(),cmp);
        int mx=0;
        for(array<int,3> now:spec){
            if(now[2]>mx){
                W[now[1]]=now[2]-mx;
                mx=now[2];
            }
        }
        for(array<int,2> now:E[u]){
            int v=now[0],w=now[1];
            if(v!=fa){
                S[u].push(S[v].top()+W[v]);
                S[v].pop();
                if(S[u].size()<S[v].size()) swap(S[u],S[v]);
                while(S[v].size()>0) S[u].push(S[v].top()),S[v].pop();
            }
        }
    }
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>k;
    int sum=0;
    for(int i=1;i<n;i++){
        int u,v,w;
        cin>>u>>v>>w;
        E[u].push_back({v,w});
        E[v].push_back({u,w});
        sum+=2*w;
    }
    dfs(1,0);
    for(int i=0;i<k;i++){
        if(S[1].size()>0) sum-=S[1].top(),S[1].pop();
        cout<<sum<<"\n";
    }
    return 0;
}
```
