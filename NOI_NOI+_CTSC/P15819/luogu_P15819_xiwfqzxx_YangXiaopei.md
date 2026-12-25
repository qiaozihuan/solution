好题啊。

考虑一个经典的技巧，二分最后的答案 $mid$，然后把权值 $\ge mid$ 的点赋值为 $1$，权值 $< mid$ 的点赋值为 $0$。

二分的判断合法就是判断根节点能不能是 $1$。

考虑把赋值关系建成一棵三叉树，类似于把 $1, 2, 3$ 往 $n + 1$ 连边，把 $4, 5, 6$ 往 $n + 2$ 连边。那么叶子节点就是前 $n$ 个点。

然后你观察过程变成了什么。

相当于从叶子开始，每个节点的权值为其儿子的权值中 $0$ 和 $1$ 多的那个。

而没填的 $n - m$ 个值相当于你有了一些可以自由支配的放在叶子的 $1$。

考虑一个非叶子节点什么时候为 $1$，当且仅当其至少有两个儿子为 $1$。

于是显然，你可以设出一个动态规划状态。设 $dp_i$ 表示想让 $i$ 为 $1$ 最少要在 $i$ 的子树的叶子里放几个 $1$。

设 $i$ 的三个儿子为 $x, y, z$，那么转移式就是 $dp_i = \min(dp_x + dp_y, dp_y + dp_z, dp_z + dp_x)$。

边界条件就也很简单，对于叶子节点，若叶子节点 $j$ 上有值，若为 $1$，则 $dp_j = 0$，否则 $dp_j$ 为正无穷，若 $j$ 上没有值，那自然 $dp_j = 1$ 了。

代码中使用变量名和题解中使用不完全相同。

::::success[代码]
```cpp
#include<bits/stdc++.h>
#define int long long
#define mod 1000000007
#define N 100005
using namespace std;
int n, m, x, y, st, ans, p[N], a[N], b[N], dp[N * 3];
vector<int> v[N * 3];
void dfs(int cur){
    if(cur <= n){//叶子的dp值，边界
        if(b[cur] == -1){
            dp[cur] = 1;
        }
        else if(b[cur] == 0){
            dp[cur] = 1e9;
        }
        else{
            dp[cur] = 0;
        }
        return;
    }
    for(auto i : v[cur]){
        dfs(i);//向下dp
    }
    int x = v[cur][0], y = v[cur][1], z = v[cur][2];
    dp[cur] = min({dp[x] + dp[y], dp[x] + dp[z], dp[y] + dp[z]});//制需要两个为1，计算cur节点的答案。
}
bool chk(int mid){
    int cnt = 0;
    for(int i = 1; i <= n; i++){
        if(!p[i]){//-1表示没有值
            b[i] = -1;
        }
        else{
            b[i] = (p[i] >= mid);
        }
        if(a[i] >= mid){
            cnt++;
        }
    }
    dfs(st);
    return (dp[st] <= cnt);
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n >> m;
    for(int i = 1; i <= m; i++){
        cin >> x >> y;
        p[y] = x;
    }
    for(int i = 1; i <= n - m; i++){
        cin >> a[i];
    }
    int l = 1, r = n;
    while(l != r){
        v[r + 1].push_back(l + 0);//建三叉树
        v[r + 1].push_back(l + 1);
        v[r + 1].push_back(l + 2);
        l += 3, r += 1;
    }
    st = r, l = 1, r = 1e9, ans = 1;
    while(l <= r){//二分
        int mid = (l + r) >> 1;
        if(chk(mid)){
            l = mid + 1, ans = mid;
        }
        else{
            r = mid - 1;
        }
    }
    cout << ans;
    return 0;
}
```
::::
