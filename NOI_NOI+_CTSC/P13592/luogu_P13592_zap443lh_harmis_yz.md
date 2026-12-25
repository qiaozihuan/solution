## 分析

注意到对于每一行的点，可以钦定其值是单调递增的，因为这三种图每个都存在一组构造，使得第一行两个数单增且第二行两个数单增。

容易发现，此时如果给第一列确定一个顺序，后面每个 $2\times 2$ 的图边的顺序都是唯一确定的。不妨设第一列从上往下是单增的。那么就可以 $O(nm)$ 得到大小关系了。

显然这么做完之后不会有环，跑拓扑排序即可。时间复杂度 $O(nm)$。


## 代码

```cpp
const int N = 2005;
int n, m;
int id[N][N];
pii rid[N * N];
vector<int> e[N * N];
int d[N * N], res[N][N];
char c[N][N];

il void init(){
    int cnt = 0;
    U(i, 1, n) U(j, 1, m){
        id[i][j] = ++cnt;
        rid[cnt] = {i, j};
    }
    return ;
}
il void add(pii u, pii v){
    e[id[u.x][u.y]].push_back(id[v.x][v.y]);
    ++ d[id[v.x][v.y]];
    return ;
}
il void topu(){
    queue<int> q; int rk = 0;
    U(i, 1, n * m) if(!d[i]) q.push(i);
    while(!q.empty()){
        int u = q.front(); q.pop();
        auto [x, y] = rid[u];
        res[x][y] = ++rk;
        for(auto v: e[u]){
            -- d[v];
            if(!d[v]) q.push(v);
        }
    }
    return ;
}

il void solve(){ 
    n = rd, m = rd, init();
    U(i, 1, n - 1) U(j, 1, m - 1) cin >> c[i][j];
    U(i, 1, n) U(j, 1, m - 1) add({i, j}, {i, j + 1});
    U(i, 1, n - 1){
        add({i, 1}, {i + 1, 1});
        int st = 1;
        /*
            st = 1: a_{i, j} < a_{i + 1, j}
            st = 0: a_{i, j} > a_{i + 1, j}
        */
        U(j, 1, m - 1){
            if(c[i][j] == '1'){
                if(st == 1){
                    add({i, j}, {i + 1, j + 1});
                    add({i, j + 1}, {i + 1, j});
                    add({i, j + 1}, {i + 1, j + 1});
                    st = 1;
                }
                else{
                    add({i + 1, j}, {i, j + 1});
                    add({i + 1, j + 1}, {i, j});
                    add({i + 1, j + 1}, {i, j + 1});
                    st = 0;
                }
            }
            if(c[i][j] == '2'){
                if(st == 1){
                    add({i, j}, {i + 1, j + 1});
                    add({i + 1, j}, {i, j + 1});
                    add({i + 1, j + 1}, {i, j + 1});
                    st = 0;
                }
                else{
                    add({i, j}, {i + 1, j + 1});
                    add({i + 1, j}, {i, j + 1});
                    add({i, j + 1}, {i + 1, j + 1});
                    st = 1;                    
                }
            }
            if(c[i][j] == '3'){
                if(st == 1){
                    add({i, j}, {i + 1, j + 1});
                    add({i + 1, j}, {i, j + 1});
                    add({i, j + 1}, {i + 1, j + 1});
                    st = 1;
                }
                else{
                    add({i, j}, {i + 1, j + 1});
                    add({i + 1, j}, {i, j + 1});
                    add({i + 1, j + 1}, {i, j + 1});
                    st = 0;                    
                }
            }
        }
    }
    topu();
    U(i, 1, n){
        U(j, 1, m) cout << res[i][j] << " ";
        puts("");
    }
	return ;
}
```
