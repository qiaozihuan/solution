吃到史了。

考虑单次询问，首先同颜色的肯定排在一起最优，因为你希望对于每一个数有尽可能多的区间贡献到，拆开显然不优。

推一波式子，于是就转化为求 $c$ 的所有排列使得 $f(c)=\sum \limits_{1 \le i<j \le |c|} c_ic_j(j-i+1)$ 最小，然后发现 $c$ 一定是单峰的，即对于所有排名为奇数和偶数的，从左右两端一个个加进去，于是用 $O(n \log n)$ 的时间复杂度解决了前五个 Subtask。

多次询问注意到我们要维护颜色的出现次数，考虑莫队，但是我们不方便将一个序列直接整理成单峰的。这里使用根号分治，对于所有出现次数 $>\sqrt n$ 的单独加入，$\le \sqrt n$ 一起加入，然后序列长度量级为 $O(\sqrt n)$，因为对于相同的数是容易处理的，使用双向链表即可做到 $O(n \sqrt q+q\sqrt n)$，但是我很懒用的 set。

```cpp
#include <bits/stdc++.h>
using namespace std;
mt19937 Rand(665431);
#define LL long long
#define endl '\n'
#define pii pair<int,int>
#define fi first
#define se second

const int N = 3e5 + 10;
const int inf = 1e9;

int n,m,q,B,Bm;
int a[N],b[N],cnt[N]; LL F[N],res[N];
struct qry{ int l,r,id; };
qry qq[N];
set <int> key;

bool cmpq (qry x,qry y){
    if ((x.l / Bm) != (y.l / Bm)) return x.l < y.l;
    return ((x.l / Bm) & 1 ? x.r < y.r : x.r > y.r);
}
void add (int x){
    if (cnt[x] && cnt[x] <= B) b[cnt[x]]--;
    cnt[x]++;
    if (cnt[x] == B + 1) key.insert(x);
    if (cnt[x] <= B) b[cnt[x]]++;
}
void del (int x){
    if (cnt[x] <= B) b[cnt[x]]--;
    cnt[x]--;
    if (cnt[x] == B) key.erase(key.find(x));
    if (cnt[x] && cnt[x] <= B) b[cnt[x]]++;
}
LL query (int len){
    vector <int> mid,midl,midr;
    vector <pii> l,r;
    vector <pii> vec;
    int f = 0;
    for (int i = 1 ; i <= B ; i++){
        if (!b[i]) continue;
        if (!f) l.push_back({i,(b[i] + 1) / 2}),r.push_back({i,b[i] / 2});
        else l.push_back({i,b[i] / 2}),r.push_back({i,(b[i] + 1) / 2});
        f ^= (b[i] & 1);
    }
    reverse(r.begin(),r.end());
    for (auto i : key) mid.push_back(cnt[i]);
    sort(mid.begin(),mid.end());
    for (auto i : mid){
        if (!f) midl.push_back(i);
        else midr.push_back(i);
        f ^= 1;
    }
    reverse(midr.begin(),midr.end());
    LL m = 0;
    for (auto i : l) if (i.se) vec.push_back(i),m += i.se;
    for (auto i : midl) vec.push_back({i,1}),m++;
    for (auto i : midr) vec.push_back({i,1}),m++;
    for (auto i : r) if (i.se) vec.push_back(i),m += i.se;
    LL res = 0,res2 = 0,s1 = 0,s2 = 0,cc = 0;
    for (auto i : vec){
        LL val = i.fi,cnt = i.se;
        res2 += cnt * (cnt - 1) / 2 * val * val * m;
        res2 += cnt * s1 * val * m;
        LL l = cc + 1,r = cc + cnt,sum = (LL)(l + r) * (r - l + 1) / 2 * val;
        res += s1 * sum; res -= s2 * val * cnt;
        res += F[cnt] * val * val;
        res += cnt * s1 * val; 
        cc += cnt; s1 += cnt * val; s2 += sum; 
    }
    res = (res2 - res) * 2;
    for (auto i : vec) res += (LL)i.fi * i.fi * (m - 1) * i.se;
    res += (LL)(m - 1) * len; res >>= 1;
    res = (LL)m * len * (len + 1) / 2 - res;
    return res;
}
void solve(){
    cin >> n >> q; B = 250; Bm = max(1,(int)(n / sqrt(q)));
    for (int i = 1 ; i <= n ; i++) cin >> a[i];
    for (int i = 1 ; i <= n ; i++) F[i] = F[i - 1] + (LL)i * (i - 1) / 2 + i;
    for (int i = 1 ; i <= n ; i++) F[i] -= i;  
    for (int i = 1 ; i <= q ; i++){
        int l,r;
        cin >> l >> r;
        qq[i] = {l,r,i};
    }
    sort(qq + 1,qq + q + 1,cmpq);
    int l = 1,r = 0;
    for (int i = 1 ; i <= q ; i++){
        while (l > qq[i].l) add(a[--l]);
        while (r < qq[i].r) add(a[++r]);
        while (l < qq[i].l) del(a[l++]);
        while (r > qq[i].r) del(a[r--]);
        res[qq[i].id] = query(r - l + 1);
    }
    for (int i = 1 ; i <= q ; i++) cout << res[i] << endl;
}
int main(){ 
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
