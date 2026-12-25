## 分析

对 $t = s_i + s_j$ 分两种情况：

1. $1 \le x \le |s_i|$。相当于 $s_i[:x] = s_j[|s_j|-x+1:]$。枚举 $x$ 后哈希即可。
2. $|s_i| < x \le  |s_j|$。相当于 $s_i = s_j[|s_j|-x+1:|s_j|-x+|s_i|],s_j[:x-|s_i|] =s_j[|s_j|-x+|s_i|:]$。枚举 $s_j$ 的所有 $\text{Border}$，在 fail 树上就是查询有多少个字符串结尾。DFS 一遍即可。
3. $|s_j| < x \le |s_i|+|s_j|$。枚举 $s_i$ 的 $\text{Border}$，记为 $s_i[:y]$。将 $s_i[y+1:]$ 的哈希值放进去。再枚举 $s_j$，枚举 $\text{Border}$，记为 $s_j[:z]$。查询 $s_j[:|s_j|-z]$ 的哈希值出现的次数即可。

整体时间复杂度 $O(\sum |s_i| \log V)$。

复杂度瓶颈在 map。

## 代码

```cpp
const int N = 1e6 + 10, mod1 = 1e9 + 7, mod2 = 998244353;
int n;
string tt[N];
int hs[2][N];
int B = 12347;
int __[2][N];
map<pii, int> mp1, mp2, mp3;
int fail[N];
struct Trie{
    int ch[26];
    int fail, cnt;
} tr[N];
int idx;
vector<int> e[N];
int sum[N];
int pos[N];

il void insert(string s){
    int u = 0;
    for(auto x: s){
        if(!tr[u].ch[x - 'a']) tr[u].ch[x - 'a'] = ++idx;
        u = tr[u].ch[x - 'a'];
    }
    ++ tr[u].cnt;
    return ;
}
il void build(){
    queue<int> q;
    UU(i, 0, 26) if(tr[0].ch[i]) q.push(tr[0].ch[i]);
    while(!q.empty()){
        int u = q.front(); q.pop();
        UU(i, 0, 26){
            if(tr[u].ch[i]){
                tr[tr[u].ch[i]].fail = tr[tr[u].fail].ch[i];
                q.push(tr[u].ch[i]);
            }
            else{
                tr[u].ch[i] = tr[tr[u].fail].ch[i];
            }
        }
    }
    U(i, 1, idx) e[tr[i].fail].push_back(i);
    return ;
}
il void dfs(int u){
    sum[u] += tr[u].cnt;
    for(auto v: e[u]){
        sum[v] = sum[u];
        dfs(v);
    }
    return ;
}
il pii get_hash(int l, int r){
    if(l > r) return {0, 0};
    int v1 = (hs[0][r] - hs[0][l - 1] * __[0][r - l + 1] % mod1 + mod1) % mod1;
    int v2 = (hs[1][r] - hs[1][l - 1] * __[1][r - l + 1] % mod2 + mod2) % mod2;
    return pii{v1, v2};
}
il void init(){
    __[0][0] = __[1][0] = 1;
    UU(i, 1, N){
        __[0][i] = __[0][i - 1] * B % mod1;
        __[1][i] = __[1][i - 1] * B % mod2;
    }
    return ;
}

il void solve(){
    int res = 0;
    init(); 
    n = rd;
    U(i, 1, n) cin >> tt[i], insert(tt[i]);
    build(), dfs(0);
    U(i, 1, n){
        string s; s = "#" + tt[i];
        int m = s.size() - 1;
        fail[1] = 0;
        U(i, 2, m){
            fail[i] = fail[i - 1];
            while(fail[i] && s[fail[i] + 1] != s[i]) fail[i] = fail[fail[i]];
            if(s[fail[i] + 1] == s[i]) ++fail[i];
        }
        pos[0] = 0;
        U(j, 1, m){
            hs[0][j] = (hs[0][j - 1] * B + (s[j] - 'a' + 1)) % mod1;
            hs[1][j] = (hs[1][j - 1] * B + (s[j] - 'a' + 1)) % mod2;
            pos[j] = tr[pos[j - 1]].ch[s[j] - 'a'];
        }
        {
            U(l, 1, m){
                int r = m;
                pii Hs = get_hash(l, r);
                res += mp1[Hs];
            }
            U(r, 1, m){
                int l = 1;
                pii Hs = get_hash(l, r);
                ++ mp1[Hs];
            }
        }
        {
            int y = fail[m];
            while(y){
                int yy = m - y;
                if(yy >= 1) res += sum[pos[yy]];
                y = fail[y];
            }
        }
        {
            int y = m;
            while(y){
                int yy = m - y + 1;
                pii Hs = get_hash(1, yy - 1);
                res += mp3[Hs];
                y = fail[y];
            }
            y = m;
            while(y){
                pii Hs = get_hash(y + 1, m);
                ++ mp3[Hs];
                y = fail[y];
            }
        }
    }
    cout << res << "\n";
	return ;
}
```
