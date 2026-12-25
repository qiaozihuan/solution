设 $S_i=\bigoplus\limits_{j=1}^ia_i$，则询问转化为求 $S_{p-1} \oplus (S_n \oplus x)\ (p \in [l,r])$ 的最大值，$S_n \oplus x$ 为定值，容易想到使用 01Trie 维护。

对于 $p\in [l,r]$ 这个限制，考虑对于 01Trie 上的每个节点维护一个 `vector`，表示哪些下标曾经走过这个结点。那么查询时可以走这个结点，当且仅当这个点存在且维护的 `vector` 里面有 $[l,r]$ 之间的数。

这个可以用二分查询，时间复杂度 $O(n\log n\log V)$。

代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define MAXN 600001
#define MAXK 24

int n, m;
int a[MAXN], s[MAXN];
char opt;

namespace Trie{
    struct Node{int son[2]; vector<int> idx;};
    vector<Node> tr(1, {{-1, -1}, {}});
    void modify(int x, int ind){
        for (int i(MAXK-1), now(0); ~i; --i){
            if (tr[now].son[(x>>i)&1] == -1){
                tr[now].son[(x>>i)&1] = tr.size();
                tr.push_back({{-1, -1}, {}});
            }
            tr[now=tr[now].son[(x>>i)&1]].idx.push_back(ind);
        }
    }
    bool check(int x, int l, int r){
        if (x == -1) return false;
        auto it(lower_bound(tr[x].idx.begin(), tr[x].idx.end(), l));
        return it != tr[x].idx.end() && *it <= r;
    }
    int query(int x, int l, int r){
        int res(0);
        for (int i(MAXK-1), now(0); ~i; --i){
            if (check(tr[now].son[!((x>>i)&1)], l, r)) now=tr[now].son[!((x>>i)&1)], res+=1<<i;
            else if (check(tr[now].son[(x>>i)&1], l, r)) now=tr[now].son[(x>>i)&1];
            else break;
        }
        return res;
    }
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);

    cin >> n >> m; for (int i(1); i<=n; cin >> a[i++]);
    Trie::modify(0, 0);
    for (int i(1); i<=n; ++i) Trie::modify(s[i]=s[i-1]^a[i], i);

    for (int x, y, z; m; --m){
        cin >> opt >> x;
        if (opt == 'A'){
            a[++n] = x;
            Trie::modify(s[n]=s[n-1]^x, n);
        }else{
            cin >> y >> z;
            cout << Trie::query(z^s[n], x-1, y-1) << '\n';
        }
    }

    return 0;
}

```
