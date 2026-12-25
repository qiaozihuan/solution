作为出题人浅浅复活一下。在正式开始题解之前，大家可以无奖竞猜此题的年龄，答案最后揭晓。

以下是从讲题 ppt 上贺下来的题解。

---

考虑按 $A\cap B$ 中的元素进行 DP。设 $A\cap B$ 中的元素为 $0=x_0< x_1<\ldots<x_k=L$，记 $f_k$ 为 $L\gets x_k,A\gets A\cap [0,x_k], B\gets B\cap [0,x_k]$ 时的答案，则有 $f_0=1$。
$$f_i = \min_{0\le j<i}\left\{f_j+d_A(x_j,x_i)+d_B(x_j,x_i)-1\right\}$$
其中 $d_A(x,y)$ 为 $A$ 中包含 $x,y$ 且排序后相邻项差不超过 $a$ 的子集大小 $-1$, $d_B(x,y)$ 同理。

尝试刻画 $d_A(x,y)$。记 $\mathrm{nxt}_A(x)$ 为 $A$ 中不超过 $x+a$ 的最大元素，由 $A$ 中除 $L$ 以外的所有 $x$ 向 $\mathrm{nxt}_A(x)$ 连边得到一棵以 $L$ 为根的树 $T_A$。注意到
$$\varepsilon_A(x,y):=d_A(x,y)-\mathrm{dep}_A(x)+\mathrm{dep}_B(x)\in \{0,1\}$$
于是令 $g_i=f_i+\mathrm{dep}_A(x_i)+\mathrm{dep}_B(x_i)$，则有
$$g_i=\min_{0\le j<i}\left\{g_j+\varepsilon_A(x_j,x_i)+\varepsilon_B(x_j,x_i)-1\right\}$$

考虑 $T_A$ 从根开始，每次从小到大遍历当前节点儿子的子树所生成的 DFS 序 $\mathrm{id}_A$，注意到 $\varepsilon_A(x,y)=\left[\mathrm{id}_A(x)<\mathrm{id}_A(y)\right]$。
于是可以在求出 $g_i$ 后将其挂到 $(\mathrm{id}_A(x_i),\mathrm{id}_B(x_i))$ 上，并使用二维数据结构/CDQ分治维护做到 $O(n\log^2n)$。

又注意到最优决策点的 $g_j$ 不超过当前最小 $g$ 值 $+1$，故可为这两种取值分别开一个数据结构，所有查询都形如 "$x>x_0,y>y_0$ 的区域中是否有点"，使用线段树维护区间 max 即可。复杂度为 $O(n\log n)$。

---

以下是故事环节。

先公布答案，此题实际上已经有将近六岁的高龄了。2020 年初，也就是我初三的时候，有个神秘人物拉我进一个 OI 交流群，虽然不认识但也没多想就进了。进群后潜水了若干天，发现群里的小朋友（至少在当时）并没有什么实力强劲的家伙，当时还是小朋友心态的我遂秀了一波实力（虽然相比后来其实很菜，但当时数据结构已经小有水平，切了十几个 Ynoi，比较膨胀），收获了若干小迷弟（难绷）

后来不久我萌生了出比赛的想法，自己口胡了五个题，包括什么神秘点分治套莫队，什么回文矩阵，什么高维莫反板子，还有一个树上分治 FFT，而且当时太菜做出来的东西还是跟树高有关的（绷）总之现在看来并没有能称得上题的玩意，但是当时莫名觉得自己很会出，可能是小朋友的自信导致的。

