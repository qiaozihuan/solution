这种集合的形式一看就很能哈希，直接考虑给每个人随机权值，一个集合的权值就是所有人的权值的和，然后注意到不同的集合最多有 $\mathcal{O}(n + q)$ 个，所以直接用 set 维护每个房间是否已经做过实验，如果已经做过就删掉，每次更新的时候修改一下权值和 set 就好了。

时间复杂度 $\mathcal{O}(q \log n)$.

~~~cpp
#include <bits/stdc++.h>
using namespace std;
typedef unsigned long long ull;
typedef pair<int, int> pii;
const int N = 1e5 + 10, mod = 998244353;
template<typename T>
void dbg(const T &t) { cout << t << endl; }
template<typename Type, typename... Types>
void dbg(const Type& arg, const Types&... args) {
    cout << arg << ' ';
    dbg(args...);
}
mt19937 rnd(11);
int n, m, Q, bel[N], sz[N];
ull val[N], s[N];
set<int>st;
unordered_map<ull, int>mp;
int main() {
    // freopen("data.in", "r", stdin);
    // freopen("data.out", "w", stdout);
    ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
    cin >> n >> m >> Q;
    for (int i = 1; i <= n; i++) {
        bel[i] = 1;
        val[i] = (ull)rnd() * rnd();
        s[1] += val[i]; sz[1]++;
    }
    st.insert(1);
    while (Q--) {
        char op; int x, y;
        cin >> op >> x >> y;
        if (op == 'C') {
            if (bel[x] == y) continue;
            st.erase(bel[x]); st.erase(y); s[bel[x]] -= val[x]; s[y] += val[x]; sz[bel[x]]--; sz[y]++;
            if (!mp.count(s[bel[x]])) st.insert(bel[x]);
            if (!mp.count(s[y])) st.insert(y);
            bel[x] = y;
        } else {
            int ans = 0;
            for (auto it = st.lower_bound(x); it != st.end() && (*it) <= y; it = st.lower_bound(x)) {
                ans += sz[*it]; mp[s[*it]] = 1; st.erase(it);
            }
            cout << ans << '\n';
        }
    }
    return 0;
}
~~~
