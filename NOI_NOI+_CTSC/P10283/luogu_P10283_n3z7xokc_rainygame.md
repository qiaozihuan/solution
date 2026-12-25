模拟赛半小时会了紫，但是挂成 24 了。/kk

看到这个又有前缀又有 `01` 串，肯定先上 01-Trie 考虑！假设要加入第 $i$ 个串，前 $i-1$ 个串（拓展完的）已经加入了 01-Trie，那么就先往下走完原本的 `01` 串，如果这个时候到了一个没有串到过的结点，那么就说明它不是任何一个串的前缀，可以不用管了，否则需要继续往下直到“开辟”了一个新的结点。

那怎么往下走呢？目标肯定是找到一个“有一个儿子为空”的结点，然后“开辟”它的一个新儿子。如果已经求出了左右子树分别需要走多少步才能走到这种结点，那么直接往少的那边走就行了。实际也确实如此，需要对每个结点记录一个 $f_u$ 表示 $u$ 子树的叶子到 $u$ 的距离最小值，等走完了再重新更新所有祖先的 $f$（$f_u=\min\{f_{ls},f_{rs}\}+1$），复杂度不变。

但是要考虑一种情况，如果走到了本来就有串结束的位置，该怎么办？首先这个位置一定是叶子，其次此时两个串都不能呆在这个结点了，所以解法是直接给这个叶子加上左右儿子，分别让两个串终止在两个位置上。因为这时它的代价的 $2$（将两个串的长度都加一），所以这种叶子 $f_u=2$。

最后还有一种情况，就是可能一个串走完没有扩展的部分就已经开辟了新的结点，但这时前面还有一些结点是它的前缀。我懒得处理这个，所以在插入之前直接按照长度排序就可以不处理这个了。

最后关于复杂度，注意到一个串继续往下走当且仅当它前面都满儿子了且其兄弟的最小深度比它大，画一下图就会发现此时令一颗子树一定比它大，所以按照启发式合并的思路，容易证明复杂度是 $O(\sum\lvert S\rvert \log \sum\lvert S\rvert)$ 的。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define MAXN 20000005

int n, ans;
string s[100005];

namespace Trie{
    set<int> st; int ct; struct Node{int t[2], dmn, fa;}tr[MAXN];
    void ins(string s){
        int p(0), las(ct);
        for (auto i: s){
            if (!tr[p].t[i-'0']) tr[tr[p].t[i-'0']=++ct].fa = p, tr[ct].dmn = 1; p = tr[p].t[i-'0'];
        }
        while (las == ct){
            int lst(tr[tr[p].t[0]].dmn < tr[tr[p].t[1]].dmn ? tr[p].t[0] : tr[p].t[1]);
            if (!lst) tr[lst=++ct].fa = p, tr[lst].dmn = 1; tr[p].t[tr[tr[p].t[0]].dmn>=tr[tr[p].t[1]].dmn] = lst; p = lst; ++ans;
        }
        st.insert(p); tr[p].dmn = 2;
        if (st.count(tr[p].fa)){
            ++ans; st.erase(tr[p].fa); st.insert(tr[tr[p].fa].t[p==tr[tr[p].fa].t[0]]=++ct); tr[ct].dmn = 2;
            tr[ct].fa = tr[p].fa;
        }
        for (p=tr[p].fa; p; p=tr[p].fa){
            tr[p].dmn = min(tr[tr[p].t[0]].dmn, tr[tr[p].t[1]].dmn)+1;
        }
    }
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);

    cin >> n; for (int i(1); i<=n; ++i) cin >> s[i];
    sort(s+1, s+n+1, [](string s, string t){return s.size() > t.size();});
    for (int i(1); i<=n; ++i) Trie::ins(s[i]); cout << ans;

    return 0;
}

```
