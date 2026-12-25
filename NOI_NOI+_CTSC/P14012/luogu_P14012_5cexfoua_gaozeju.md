题解区有不少边分治的做法就不说了，这里具体讲一下随机化做法的实现。  
我们每次随机两个点 $u$，$v$ 出来，然后将剩下的所有点按照到 $u$，$v$ 距离远近来分类为 $S_u$ 和 $S_v$ 两个点集，可以发现分完后会把树割成两个连通块，递归做即可。  
然后我们考虑两个连通块里的边都确定后如何找到两个连通块之间的边。想法是找到 $S_u$ 中离 $v$ 最近的点 $x$ 和 $S_v$ 中离 $u$ 最近的点 $y$，然后在 $x$ 和 $y$ 之间连边。  
朴素的做法是枚举两个点集的所有点，但是掐指一算规模大概 $2n\log n$ 还要多一点，过不了。  
但是我们发现我们并没有用到求出来的树。所以我们可以在树上进行搜索。由于在 $S_u$ 中离 $v$ 越近则离 $x$ 越近，所以我们每次可以找到一个目标点，比较它和它的所有儿子，若它是最小的则找到 $x$，否则往最小的儿子那里继续搜索。  
```cpp
vector<int> s[N];
vector<int> g[N];
struct uct{
    int x, y;
}ans[N];
bool ask(int x, int y, int z){
    if(x == y) return false;
    if(y == z) return true;
    if(x == z) return false;
    cout << "? " << x << ' ' << y << ' ' << z << endl;
    char c;
    cin >> c;
    return c == 'B';
}
int dfs(int x, int fx, int z){
    int wit = x;
    for(int y : g[x]){
        if(y == fx) continue;
        if(ask(wit, y, z)) wit = y;
    }
    if(wit == x) return x;
    return dfs(wit, x, z);
}
```
最后是主实现：
```cpp
void solve(int t){
    if(s[t].size() == 1) return ;
    int u = rand()%s[t].size(), v, k;
    do v = rand()%s[t].size(); while(u == v);
    u = s[t][u]; v = s[t][v];
    s[k = ++m].push_back(u);
    s[++m].push_back(v);
    for(int y : s[t]){
        if((y-u)*(y-v) == 0) continue;
        s[k+ask(u, v, y)].push_back(y);
    }
    solve(k);
    solve(k+1);
    int x = dfs(v, 0, u), y = dfs(u, 0, v);
    ans[++q] = (uct){x, y};
    g[x].push_back(y);
    g[y].push_back(x);
}
```
看起来数据都是随机的所以次数没有超过 $15000$ 的。  
码量，耗时，次数都很优秀。  
可能可以卡。
