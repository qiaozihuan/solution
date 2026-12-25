提供一个人类智慧做法。  
考虑在 trie 上 dfs 的过程中三进制状压每一个有效祖先，然后用当前节点匹配祖先并更新根链每种状态方案数，向下递归就把当前节点压到状态里，回溯就直接整体右移。  
理论最坏时间复杂度 $O(t\times 10 \times (n+m) \times 3^{10} \times 100)$。但是似乎有效状态数只有 $400$ 多种，远远没到 $3^{10}$，有效祖先也不是很多，而且时限很大，最大点只跑了半秒。  
```cpp
#include<bits/stdc++.h>
using namespace std;
// #define int long long 
#define rep(i, a, b) for(int i = (a) ; i <= (b) ; i++)
#define per(i, a, b) for(int i = (b) ; i >= (a) ; i--)
constexpr int mod = 1e9 + 7;

int n, m;
void add(int &x, int y){
    x += y;
    if(x >= mod)
        x -= mod;
}
struct node{
    int ch[26];
    int typ;
}t[500000 + 10];
int cnt = 0;
int dp[200000], ddp[200000];
void clear(){
    rep(i, 0, cnt){
        memset(t[i].ch, 0, sizeof t[i].ch);
        t[i].typ = 0;
    }
    cnt = 0;
}
int pw[15];
void dfs(int u, vector<int> &fa){
    vector<int> ffa = fa;
    if(t[u].typ == 1)
        ffa.emplace_back(1);
    else if(t[u].typ == 2)
        ffa.emplace_back(2);
    int len = fa.size();
    if(t[u].typ == 0){
        rep(i, 0, 25){
            if(!t[u].ch[i])
                continue;
            dfs(t[u].ch[i], fa);
        }
    }
    else if(t[u].typ == 1){
        memset(ddp, 0, sizeof(int) * pw[ffa.size()]);
        rep(pre, 0, pw[len] - 1){
            if(!dp[pre])
                continue;
            add(ddp[pre * 3 + 1], dp[pre]);
            rep(i, 0, len - 1){
                int W = pw[len - i - 1];
                if(fa[i] == 2 && (pre / W) % 3 >= 1){
                    int nxt = (pre - W) * 3;
                    add(ddp[nxt], dp[pre]);
                }
            }
        }
        memcpy(dp, ddp, sizeof(int) * pw[len + 1]);
        rep(i, 0, 25){
            if(!t[u].ch[i]) continue;
            dfs(t[u].ch[i], ffa);
        }
        memset(ddp, 0, sizeof(int) * pw[len]);
        rep(i, 0, pw[len + 1]) 
            add(ddp[i / 3], dp[i]);
        memcpy(dp, ddp, sizeof(int) * pw[len]);
    }
    else{
        memset(ddp, 0, sizeof(int) * pw[ffa.size()]);
        rep(pre, 0, pw[len] - 1){
            if(!dp[pre])
                continue;
            add(ddp[pre * 3 + 2], dp[pre]);
            rep(i, 0, len - 1){
                if(fa[i] == 1 && (pre / pw[len - i - 1]) % 3 >= 1){
                    int nxt = (pre - pw[len - i - 1]) * 3 + 1;
                    add(ddp[nxt], dp[pre]);
                    rep(j, i + 1, len - 1){
                        if(fa[j] == 1 && (pre / pw[len - j - 1]) % 3 >= 1){
                            int nnxt = (pre - pw[len - i - 1] - pw[len - j - 1]) * 3;
                            add(ddp[nnxt], dp[pre]);
                        }
                    }
                }
            }
        }
        memcpy(dp, ddp, sizeof(int) * pw[len + 1]);
        rep(i, 0, 25){
            if(!t[u].ch[i]) continue;
            dfs(t[u].ch[i], ffa);
        }
        memset(ddp, 0, sizeof(int) * pw[len]);
        rep(i, 0, pw[len + 1]) 
            add(ddp[i / 3], dp[i]);
        memcpy(dp, ddp, sizeof(int) * pw[len]);
    }
}
void insert(string s, int typ){
    int now = 0;
    for(auto ch : s){
        int c = ch - 'a';
        if(!t[now].ch[c])
            t[now].ch[c] = ++cnt;
        now = t[now].ch[c];
    }
    t[now].typ = typ;
}
void solve(int T){
    clear();
    cin >> n >> m;
    string s;
    rep(i, 1, n){
        cin >> s;
        insert(s, 2);
    }
    rep(i, 1, m){
        cin >> s;
        insert(s, 1);
    }
    memset(dp, 0, sizeof dp);
    memset(ddp, 0, sizeof ddp);
    dp[0] = 1;
    vector<int> vec;
    dfs(0, vec);
    cout << "Case #" << T << ": " << dp[0] << '\n';
}
signed main(){
    ios::sync_with_stdio(false);
    pw[0] = 1;
    rep(i, 1, 13)
        pw[i] = pw[i - 1] * 3;
    int t;
    // read(t);
    cin >> t;
    rep(i, 1, t)
        solve(i);
    return 0;
}
```
