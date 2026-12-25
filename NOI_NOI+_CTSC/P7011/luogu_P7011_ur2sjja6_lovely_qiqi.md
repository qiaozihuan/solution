## 思路

非常神秘的一类模型。

暴力 dp 是显然的，直接设 $f_{u,i}$ 表示当现在有 $i$ 点的精力，从 $u$ 点往它的子树（以 $1$ 为根）走能获得的最大收益。对于本题而言，在 $t$ 后面挂一个值为 $inf$ 的节点，然后看 $f_{1,0} \ge inf$ 是否成立。使用其他的节点并不能构成 $inf$ 所以正确性显然。
 
然后可以发现当 $u$ 固定时，$f_{u,i}$ 是单调不降并且呈现出一个分段常函数的形式的，这启示我们通过一些二元组 $(x,y)$ 来表示当前的精力值如果 $\ge x$，那么可以额外获得 $y$ 点精力。

于是考虑转移，一个强限制是这些二元组必定互相独立，否则肯定有重复。我们考虑子树向父亲转移的过程，因为子树间相互独立，所以父亲可以直接把它们合并。然后考虑 $a_u$ 怎么加入它们。如果 $a_u>0$ 直接加入 $(0,a_u)$。这个显然是独立的，因为其他的二元组在计算贡献时肯定会加上它；如果 $a_u<0$，我们设 $l$ 表示它在二元组的 $x$，这个一开始显然是 $-a_u$（注意 $a_u$ 小于 $0$），而 $cur$ 表示它对应的 $y$，这个显然是 $a_u$。

不妨暂时钦定二元组的所有 $y > 0$。那么我们一定会让 $a_u$ 的二元组合并所有 $x \le l$ 的二元组。这启发我们用堆来维护（将 $x$ 作为第一关键字）。这个用可并堆做是 $O(n \log n)$ 的，用启发式合并是 $O(n\log^2n)$ 的。但是还有一种可能，就是 $cur<0$ 时，这个时候我们必须合并直到它 $\ge 0$（虽然它的 $l$ 会增大）。这样在我们钦定的条件下就不会漏掉答案了。

最后我们对 $1$ 的二元组进行整合，考虑从 $0$ 开始能加就加，最后得到的值和 $inf$ 作比较即可。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define N 200010 
using namespace std;
int tnum,t,n,hp,t1,t2,inf=1e18,a[N];
vector<int> g[N];
priority_queue<pair<int,int>,vector<pair<int,int> >,greater<pair<int,int> > > q[N];
void dfs(int u,int fa){
    for(int v:g[u]){
        if(v==fa) continue;
        dfs(v,u);
        if(q[u].size()<q[v].size()) swap(q[u],q[v]);
        while(!q[v].empty()) q[u].push(q[v].top()),q[v].pop();
    }
    if(a[u]>0) q[u].push({0ll,a[u]});
    if(a[u]<0){
        int cur=a[u],lim=-cur;
        while(!q[u].empty()&&(cur<0||q[u].top().first<=lim)) lim=max(lim,q[u].top().first-cur),cur+=q[u].top().second,q[u].pop();
        if(cur>0) q[u].push({lim,cur});
    }
}
void solve(){
	cin>>n>>t;
    for(int i=1;i<=n+1;i++) g[i].clear();
    for(int i=1;i<=n;i++) cin>>a[i];
    for(int i=1;i<n;i++){
    	cin>>t1>>t2;
        g[t1].push_back(t2);
		g[t2].push_back(t1);
    }
    n++;
    for(int i=1;i<=n;i++) while(!q[i].empty()) q[i].pop();
    g[n].push_back(t);g[t].push_back(n);a[n]=inf;
    dfs(1,0);
    hp=0;
    while(!q[1].empty()&&hp>=q[1].top().first){
        hp+=q[1].top().second;
        q[1].pop();
    }
    if(hp>=inf) cout<<"escaped\n";
    else cout<<"trapped\n";
}
signed main(){
	cin.tie(0),cout.tie(0);
	ios::sync_with_stdio(false);
	cin>>tnum;
	while(tnum--) solve();
	return 0;
}
```
