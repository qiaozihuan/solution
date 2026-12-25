### [ [COCI 2007/2008 #1] STAZA](https://www.luogu.com.cn/problem/P6335)

仙人掌上 dp。

首先观察题目给的条件，判断出这是一颗仙人掌，将仙人掌建出来。

我们要求从任意一个点出发，回到 $1$ 号点的最长路径，将路径反转考虑，从一号点出发，是个很明显的树上 dp。

因为仙人掌存在环，所以可能出现走下去再走回来的情况，我们定义 dp 数组 $dp_{0/1}$ 分别表示走下去不回来和走下去再回来的最长路径。

我们分别对圆点和方点讨论 dp 的转移。

#### 圆点转移

因为只有圆点的方点儿子才会存在走下去在走回来的情况，所以 $dp_1$ 的转移就是每个方点儿子的 $dp_1$ 的值相加。

对于 $dp_0$，最优的情况是选一个儿子走下去，剩下的儿子能走下去再走回来就走，所以先求出 $dp_{i,1}$，$dp_{i,0}$ 就等于 $\max_{y \in son_x} (dp_{i,1} + dp_{y,0} - dp_{y,1})$。

#### 方点转移

$dp_1$ 的最优情况一定是走一遍环，能往下走再回来就往下走，所以 $dp_1$ 的值就等于所有儿子的 $dp_1$ 相加再加上环长。

$dp_0$ 的转移，我们对每一个儿子考虑，对于儿子 $x$，我们从 $x$ 走下去不回来，然后算出从父亲到儿子的最长路径，最长路径等于环上这一端的距离加上中间的儿子能走就走，所以对于每一个方点我们拆成序列后求出 $dp_1$ 的前缀和，然后对每个儿子求出环上两段路径的最大值再加上当前节点的 $dp_0$。

ACcode:
```
    #include<bits/stdc++.h>
    using namespace std;
    #define ll long long
    #define pir pair<ll,ll>
    #define ls first
    #define rs second
    #define mp make_pair
    #define mod
    #define MAXN 100010
    #define qmod(x) (x>mod?x-mod:x)
    inline ll read(){
        ll x = 0,f = 1;
        char c = getchar();
        while(c < '0'||c > '9'){
            if(c == '-')f = -1;
            c = getchar();
        }
        while(c >= '0'&&c <= '9'){
            x = x*10+c-'0';
            c = getchar();
        }
        return x*f;
    }
    vector <ll> vec1[MAXN],vec2[MAXN];
    ll dfn[MAXN],lst[MAXN];
    ll stp,scc,n,m;
    ll fa[MAXN];


    void make_rol(ll st, ll ed){
        ++ scc;
        vec2[ed].push_back(n + scc);
        ll now = st;
        while(now != ed){
            vec2[n + scc].push_back(now);
            now = fa[now];
        }
    }


    void Tarjan(ll now){
        dfn[now] = lst[now] = ++ stp;
        for(int i = 0;i < vec1[now].size(); ++i){
            ll y = vec1[now][i];
            if(y == fa[now])continue;
            if(!dfn[y]){
                fa[y] = now;
                Tarjan(y);
                lst[now] = min(lst[y], lst[now]);
            }else lst[now] = min(lst[now], dfn[y]);
        }
        for(int i = 0;i < vec1[now].size(); ++i){
            ll y = vec1[now][i];
            if(lst[y] >= dfn[now] && fa[y] != now)make_rol(y, now);
            else if(lst[y] > dfn[now] && fa[y] == now){
                vec2[now].push_back(y);
            }
        }
    }


    ll dp[MAXN][2], pre[MAXN];
    ll ans;
    void dfs(ll now){
        for(int i = 0;i < vec2[now].size(); ++i){
            ll y = vec2[now][i];
            dfs(y);
        }
        if(now <= n){
            for(int i = 0;i < vec2[now].size(); ++i){
                ll y = vec2[now][i];
                if(y > n)dp[now][1] += dp[y][1];
            }
            dp[now][0] = dp[now][1];
            for(int i = 0;i < vec2[now].size(); ++i){
                ll y = vec2[now][i];
                if(y > n)dp[now][0] = max(dp[now][0], dp[now][1] - dp[y][1] + dp[y][0]);
                else dp[now][0] = max(dp[now][0], dp[now][1] + dp[y][0] + 1);
            }
        }else{
            for(int i = 0;i < vec2[now].size(); ++i){
                ll y = vec2[now][i];
                dp[now][1] += dp[y][1];
                if(i == 0)pre[0] = dp[y][1] + 1;
                else pre[i] = pre[i - 1] + dp[y][1] + 1;
            }
            dp[now][0] = dp[now][1];
            for(int i = 0;i < vec2[now].size(); ++i){
                ll y = vec2[now][i];
                ll len = 0;
                if(i > 0)len = max(len, pre[i - 1] + 1);
                else len = max(len, 1ll);
                if(i < vec2[now].size() - 1)len = max(len, pre[vec2[now].size() - 1] - pre[i] + 1);
                else len = max(len, 1ll);
                dp[now][0] = max(dp[now][0], len + dp[y][0]);
            }
            dp[now][1] += vec2[now].size() + 1;
        }  
        // cout << now  << " "  << dp[now][0] << " " << dp[now][1] << endl;
    }


    int main(){
        n = read(),m = read();
        for(int i = 1;i <= m; ++i){
            ll x = read(),y = read();
            vec1[x].push_back(y);
            vec1[y].push_back(x);
        }
        Tarjan(1);
        dfs(1);
        cout << dp[1][0];
        return 0;
    }			
```
