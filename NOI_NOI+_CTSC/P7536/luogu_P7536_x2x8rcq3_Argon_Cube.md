Update: https://www.luogu.com.cn/discuss/1435357 给出的文件中指出了我的代码是有误的（一个 `k` 打成了 `j`），虽然根本没看懂 AI 说了啥。感谢指正，同时也把 $B=2500$ 再改大了些。

-----

称输入的集合为 $S$。容易发现，我们每次选的 $x$ 要么形如 $x=S_i$ 要么形如 $x=S_i-S_j$，于是显然只有 $\Omicron(K^2)$ 种可能的 $x$。暴力找出所有合法的 $x$ 并算出这个 $x$ 能覆盖到 $S$ 中的哪些数，显然现在问题变成了一个重复覆盖问题。我们称合法的 $x$ 构成的集合为 $T$。

众所周知重复覆盖问题是经典的 NP-Complete 问题，题目给定的因数条件看起来不足以把本题变成 P 问题。但是有了这个条件，看起来对于重复覆盖问题能构造出来的数据都很弱，再加上 $K$ 非常小，让我们先丢掉 Dancing Links X，尝试用简单的乱搞通过这个题。

容易发现，如果每一个 $x$ 能覆盖到的数 $y$ 都能覆盖到，我们显然是不会选 $x$ 的，可以 $\Omicron(K^4)$ 暴力把这些 $x$ 从 $T$ 中删掉。

对于 $T$ 中剩下的数，考虑直接随机打乱加贪心：

* 首先有一个朴素的贪心：维护一个集合 $S_0$，代表现在选上的 $x$ 可以覆盖到哪些数。我们遍历 $T$ 中的每一个元素 $x$，如果选上 $x$ 不会使 $S_0$ 变大，那么显然选 $x$ 是没用的；否则直接选上 $x$。

* 这个贪心看起来就不像能过的样子，我们考虑把这个贪心加强一下：每当我们选了一个 $x$，就枚举所有以前选的数 $y$，如果删去 $y$ 不会使 $S_0$ 变小就删去 $y$。

* 看起来还是有被 Hack 的可能，于是我们把上面的贪心做 $B=2\times 10^5$ 遍（如果你想的话可以卡时），每次贪心前随机打乱 $T$ 中元素的遍历顺序。事实上由于数据很弱，$B=1$ 也可以通过本题目前的数据。

