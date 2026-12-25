先给每个位置都随机放数。然后随机调整，维护所有有“冲突”（即两端点颜色相同）的边，每次随机一条边，取其端点 $u$，然后贪心地把它调整为它的邻居中出现次数最少的颜色。但是这个贪心有可能是不对的，所以可以有 $20 \%$ 的概率把 $u$ 的颜色重新随机。单次调整是 $O(deg_u)$ 的，其中 $deg$ 是度数。

重复调整过程足够多次（例如 $10^5$ 次），如果还无解就让每个位置随机变化，再次进入上述循环。这样跑得飞快。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1e4 + 5, M = 2e4 + 5, B = 100000;
const double LIMIT = 1.95;
int n, m, k, x[M], y[M], col[N], cnt[N][10];
int id[M];
vector<pair<int, int> >g[N];
vector<int>conf; //有冲突的边的编号
void init(){ //初始化
    for(int i = 1;i <= n;i++)col[i] = rand() % k;
    for(int i = 1;i <= n;i++){
        for(int j = 0;j < k;j++)cnt[i][j] = 0;
        for(auto j : g[i]){
            cnt[i][col[j.second]]++;
        }
    }
    conf.resize(1);
    for(int i = 1;i <= m;i++){
        if(col[x[i]] == col[y[i]]){
            id[i] = conf.size();
            conf.push_back(i);
        }else{
            id[i] = 0;
        }
    }
}
int rand(int l, int r){return rand() % (r - l + 1) + l;}
void change(int u, int x){ //把u点的颜色改成x（更新有冲突的边以及cnt[]数组）
    if(col[u] == x)return;
    for(auto i : g[u]){
        int v = i.second, j = i.first;
        cnt[v][col[u]]--, cnt[v][x]++;
        if((col[u] == col[v]) == (col[v] == x))continue;
        if(col[u] == col[v])id[conf.back()] = id[j], conf[id[j]] = conf.back(), conf.pop_back(), id[j] = 0;
        if(col[v] == x){
            id[j] = conf.size();
            conf.push_back(j);
        }
    }
    col[u] = x;
}
int main(){
    // freopen("construct.in", "r", stdin);
    // freopen("construct.out", "w", stdout);
    srand(time(0));
    auto beg = clock();
    ios::sync_with_stdio(0);cin.tie(0);
    cin >> n >> m;
    k = 4;
    for(int i = 1, x, y;i <= n;i++)cin >> x >> y;
    for(int i = 1;i <= m;i++){
        cin >> x[i] >> y[i];
        g[x[i]].push_back({i, y[i]}), g[y[i]].push_back({i, x[i]});
    }
    init();
    while((clock() - beg) * 1.0 / CLOCKS_PER_SEC <= LIMIT){ //这个写while(1)也行
        for(int _ = 1;_ <= B;_++){
            if(conf.size() == 1){
                for(int i = 1;i <= n;i++)cout << col[i] + 1 << '\n';
                return 0;
            }
            int id = conf[rand(1, conf.size() - 1)]; //随机选有冲突的边
            int u = rand(0, 1) ? x[id] : y[id]; //随机选边的一端
            if(rand(0, 100) < 20)change(u, rand() % k); //20%概率乱改
            else{
                int ch = -1;
                for(int i = 0;i < k;i++){
                    if(i == col[u])continue;
                    if(ch == -1 || cnt[u][i] < cnt[u][ch])ch = i;
                    else if(cnt[u][i] == cnt[u][ch] && rand(0, 1))ch = i;
                }
                change(u, ch);
            } //贪心地改
        }
        for(int i = 1;i <= n;i++)if(rand(0, 1))change(i, rand() % k); //没找到解，重新跑
    }
    return 0;
}
```
