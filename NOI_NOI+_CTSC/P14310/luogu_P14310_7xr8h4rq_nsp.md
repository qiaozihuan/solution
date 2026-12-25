你们 S 模拟赛出群论的，是不是太不合理了？

---

如果只通过一个置换 $P$ 能得到置换集合 $S$，那么只选取 $P$ 等价于把 $S$ 都选上了，不如把 $S$ 都选上，这样一定是不劣的。这样所有能被经过的边的边权会构成置换群。

置换的大小只有 $5$，$5$ 次对称群的子群只有 $156$ 个，直接爆搜找出这 $156$ 个群即可，枚举到一个群每次 $O(n+m+q)$ 暴力找答案复杂度正确。

时间复杂度 $O(V+ 156 \times (n+m+q))$，$V$ 是一个可行的暴力枚举子群的复杂度。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define state __int128_t
#define ull unsigned long long
#define N 200010
#define INF 0x3f3f3f3f
#define lowbit(x) (x&-x)
#define pii pair<int,int>
#define cpx complex<double>
#define poly vector<ll>
struct node{int a[6];}tmp,pt[130];int cnt,dad[N],ans[N],bel[N],n,m,q;
bool operator<(node n1,node n2){for(int i=1;i<=5;++i)if(n1.a[i]!=n2.a[i])return n1.a[i]<n2.a[i];return 0;}
node operator*(node n1,node n2){node ans;for(int i = 1;i <= 5;++i)ans.a[i] = n1.a[n2.a[i]];return ans;}
struct query{int x,y;}p[N];
map<node,int> mp;
set<state> st;// 记忆化
// 处理
namespace graph{int head[N],nxt[N<<1],to[N<<1],cnt_edge,w[N<<1];
    void connect(int x,int y,int we){++cnt_edge;nxt[cnt_edge] = head[x],to[cnt_edge] = y,head[x] = cnt_edge,w[cnt_edge] = we; }
}using namespace graph;
state sag,on = 1;int f[N],lf;
void dfs(int x,int b){bel[x] = b;
    for(int edg = head[x];edg;edg = nxt[edg]){int v = to[edg];if(!bel[v] && (sag & on << w[edg]))dfs(v,b);}
}
void solve(){
    for(int i = 1;i <= n;++i)bel[i] = 0;
    for(int i = 1;i <= n;++i)if(!bel[i])dfs(i,i);
    for(int i = 1;i <= q;++i)if(bel[p[i].x] == bel[p[i].y])ans[i] = min(ans[i],lf);
}

void get(int x){
    if(x == 121){
        solve();
        return ;
    }get(x+1);if(sag & (on<<x))return ;
    state _sag = sag;int _lf = lf,lg = lf;f[++lf] = x;sag |= (on<<x);
    do{int y = f[++lg],pos;
        for(int i = 1;i <= lg;++i){
            pos = mp[pt[f[i]] * pt[y]];
            if(!(sag&on<<pos))f[++lf] = pos,sag |= (on<<pos);
            // pos = mp[pt[y] * pt[f[i]]];
            // if(!(sag&on<<pos))f[++lf] = pos,sag |= (on<<pos);
        }
    }while(lg != lf);if(st.count(sag)){sag = _sag,lf = _lf;return ;}
    st.insert(sag);get(x+1);sag = _sag,lf = _lf;
}

// 主函数
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    // 处理
    for(int i = 1;i <= 5;++i)tmp.a[i] = i;int idx = 1;
    do{
        pt[idx] = tmp,mp[tmp] = idx,dad[idx] = idx;
        node now;for(int i = 1;i <= 5;++i)now.a[i] = i;
        ++idx;
    }while(next_permutation(tmp.a+1,tmp.a+6));
    cin >> n >> m >> q;
    for(int i = 1;i <= m;++i){int u,v,we;cin >> u >> v;for(int j = 1;j <= 5;++j)cin >> tmp.a[j];we = mp[tmp];
        connect(u,v,we),connect(v,u,we);
    }
    for(int i = 1;i <= q;++i)cin >> p[i].x >> p[i].y,ans[i] = INF;
    sag = 2,st.insert(sag),f[lf = 1] = 1;get(1);
    for(int i = 1;i <= q;++i)(ans[i] == INF?cout << "No\n":cout << ans[i] << '\n');
    return 0;
}
```

后记：~~本人在补题过程中想暴力枚举子群的方法想了一个早上加一个下午，不望周知~~。