```
#include <algorithm>
#include <iostream>
#include <vector>
#include <bitset>
#include <string>
#include <random>
#include <array>
#include <ctime>
#include <cmath>
#include <set>

#define rgall(arr)          (arr).begin(),(arr).end()
#define rgo1(arr,cnt)       (arr).begin()+1,(arr).begin()+1+(cnt)
#define rgcnt(arr,cnt)      (arr).begin(),(arr).begin()+(cnt)
#define rgany(arr,rgl,rgr)  (arr).begin()+(rgl),(arr).begin()+(rgr)
#define fori(i,a,b)         for(int i=(a);i<=(b);i++)
#define ford(i,a,b)         for(int i=(a);i>=(b);i--)
#define fori0(i,a,b)        for(int i=(a);i<(b);i++)
#define ford0(i,a,b)        for(int i=(a);i>(b);i--)
#define fr first
#define sc second

using namespace std;

const long long eps=1e-9;

vector<pair<long long,long long>> va,va0;
vector<long long> vb,ans;
array<int,50> vc;

void add(long long a,long long l,long long r,int n)
{
    if((n+2)*a<r-l)
        return;
    long long res=0;
    fori0(i,0,n)
        if(!(vb[i]%a))
            res|=1ll<<i;
    if(__builtin_popcountll(res)==r/a-(l-1)/a)
        va.emplace_back(a,res);
}

int main(int argc,char* argv[],char* envp[])
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    clock_t start=clock();
    long long n,l,r;
    long double l0,r0;
    cin>>n>>l0>>r0;
    l=l0*1e5+0.1,r=r0*1e5+0.1;
    fori(i,1,n)
    {
        long double a;
        cin>>a,vb.push_back((long long)(a*1e5+0.1));
    }
    for(auto i:vb)
        add(i,l,r,n);
    for(auto i:vb)
        for(auto j:vb)
            if(i<j)
                add(j-i,l,r,n);
    fori0(i,0,va.size())
    {
        bool fl=true;
        fori0(j,0,va.size())
        {
            if(i==j)
                continue;
            auto a=va[i],b=va[j];
            if(a.sc==b.sc&&i<j||a.sc<b.sc&&(a.sc|b.sc)==b.sc)
                fl=false;
        }
        if(fl)
            va0.push_back(va[i]);
    }
    va=va0;
    // for(auto i:va)
    //     cerr<<i.fr<<' '<<i.sc<<endl;
    default_random_engine rdeg(time(nullptr));
    fori(_,0,2e5) // greedy count
    {
        shuffle(rgall(va),rdeg);
        vector<int> vi;
        vc.fill(0);
        long long a1=0,a2=0;
        fori0(i,0,va.size())
        {
            long long a=va[i].sc;
            if((a|a1)==a1)
                continue;
            a1|=a;
            fori0(j,0,n)
                if(a&1ll<<j)
                    ++vc[j],a2|=(vc[j]>1)*1ll<<j;
            fori0(j,0,vi.size())
            {
                long long b=va[vi[j]].sc;
                if((b|a2)!=a2)
                    continue;
                fori0(k,0,n)
                    if(b&1ll<<k)
                        --vc[k],a2^=(vc[k]==1)*1ll<<k;
                vi.erase(vi.begin()+j),--j;
            }
            vi.push_back(i);
        }
        if(ans.empty()||vi.size()<ans.size())
        {
            ans.clear();
            for(int i:vi)
                ans.push_back(va[i].fr);
        }
        if((clock()-start)/CLOCKS_PER_SEC>0.99)
                break;
    }
    cout.setf(ios_base::fixed,ios_base::floatfield);
    cout.precision(9);
    for(auto i:ans)
        cout<<i*1e-5<<endl;
    return 0;
}
```

顺带一提，DLX 跑的看起来也挺快的，但是鉴于原题的数据强度也不好说啥了/xk

::::info[GPT 写的 DLX]

