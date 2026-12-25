首先，题目构成一棵以 $1$ 为根的树，而且答错就会直接结束，所以本质上就是求一个最优的拓扑序。直接从上往下贪心加点肯定是不优的。

于是我们进行合并连通块（这个也算是这种题的套路吧）。

我们考虑两个连通块 $v_1$，$v_2$ 合并，我们看一下不同顺序产生的不同贡献。

先令 $p_u$ 表示目前 $u$ 这个连通块跳完的概率，$ans_u$ 表示目前 $u$ 这个连通块得分的期望。

若 $v_1$ 在 $v_2$ 前面，则期望得分为：

$$ans_{v_1}+p_{v_1} \times ans_{v_2}$$

同理 $v_2$ 在 $v_1$ 前面则是：

$$ans_{v_2}+p_{v_2} \times ans_{v_1}$$

我们肯定是要贪心让期望得分最大化。

于是得出来这个偏序关系：

$$ans_{v_1}+p_{v_1} \times ans_{v_2} \ge ans_{v_2}+p_{v_2} \times ans_{v_1}$$

移项一下就是：

$$\frac{p_{v_1}-1}{ans_{v_1}} \ge \frac{p_{v_2}-1}{ans_{v_2}}$$

把上面这个式子放到大根堆里面就做完了。

:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5;
int n,fa[N],t[N];
bool vis[N];
long double a[N],p[N],ans[N];
priority_queue<pair<double,int> > pq;
int find(int x){
    if(fa[x]==x)return x;
    return fa[x]=find(fa[x]);
}
int main(){
    // ios::sync_with_stdio(0);
    // cin.tie(0),cout.tie(0);
    cin >> n;
    for(int i=1;i<=n;i++)fa[i]=i;
    for(int i=1;i<=n;i++){
        cin >> a[i];
    }
    for(int i=1;i<=n;i++){
        cin >> p[i];
        ans[i]=a[i]*p[i];
        pq.push({(p[i]-1)/ans[i],i});
    }
    for(int i=2;i<=n;i++){
        cin >> t[i];
    }
    while(!pq.empty()){
        int cur=pq.top().second;
        pq.pop();
        if(vis[cur])continue;
        vis[cur]=1;
        int nx=find(t[cur]);
        if(nx==0)continue;
        fa[cur]=nx;
        ans[nx]=ans[nx]+p[nx]*ans[cur],p[nx]*=p[cur];
        if(nx!=1){
            pq.push({(p[nx]-1)/ans[nx],nx});
        }
    }
    printf("%.9Lf",ans[1]);
    return 0;
}
```
:::
