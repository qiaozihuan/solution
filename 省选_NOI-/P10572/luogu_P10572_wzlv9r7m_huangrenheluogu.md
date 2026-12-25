考虑必要性，$s_x,s_y$ 分别是左、右括号。如果 $x,y$ 间存在 `()()...()` 的路径，必然合法。否则，必然出现两个左括号叠在一起和两个右括号叠在一起的情况，即 `...((...))...`。

考察最左的叠左括号、最右的叠右括号，要求 `()()...()((.?.))()...()()`。问好所在那一段是任意填的。另外两段必须用 `()` 填。发现左/右括号可以任意增加偶数的长度，所以如果整个串的长度是偶数，就是可行的。

判断第一行的情况，只需要对于连接 `()` 的边建并查集判断即可；判断第二种情况，就是对于 `((` 的边把端点标记一下，然后用 `()` 的边走；右括号同理。剩下的问题是是否存在长度为偶数的路径，可以维护连通块，进行二分图染色或有奇环。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 5e5 + 5;
int n, m, q, u, v, qq[N], h, t, col[N];
char s[N], ans[N];
vector<int> G[N];
bool ok[N], vis[N], inq[N], od[N];
int x, y;
struct ufs{
    int fa[N];
    inline int getfa(int x){
        return fa[x] == x ? x : fa[x] = getfa(fa[x]);
    }
    inline void Merge(int x, int y){
        x = getfa(x), y = getfa(y);
        if(x == y) return ;
        fa[x] = y;
    }
    inline void init(){
        for(int i = 1; i <= n; i++) fa[i] = i;
    }
}F1, F2;
inline void init(char c){
    h = t = 0;
    for(int i = 1; i <= n; i++){
        inq[i] = 0;
        if(ok[i] && s[i] == c){
            inq[i] = 1, vis[i] = 1;
            qq[++t] = i;
        }
    }
    int x;
    while(h < t){
        h++;
        x = qq[h];
        if(s[x] == c){
            vis[x] = 1;
        }
        for(int y : G[x]) if(s[y] != s[x]){
            if(!inq[y]){
                qq[++t] = y, inq[y] = 1;
            }
        }
    }
}
int st;
inline void dfs(int x){
    // cerr << x << ' ' << col[x] << endl;
    for(int y : G[x]){
        if(~col[y]){
            if(col[y] == col[x]){
                // cerr << st << endl;
                od[st] = 1;
            }
        }
        else{
            col[y] = col[x] ^ 1;
            dfs(y);
        }
    }
}
inline bool solve(){
    if(s[x] != '(' || s[y] != ')') return 0;
    if(F1.getfa(x) != F1.getfa(y)) return 0;
    if(F2.getfa(x) == F2.getfa(y)){
        return 1;
    }
    int c = F1.getfa(x);
    if(vis[x] && vis[y] && od[c]) return 1;
    if(vis[x] && vis[y] && (col[x] ^ col[y])) return 1;
    return 0;
}
int main(){
    // freopen("data.in", "r", stdin);
    // freopen("code.out", "w", stdout);
    scanf("%d%d%d%s", &n, &m, &q, s + 1);
    F1.init(), F2.init();
    while(m--){
        scanf("%d%d", &u, &v);
        G[u].push_back(v), G[v].push_back(u);
        F1.Merge(u, v);
        if(s[u] != s[v]){
            F2.Merge(u, v);
        }
        else ok[u] = ok[v] = 1;
    }
    init('('), init(')');
    memset(col, 0xff, sizeof(col));
    for(int i = 1; i <= n; i++) if(F1.fa[i] == i){
        col[st = i] = 0;
        dfs(i);
    }
    for(int i = 1; i <= q; i++){
        scanf("%d%d", &x, &y);
        ans[i] = solve() ? '1' : '0';
    }
    printf("%s\n", ans + 1);
    return 0;
}
```