```cpp

#include <bits/stdc++.h>
using namespace std;

using ll = long long;
using ull = unsigned long long;

constexpr ll SCALE = 100000;

int K;
ll A, B;
vector<ll> S;
unordered_map<ll, int> id;

struct Row {
    ll x;
    ull mask;
};

vector<Row> rows;
vector<int> col[50];
vector<int> path, answer;

ull FULL;

ll readDecimal(string s) {
    bool neg = false;
    if (s[0] == '-') {
        neg = true;
        s = s.substr(1);
    }

    ll a = 0, b = 0;
    int p = s.find('.');
    if (p == -1) {
        a = stoll(s);
    } else {
        a = stoll(s.substr(0, p));
        string t = s.substr(p + 1);
        while (t.size() < 5) t += '0';
        if (t.size() > 5) t.resize(5);
        if (!t.empty()) b = stoll(t);
    }

    ll res = a * SCALE + b;
    return neg ? -res : res;
}

void printDecimal(ll x) {
    cout << x / SCALE << '.'
         << setw(5) << setfill('0') << x % SCALE
         << setfill(' ') << '\n';
}

// 构造合法候选操作
void build() {
    set<ll> cand;

    for (int i = 0; i < K; i++) {
        cand.insert(S[i]);
        for (int j = 0; j < i; j++) {
            cand.insert(S[i] - S[j]);
        }
    }

    map<ull, ll> best;

    for (ll x : cand) {
        if (x <= 0) continue;

        // 先判断生成的数的数量，避免枚举过多倍数
        ll l = (A + x - 1) / x;
        ll r = B / x;

        if (l > r || r - l + 1 > K) continue;

        ull mask = 0;
        bool ok = true;

        for (ll t = l; t <= r; t++) {
            ll v = t * x;
            auto it = id.find(v);

            if (it == id.end()) {
                ok = false;
                break;
            }

            mask |= 1ULL << it->second;
        }

        if (!ok || mask == 0) continue;

        if (!best.count(mask) || x < best[mask])
            best[mask] = x;
    }

    for (auto [mask, x] : best)
        rows.push_back({x, mask});

    // 删除被其他行严格包含的行
    vector<bool> del(rows.size(), false);

    for (int i = 0; i < (int)rows.size(); i++) {
        for (int j = 0; j < (int)rows.size(); j++) {
            if (i == j) continue;

            ull a = rows[i].mask;
            ull b = rows[j].mask;

            if (a != b && (a | b) == b) {
                del[i] = true;
                break;
            }
        }
    }

    vector<Row> tmp;
    for (int i = 0; i < (int)rows.size(); i++)
        if (!del[i]) tmp.push_back(rows[i]);

    rows.swap(tmp);

    // 建立列到行的邻接表
    for (int i = 0; i < (int)rows.size(); i++) {
        for (int j = 0; j < K; j++) {
            if (rows[i].mask >> j & 1)
                col[j].push_back(i);
        }
    }

    // 大覆盖集合优先
    for (int i = 0; i < K; i++) {
        sort(col[i].begin(), col[i].end(),
             [&](int a, int b) {
                 return __builtin_popcountll(rows[a].mask) >
                        __builtin_popcountll(rows[b].mask);
             });
    }
}

// 记忆化：同一个覆盖状态，已经用更少操作到达过
unordered_map<ull, int> vis;

bool dfs(ull covered, int dep, int limit) {
    if (covered == FULL) {
        answer = path;
        return true;
    }

    if (dep == limit) return false;

    auto it = vis.find(covered);
    if (it != vis.end() && it->second <= dep)
        return false;
    vis[covered] = dep;

    ull rem = FULL ^ covered;
    int remain = __builtin_popcountll(rem);

    // 最大新增覆盖数
    int mx = 0;
    for (auto &r : rows) {
        mx = max(mx, __builtin_popcountll(r.mask & rem));
    }

    if (mx == 0) return false;

    int lower = (remain + mx - 1) / mx;
    if (dep + lower > limit) return false;

    // 选择可选行数最少的未覆盖列
    int best = -1;
    int bestCnt = INT_MAX;

    for (int i = 0; i < K; i++) {
        if (covered >> i & 1) continue;

        int cnt = 0;
        for (int j : col[i]) {
            if (rows[j].mask & rem)
                cnt++;
        }

        if (cnt < bestCnt) {
            bestCnt = cnt;
            best = i;
        }

        if (cnt <= 1) break;
    }

    if (best == -1 || bestCnt == 0)
        return false;

    vector<int> choices;

    for (int j : col[best]) {
        if (rows[j].mask & rem)
            choices.push_back(j);
    }

    // 优先选择新增覆盖元素最多的行
    sort(choices.begin(), choices.end(),
         [&](int a, int b) {
             return __builtin_popcountll(rows[a].mask & rem) >
                    __builtin_popcountll(rows[b].mask & rem);
         });

    for (int j : choices) {
        path.push_back(j);

        if (dfs(covered | rows[j].mask, dep + 1, limit))
            return true;

        path.pop_back();
    }

    return false;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    cin >> K >> A >> B;
    A *= SCALE;
    B *= SCALE;

    S.resize(K);

    for (int i = 0; i < K; i++) {
        string s;
        cin >> s;
        S[i] = readDecimal(s);
        id[S[i]] = i;
    }

    FULL = (1ULL << K) - 1;

    build();

    int mx = 0;
    for (auto &r : rows)
        mx = max(mx, __builtin_popcountll(r.mask));

    int lower = (K + mx - 1) / mx;

    for (int limit = lower; ; limit++) {
        vis.clear();
        path.clear();

        if (dfs(0, 0, limit))
            break;
    }

    for (int i : answer)
        printDecimal(rows[i].x);

    return 0;
}

```

::::
