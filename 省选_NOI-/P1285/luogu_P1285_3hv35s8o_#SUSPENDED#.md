当你刚学二分图一分钟，想挑道题练一练。结果卡了半天，那就写篇题解吧。

保命声明：思路原创，如有雷同纯属巧合（我看题解区好多和我思路相仿，但讲述不是很清晰，于是我便写下了这篇题解），但为了读者更好的阅读体验使用了大语言模型进行了公式的优化和调整，另外在定义上避免错误借鉴了 OI wiki 和百度百科，~~如有雷同，不是巧合~~，若违规作者紫衫，见谅。

[或许？更好的阅读体验](https://www.cnblogs.com/justskr2/articles/19154226)
## 整理思路

题意其实非常好懂，就是将 $n$ 个人全部分为狭义两组（即每组人数不为空，每个人都得被分组），满足组内的所有人都**互相认识**。

所以我们想一想，如果去处理题面中所给的正向的关系不是很好处理，那么正难则反，如果我们处理反向的关系，就是处理谁和谁不认识呢？换成图论语言，我们将人看为节点，处理不认识关系我们就在两点之间连一条边，那我们就只需要确保分成的两个集合，处在同一集合的点之间不能有边相连（否则就出现分组中有人不认识，不满足题意）。

再换句话说，就是说构造一个图，它的顶点集可以划分为两个互不相交的子集，使得图中的每条边都连接这两个集合之间的一对点，而不会连接同一集合内部的点。那这不就是二分图的定义嘛？

结合题目标签验证思路正确，那我们直接开码。

## 代码实现

我们来分步骤，分阶段详细的写一个代码（想看完整版直接拉到最后面，拒绝抄题解）。

### 构建补图

存图这部分对于这道题来说是一个难点，除了思路较为难想，一些细节的部分也要去注意。

我们按照我们的思路，也就是要存一个**补图**。

> 补图是指与原图具有相同顶点集，且两顶点间有边相连当且仅当它们在原图中不相邻的图（定义来自百度百科）

那我们先要拿一个邻接矩阵把原图存下来：

```cpp
	ll n;
    cin >> n;
	for (ll i = 1; i <= n; i++) {
	    ll temp;
	    while (cin >> temp) {
	        if (temp == 0) break;
	        d[i][temp] = 1; 
	    }
	}
```

我们思考一下，题面要求组内的人是互相认识的，但给出的边是单向边。所以我们应该要对原图进行对称性处理，也就是说如果原图中存在一个人认识另一个人，但对方并不认识自己，那我们也不能将他们放在同一组别。

```cpp
	// 确保对称性
	for (ll i = 1; i <= n; i++) {
	    for (ll j = i + 1; j <= n; j++) {
	        if (d[i][j] != d[j][i]) {
	            d[i][j] = d[j][i] = 0; // 不对称则视为不相连
	        }
	    }
	}
```

好了然后就很简单了，我们拿一个链式前向星把补图存好就可以进行操作了。

```cpp
	// 构建补图
	for (ll i = 1; i <= n; i++) {
	    for (ll j = 1; j <= n; j++) {
	        if (i == j) continue;
	        // 补图：原图中i和j不相连，则添加边
	        if (!d[i][j]) {
	            add(i, j); 
	        }
	    }
	}
```

### 二分图染色

这部分我们就套二分图染色模板就可以了，这里我就不多赘述了，网上有很多资料，码风都比我更好。

如果碰到一个点未被染色，就深搜进行染色，将白点和黑点记录下来，存到一个二元组数组之中（后面处理要用）

```cpp
    ll col[N] , sum[2];
	pair<ll,ll> f[N];  // 每个连通分量的两个颜色的节点数
	ll t = 0;
    for(ll i = 1;i <= n;i++){
        if(!col[i]){
            t++;
            sum[0] = sum[1] = 0;
            dfs(i, 0, t);
            f[t] = {sum[0], sum[1]};
        }
    }
```

深搜进行染色，同时进行可行性判断，如果不是二分图，那么直接输出 `No solution` 后退出程序。

```cpp
// 检查补图是否为二分图（DFS染色）
ll comp[N];  // 记录每个节点属于哪个连通分量
inline void dfs(ll x, ll c, ll t){
    col[x] = c + 1;  // 颜色1或2
    comp[x] = t;
    sum[c]++;
    for(ll i = first[x];i;i = edge[i].next){
        ll v = edge[i].to;
        if(!col[v]){
            dfs(v , c ^ 1, t); 
        }else{
            if(col[v] == c + 1){ 
                cout << "No solution";
                exit(0);
            }
        }
    }
}
```

### 动态规划划分

#### 问题转化

染色后，每个连通分量得到一个二元组 $(a_i, b_i)$，其中 $a_i$ 是该分量中颜色 $0$（黑色）的节点数，$b_i$ 是颜色 $1$（白色）的节点数。  

我们现在将问题转化为，对于每一个二元组，将其两个元分别放入两个集合中，最后要求使这两个集合中元素和的差的绝对值最小。

先考虑局部最优，发现明显错误。所以我们进行思考并再次结合标签发现是动态规划。

我们需要为每个连通分量做选择：  

- 选择将颜色 $0$ 的节点归入集合 $S_1$，颜色 $1$ 的节点归入集合 $S_2$（贡献 $a_i$ 到 $S_1$，$b_i$ 到 $S_2$）  
- 或选择将颜色 $1$ 的节点归入集合 $S_1$，颜色 $0$ 的节点归入集合 $S_2$（贡献 $b_i$ 到 $S_1$，$a_i$ 到 $S_2$）  

最终目标是使 $|sum(S_1) - sum(S_2)|$ 最小。由于 $sum(S_1) + sum(S_2) = n$（总节点数固定），所以等价于使 $sum(S_1)$ 尽可能接近 $n/2$。


#### 状态设计

定义 $dp_{i,j}$ 为 **“处理前 $i$ 个连通分量后，能否使集合 $S_1$ 的总节点数为 $j$”**（布尔值，$1$ 表示可行）。

- 维度 $i$：当前处理到第 $i$ 个连通分量（范围 $0 \sim t$，$t$ 为总连通分量数）。  
- 维度 $j$：集合 $S_1$ 的当前节点数（范围 $0 \sim n$，因最多不超过总节点数）。  


#### 转移方程

对于第 $i$ 个连通分量 $(a_i, b_i)$，决策依赖于前 $i-1$ 个分量的状态：  

- 若选择颜色 $0$ 归入 $S_1$，则 $j$ 需满足 $j \geq a_i$，且 $dp[i-1][j - a_i]$ 为 $1$。  
- 若选择颜色 $1$ 归入 $S_1$，则 $j$ 需满足 $j \geq b_i$，且 $dp[i-1][j - b_i]$ 为 $1$。  

因此转移方程为：  
$$
dp[i][j] = 
\begin{cases} 
1 & \text{if } (j \geq a_i \land dp[i-1][j - a_i]) \vee (j \geq b_i \land dp[i-1][j - b_i]) \\
0 & \text{otherwise}
\end{cases}
$$


#### 初始化

- 初始状态：$dp_{0,0} = 1$（处理 $0$ 个分量时，$S_1$ 节点数为 $0$ 是显然可行的）。  
- 其他状态初始为 $0$（未处理时均不可行）。  



#### 求解最优解

完成动规后，需在 $dp_{t,j}$ 中寻找最接近 $n/2$ 的 $j$（即 $|j - n/2|$ 最小）。


#### 回溯路径（题目要求点集划分）

为了还原每个连通分量的选择（选 $a_i$ 还是 $b_i$ 归入 $S_1$），需记录路径：  

- 用 $rec_{i,j}$ 标记第 $i$ 个分量在 $S_1$ 节点数为 $j$ 时的选择（$1$ 表示选 $a_i$，$0$ 表示选 $b_i$）。  
- 从最优解 $j = ans$ 开始，逆向遍历每个分量：  
  - 若 $rec_{i,j} = 1$，则该分量选择 $a_i$ 归入 $S_1$，更新 $j \gets j - a_i$。  
  - 若 $rec_{i,j} = 0$，则该分量选择 $b_i$ 归入 $S_1$，更新 $j \gets j - b_i$。  

```cpp
    bool dp[N][N] , rec[N][N]; //设置状态
    // DP找最优划分
    dp[0][0] = 1;
	for(ll i = 1; i <= t; i++){
	    for(ll j = 0; j <= n/2; j++){
	        if(j >= f[i].second && dp[i-1][j - f[i].second]){
	            dp[i][j] = 1;
	            rec[i][j] = 0;
	        }
	        if(j >= f[i].first && dp[i-1][j - f[i].first]){
	            dp[i][j] = 1;
	            rec[i][j] = 1;
	        }
	        if(i == t && dp[i][j] && j > ans){
	            ans = j;
	        }
	    }
	}
    // 回溯确定选择
    ll temp = ans;
    vector<int> choose(t+1);
    for(ll i = t ; i >= 1;i--){
        choose[i] = rec[i][temp];
        if(choose[i]) temp -= f[i].first;
        else temp -= f[i].second;
    }

    // 标记子集
    for(ll i = 1;i <= n;i++){
        ll c = comp[i];
        if( (choose[c] == 1 && col[i] == 1) || (choose[c] == 0 && col[i] == 2) ){
            flag[i] = 1;
        }
    }
```

### 输出答案

~~这个题目要求的输出太刁钻了。~~

```cpp
    // 输出
    vector<ll> s1, s2;
    for(ll i = 1;i <= n;i++){
        if(flag[i]) s1.push_back(i);
        else s2.push_back(i);
    }
    cout << s1.size() << " ";
    for(ll x : s1) cout << x << " ";
    cout << endl;
    cout << s2.size() << " ";
    for(ll x : s2) cout << x << " ";
```

### 完整代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define endl '\n'
#define ll long long

const int N = 1e2 + 86;
bool d[N][N];
struct node{
    ll next,to;
}edge[N*N];

ll first[N] , cnt;
inline void add(ll u,ll v){
    cnt++;
    edge[cnt].to = v;
    edge[cnt].next = first[u];
    first[u] = cnt;
}

ll col[N] , sum[2] , ans;
pair<ll,ll> f[N];  //每个连通分量的两个颜色的节点数
ll comp[N];  // 记录每个节点属于哪个连通分量
bool dp[N][N] , rec[N][N];

//检查补图是否为二分图（DFS染色）
inline void dfs(ll x, ll c, ll t){
    col[x] = c + 1;  // 颜色1或2
    comp[x] = t;
    sum[c]++;
    for(ll i = first[x];i;i = edge[i].next){
        ll v = edge[i].to;
        if(!col[v]){
            dfs(v , c ^ 1, t); 
        }else{
            if(col[v] == c + 1){ 
                cout << "No solution";
                exit(0);
            }
        }
    }
}

bool flag[N];
int main() {
    ll n;
    cin >> n;
    
    // 读取原图
	for (ll i = 1; i <= n; i++) {
	    ll temp;
	    while (cin >> temp) {
	        if (temp == 0) break;
	        d[i][temp] = 1; 
	    }
	}
	
	// 确保对称性
	for (ll i = 1; i <= n; i++) {
	    for (ll j = i + 1; j <= n; j++) {
	        if (d[i][j] != d[j][i]) {
	            d[i][j] = d[j][i] = 0; // 不对称则视为不相连
	        }
	    }
	}
	
	// 构建补图
	for (ll i = 1; i <= n; i++) {
	    for (ll j = 1; j <= n; j++) {
	        if (i == j) continue;
	        // 补图：原图中i和j不相连，则添加边
	        if (!d[i][j]) {
	            add(i, j); 
	        }
	    }
	}

    // 对补图进行二分图染色
    ll t = 0;
    for(ll i = 1;i <= n;i++){
        if(!col[i]){
            t++;
            sum[0] = sum[1] = 0;
            dfs(i, 0, t);
            f[t] = {sum[0], sum[1]};
        }
    }

    // DP找最优划分
    dp[0][0] = 1;
	for(ll i = 1; i <= t; i++){
	    for(ll j = 0; j <= n/2; j++){
	        if(j >= f[i].second && dp[i-1][j - f[i].second]){
	            dp[i][j] = 1;
	            rec[i][j] = 0;
	        }
	        if(j >= f[i].first && dp[i-1][j - f[i].first]){
	            dp[i][j] = 1;
	            rec[i][j] = 1;
	        }
	        if(i == t && dp[i][j] && j > ans){
	            ans = j;
	        }
	    }
	}

    // 回溯确定选择
    ll temp = ans;
    vector<int> choose(t+1);
    for(ll i = t ; i >= 1;i--){
        choose[i] = rec[i][temp];
        if(choose[i]) temp -= f[i].first;
        else temp -= f[i].second;
    }

    // 标记子集
    for(ll i = 1;i <= n;i++){
        ll c = comp[i];
        if( (choose[c] == 1 && col[i] == 1) || (choose[c] == 0 && col[i] == 2) ){
            flag[i] = 1;
        }
    }

    // 输出
    vector<ll> s1, s2;
    for(ll i = 1;i <= n;i++){
        if(flag[i]) s1.push_back(i);
        else s2.push_back(i);
    }
    cout << s1.size() << " ";
    for(ll x : s1) cout << x << " ";
    cout << endl;
    cout << s2.size() << " ";
    for(ll x : s2) cout << x << " ";

    return 0;
}
```

球球了，给我通过吧。

[AC 记录](https://www.luogu.com.cn/record/241984626)，完结撒花 ~