总之最后缺了一个签到，于是在群里拉取了若干小迷弟组了个团，叫 FCOI。当时也还是小朋友的 @[SUNCHAOYI](https://www.luogu.com.cn/user/183603) 给我扔了一道贪心作为签到，题目名叫**公共巴士**。没错就是这题的前身，其内核与本题是完全一致的。我本来以为知道这题的所有人都退役了，直到考前两天我无聊翻了下参赛名单，才发现他上了大学打起了 ACM，还报了 THUPC，登了两年未见的洛谷发现他还当了题解志愿者。挺开心的，能坚持自己的热爱真的很不容易，希望不要介意我偷偷把题投了（

诶？这题也不是贪心呀。没错，几天后我寻思了一下这贪心的正确性，一不小心给叉掉了。我简单跟原出题人说了一下之后开始俺寻思，愣是造了个 $O(n\min\{n,a,b\})$ 做法救回了半截。当然显然也没法当签到使了，后面好像又换了一个真签到，总之好不容易终于交审了，结果先是因为题面不规范秒挂，然后又是因为题目质量问题不出所料的似了。

再后来我们几个小朋友就打算先出个简单场，可惜还是因为种种原因不了了之了。最大的原因是，当时不是疫情嘛，学校网课我是一点听不下去，我就在谷上做题，研究数据结构，还写了很多省选题，其中 ZJOI 的一些题给我留下了深刻的印象。

扯远了，总之就是我的水平在半年间提升了好几个档次，在重新审视下我认为原来的那些题不堪一用，并意识到提升实力才是我当下的第一要务。我向团员们说明了情况后就闭关修炼了，随着我的离开，这个小团队也就沉寂了下来。

随之而来的是 NOIP 2020 和 WC 2021，我也没辜负近一年来的努力，成功在上海赛区一鸣惊人，加入了 gk 老师的小班并认识了省里的高手们。APIO 2021 出现了一些小插曲，导致我竟然只能压线拿 Cu，不过我并没有很在意，**反正 NOI 正常发挥就行**。

然后就喜迎 NOI 2021 了。考前刚好是我生日，喜欢的妹子给我发来了生日祝福+考试祝福，特别开心，**想着拿了 Au 就跟她表白， Ag 也不错，whk 不会有什么压力了，说不定能和她一起来 THU，也能自己认真打磨优秀的问题了**。考前一晚复习了下模板题，眼神瞥过一个叫 **LGV 定理** 的模板，没做过，我一看**感觉没什么用**，给 pass 了。

在这么多 flag 的共同作用下，结果可想而知了。D1T1 这种简单数据结构，平时的我肯定能 1h 速切，结果因为一个蠢的令人发指的 `if()if()...; else ...;` 卡了 3.5h；D1T2 则是一点想法没有，谁能想到竟是考前略过的 LGV 板子，又浪费了半小时；D1T3 倒是容易，Tarjan+虚树，但仅剩 1h，也无力回天，只来得及敲完缩点和暴力。出来发现人均 AK 已经很难受了，一查分 **T1 竟然被卡了一个点**。结果心态就爆了，Day 2 只想着要翻盘，结果就是两天连爆，D1T1,D1T3,D2T1,D2T2，四个本应轻易拿下的 DS 最终一个没过，喜提了 Cu rk 2。领完牌子哭了很久，好在**还有一年**，也是很快振作了起来。我的恋爱 flag 也是顺理成章的倒下了（暂时的，现在已经在一起甜甜蜜蜜啦）

时间来到 NOIP 2021，这场发挥一般，T3 在关键性质都看到的情况下卡在了最后一步，最终省排 rk9，刚好在队线外一名，除开女队是线外两名。8 人的省队名额和上海近年最强两届的阵容显得格格不入，好在 efz 作为主办方有 7 个 C 队名额。什么？我不是 efz 的？那也没关系，我对自己什么性质还是很清楚的，越难的场次越容易爆出逆天的发挥，这是我的既往经验，NOIP 在我前面的选手有几个硬实力并不如我，**省选我能翻盘**。

WC 2022 没有什么压力，轻松拿下 wordle 的 96pts 并发现 T1 不会后果断大战 lxl 题，可惜被无增回滚初见杀了，胡出来了复杂度相同的莫二离做法可惜太复杂场上写不了。不过最终也是拿到了 Au，这更坚定了我省选翻盘的信心。彼时疫情有一次反扑，虽然 WC 线上了但我觉得联合省选总没什么问题，大不了全国一起推迟。

接下来的事情大家都知道了，上海成为了唯一一个没有省选的省份，上海其他 NOIP 没发挥好的强手都被 efz 用 C 队捞了回来，我成为了这场无妄之灾的唯一输家。后来我也尝试过买 C，虽然我个人实力显然稳居 C 类名额竞争者的前几，但无奈我校近十几年都在 OI 方面没什么大的建树，且上海已经有了 efz 的 7 个 C，自然不可能再留一个名额给我。APIO 2022 完全没有心情，打完三个暴力直接挂机，虽然也是拿到了 Au 但已经不重要了。我退役了。

偶然间我想到了当年的问题。这次我够强了，我做到了 $O(n\log n)$，甚至 $O(n\log \log n)$。真的是很漂亮的问题，可惜已经没法和当年的小朋友们，或者别的谁一起分享这份喜悦了。

略过我 MO 翻盘的部分，总之最后还是成功来了茶园，大一进了蒜薢的群结果没人提面试什么的，就一直没进。不过活倒没少干，经常和 JV 他们造题什么的，甚至代写了一个 std。喜欢 JV 小姐的题（MO 区的神秘发电）后面 JV 润 MIT 了我才正式进的蒜薢，所以说起来这还是我以个人名义投的第一道题，不过非常可惜被爆标了。放心以后还会有我的题的（

旧时代的遗迹：

![](https://cdn.luogu.com.cn/upload/image_hosting/vxuoq09e.png)

---

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1e6 + 5, INF = 1e9;
int n, m, k, xa[N], xb[N], nxta[N], nxtb[N], ida[N], idb[N], cnt, g[N]; ll L, a, b, A[N], B[N];
vector<int> sona[N], sonb[N];
ll read() {
    ll res = 0; char c = getchar();
    while (c > '9' || c < '0') c = getchar();
    while (c >= '0' && c <= '9') res = res * 10 + c - 48, c = getchar();
    return res;
}
class segTree {
  public:
    void init(int n) {
        nn = n;
        build(1, nn, 1);
    }
    void clear() { clear(1, nn, 1); }
    void modify(int p, int v) { modify(1, nn, 1, p, v); }
    int rangeMax(int L, int R) { return rangeMax(1, nn, 1, L, R); }

  private:
    int nn, mx[N << 2];
    void pushup(int x) {
        mx[x] = max(mx[x << 1], mx[x << 1 | 1]);
    }
    void build(int l, int r, int x) {
        if (l == r) {
            mx[x] = -INF;
            return;
        }
        int mid = l + r >> 1;
        build(l, mid, x << 1);
        build(mid + 1, r, x << 1 | 1);
        pushup(x);
    }
    void clear(int l, int r, int x) {
        if (mx[x] == -INF) return;
        mx[x] = -INF;
        if (l == r) {
            return;
        }
        int mid = l + r >> 1;
        clear(l, mid, x << 1);
        clear(mid + 1, r, x << 1 | 1);
    }
    void modify(int l, int r, int x, int p, int v) {
        if (l == r) {
            mx[x] = v;
            return;
        }
        int mid = l + r >> 1;
        if (p <= mid) modify(l, mid, x << 1, p, v);
        else modify(mid + 1, r, x << 1 | 1, p, v);
        pushup(x);
    }
    int rangeMax(int l, int r, int x, int L, int R) {
        if (L <= l && r <= R) return mx[x];
        if (L > r || R < l) return -INF;
        int mid = l + r >> 1;
        return max(rangeMax(l, mid, x << 1, L, R), rangeMax(mid + 1, r, x << 1 | 1, L, R));
    }
} *st0, *st1;
void initAcapB() {
    int i = 1, j = 1;
    while (i <= n && j <= m) {
        if (A[i] < B[j]) i++;
        else if (A[i] > B[j]) j++;
        else xa[++k] = i, xb[k] = j, i++, j++;
    }
}
bool initNxt(int nn, ll *AA, ll aa, int *nxt) {
    for (int i = 1, j = 1; i < nn; i++) {
        while (j <= nn && AA[j] <= AA[i] + aa) j++;
        if (j <= i + 1) return 0;
        nxt[i] = j - 1;
    }
    return 1;
}
void dfs(int x, vector<int> *son, int *id) {
    id[x] = ++cnt;
    for (int y: son[x]) dfs(y, son, id);
}
void initTree(int nn, int *nxt, vector<int> *son, int *id) {
    for (int i = 1; i < nn; i++)
        son[nxt[i]].push_back(i);
    cnt = 0;
    dfs(nn, son, id);
}
int main() {
    n = read(), m = read(), L = read(), a = read(), b = read();
    for (int i = 1; i <= n; i++) A[i] = read();
    for (int i = 1; i <= m; i++) B[i] = read();
    initAcapB();
    if (!initNxt(n, A, a, nxta) || !initNxt(m, B, b, nxtb)) {
        printf("-1\n");
        return 0;
    }
    initTree(n, nxta, sona, ida);
    initTree(m, nxtb, sonb, idb);
    st0 = new segTree();
    st1 = new segTree();
    st0->init(n), st1->init(n);
    g[1] = 1;
    for (int x = 1; x < n; x = nxta[x]) g[1]++;
    for (int x = 1; x < m; x = nxtb[x]) g[1]++;
    int gmin = g[1];
    st0->modify(ida[xa[1]], idb[xb[1]]);
    for (int i = 2; i <= k; i++) {
        if (st0->rangeMax(ida[xa[i]], n) > idb[xb[i]])
            g[i] = --gmin, swap(st0, st1), st0->clear(), st0->modify(ida[xa[i]], idb[xb[i]]);
        else if (st0->rangeMax(1, n) > idb[xb[i]] ||
                 st0->rangeMax(ida[xa[i]], n) != -INF ||
                 st1->rangeMax(ida[xa[i]], n) > idb[xb[i]])
            g[i] = gmin, st0->modify(ida[xa[i]], idb[xb[i]]);
        else g[i] = gmin + 1, st1->modify(ida[xa[i]], idb[xb[i]]);
    }
    printf("%d\n", g[k]);
    delete st0, st1;
    return 0;
}
```
