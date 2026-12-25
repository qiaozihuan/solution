对所有 $s$ 建 Trie，记 $T=t_{a_1}+t_{a_2}+\ldots+t_{a_k}$。

考虑把贡献均摊到每一位上，即 $\sum \operatorname{LCP}(s_i,T)=\sum \limits_i \sum \limits_{j=1}^n [\operatorname{LCP}(s_j,T)\ge i]$，后面这个东西就是 $T$ 的前 $i$ 位所在 Trie 结点下有多少个字符串，相当于一个子树和的形式，最后要求链上子树和。

于是我们只需要找到 $T$ 的最长前缀使得在 Trie 上出现过，直接二分 + 哈希解决，预处理每一个哈希值在 Trie 上的结点编号。二分判定复杂度均摊一下是一个 $\log$ 的。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define i128 __int128
#define endl '\n'

const int N = 4e5 + 10;
const int mod = 1e17 + 3;

int n,m,q,base,tot;
int a[N],ss[N],pw[N],sum[N],sumh[N],len[N];
int tr[N][26];
vector <int> hh[N];
map <int,int> id;

void insert (string s){
    int len = s.size(),u = 0,hsh = 0;
    for (int i = 0 ; i < len ; i++){
        int c = s[i] - 'a';
        hsh = (hsh * base + s[i]) % mod;
        if (!tr[u][c]) tr[u][c] = ++tot,id[hsh] = tot;
        u = tr[u][c];
    }
    ss[u]++;
}
void dfs1 (int u){
    for (int c = 0 ; c < 26 ; c++)
        if (tr[u][c]) dfs1(tr[u][c]),ss[u] += ss[tr[u][c]];
}
void dfs2 (int u){
    for (int c = 0 ; c < 26 ; c++)
        if (tr[u][c]) ss[tr[u][c]] += ss[u],dfs2(tr[u][c]);
}
void solve(){
    cin >> n;
    pw[0] = 1; base = 53;
    for (int i = 1 ; i <= 200000 ; i++) pw[i] = pw[i - 1] * base % mod;
    for (int i = 1 ; i <= n ; i++){
        string s; cin >> s;
        insert(s);
    }
    dfs1(0); dfs2(0);
    cin >> m;
    for (int i = 1 ; i <= m ; i++){
        string s; cin >> s;
        len[i] = s.size(); s = " " + s;
        hh[i].assign(len[i] + 5,0);
        for (int j = 1 ; j <= len[i] ; j++) hh[i][j] = (hh[i][j - 1] * base + s[j]) % mod;
    }
    cin >> q;
    while (q--){
        int sz; cin >> sz;
        for (int i = 1 ; i <= sz ; i++){
            cin >> a[i];
            sum[i] = sum[i - 1] + len[a[i]];
            sumh[i] = ((i128)sumh[i - 1] * pw[len[a[i]]] + hh[a[i]][len[a[i]]]) % mod;
        }
        int L = 1,R = sum[sz],res = 0;
        while (L <= R){
            int mid = (L + R) >> 1;
            int LL = 1,RR = sz,res2 = 0;
            while (LL <= RR){
                int MID = (LL + RR) >> 1;
                if (sum[MID] < mid) res2 = MID,LL = MID + 1;
                else RR = MID - 1;
            }
            int p = res2 + 1,q = mid - sum[res2];
            int hsh = ((i128)sumh[p - 1] * pw[q] + hh[a[p]][q]) % mod;
            if (id.count(hsh)) res = id[hsh],L = mid + 1;
            else R = mid - 1;
        }
        cout << (!res ? 0 : ss[res] - n) << endl;
    }
}
signed main(){
    #ifndef ONLINE_JUDGE
        freopen("test.in","r",stdin);
        freopen("test.out","w",stdout);
    #endif 
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);
    int T = 1; //cin >> T;
    while (T--) solve();
    return 0;
}
```
