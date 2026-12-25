一个区间是否能被删空可以通过倒序处理字符串，用一个栈来求出 $R_i$ 代表 $i$ 往后最远能删到 $R_i$。

倒序处理保证了删除的无后效性。正确性显然，这样可以去掉许多无用的状态。复杂度 $\Theta (n)$。

考虑 dp 处理：

$$
f_i=s_i+\min_{i+1 \le j \le R_i+1}{f_j}
$$

转移的依赖关系形成一棵树，我们需要比较两条链的字符串字典序的大小，可以维护哈希加上二分或者倍增，单次 $\Theta (\log n)$。

总复杂度 $\Theta (n \log n)$。

实现使用了随机底数与自然溢出，没被卡。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 5e5 + 5;
const int mod = 998244353;
using u64 = uint64_t;
constexpr int L = 19;

struct node {
    int len = 0;
    int go[L]{};
    u64 h[L]{};
};
int k,n;
string s[N];

string sol(int n,const vector<string> & a,const string & s){
    vector<node> f(n + 1);
    u64 pw[L];
    pw[0] = chrono::steady_clock::now().time_since_epoch().count()
        | (1ULL << 32) | 1;
    for(int i = 1; i < L; i++){
        pw[i] = pw[i - 1] * pw[i - 1];
    }
    auto less = [&](int x,int y) -> bool {
        if(x == y || y == -1) return x != y;
        int rem = min(f[x].len,f[y].len);
        for(int b = rem ? 31 - __builtin_clz(rem) : -1; b >= 0; b--){
            if((1 << b) <= rem && f[x].h[b] == f[y].h[b]){
                rem -= 1 << b;
                x = f[x].go[b];
                y = f[y].go[b];
                if(x == y) return false;
            }
        }
        return x == n || (y != n && s[x] < s[y]);
    };
    vector<pair<int,int> > st;
    st.reserve(n);
    for(int i = n - 1; i >= 0; i--){
        int bst = -1;
        while(!st.empty() && a[s[i] - 'a'][s[st.back().first] - 'a'] == '1'){
            int p = st.back().second;
            if(less(p,bst)) bst = p;
            st.pop_back();
        }
        int j = st.empty() ? n : st.back().first;
        if(bst != -1 && less(bst,j)) j = bst;
        f[i].len = f[j].len + 1;
        f[i].go[0] = j;
        f[i].h[0] = s[i] - 'a' + 1;
        for(int b = 1; b <= 31 - __builtin_clz(f[i].len); b++){
            int mid = f[i].go[b - 1];
            f[i].go[b] = f[mid].go[b - 1];
            f[i].h[b] = f[i].h[b - 1] * pw[b - 1] + f[mid].h[b - 1];
        }
        st.emplace_back(i,less(i,bst) ? i : bst);
    }
    string ans;
    for(int i = 0; i != n; i = f[i].go[0]) ans += s[i];
    return ans;
}

signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin >> k >> n;
    vector<string> a(k);
    for(auto& str : a) cin >> str;
    string s;
    cin >> s;
    cout << sol(n,a,s);
    return 0;
}
```
