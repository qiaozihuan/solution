主要说一下怎么算和牌距离。

注意到最多分出 $\left \lceil \dfrac{14}{3} \right \rceil = 5$ 组，所以我们枚举这 $5$ 组有哪些是顺子、哪些是刻子、哪个是对子，然后设 $f(a, b, c, d, e)$ 表示这 5 组最后选的牌分别为 $a, b, c, d, e$ 时的代价。这样确实可以转移，但是状态数为 $34^5$，有亿点爆炸。

但是，我们可以按照题目给的优先顺序枚举牌的种类进行 DP。这样的好处是：顺子涉及的牌在 DP 顺序中一定是相邻的。因为刻子和对子都只涉及一种牌，所以一轮转移就能处理完。

于是只需设 $f(a, b, c, d, 0/1)$ 表示当前为第 $a$ 种牌，有 $b$ 个 $\dfrac{1}{3}$ 顺子（只确定了 $1$ 张牌的顺子），$c$ 个 $\dfrac{2}{3}$ 顺子，$d$ 个顺子 + 刻子，以及当前有没有选出对子。

在处理第 $a$ 种牌时：设这种牌玩家有 $p$ 个，我们枚举用掉了 $q$ 个，于是要花费 $C = \max(0, q - p)$ 的代价补足手牌（这里只算补足的，不然会重复）。然后，这 $q$ 个牌需要先填到 $\dfrac{1}{3}$ 和 $\dfrac{2}{3}$ 顺子后面，这样我们可自由支配的牌就只有 $r = q - b - c$ 个。这些牌可以：

- 全部用于组成顺子：这样会多 $r$ 个 $\dfrac{1}{3}$ 个顺子，于是
  $$
  f(a - 1, b, c, d, e) + C \to f(a, r, b, c + d, e)
  $$
- 出一个刻子：这样会多 $r - 3$ 个 $\dfrac{1}{3}$ 个顺子，于是
  $$
  f(a - 1, b, c, d, e) + C \to f(a, r - 3, b, c + d + 1, e)
  $$
  注意是 $c + d + 1$，因为多产出了一个刻子。
- 出一个对子：这样会多 $r - 2$ 个 $\dfrac{1}{3}$ 个顺子，于是
  $$
  f(a - 1, b, c, d, 0) + C \to f(a, r - 2, b, c + d, 1)
  $$

注意：

- 一种手牌最多有 $4$ 张，所以 $p \le 4$。
- 因为最多有 $5$ 组，所以 $b + c + d \le 5$。
- 张数一定非负。~~这好像是一句废话。~~
- 即使玩家持有特殊牌，他也是能算出一个和牌距离的。因为你可以把特殊牌全部删掉换成别的牌。

:::info[`get_dist` 代码]
代码中的 `cmp` 是按题目给出的优先级比较。这样可以让能够组成顺子的种类，相邻的排列。

```cpp
int Deck::get_dist() const
{
    if (size() != 14 - 3 * cnt_op && size() != 13 - 3 * cnt_op)
        return INF;

    map<string, int, decltype(cmp)> cnts(cmp);
    for (const auto& card : all_cards | views::drop_while(is_special))
        cnts.emplace_hint(cnts.end(), card, 0);
    for (const auto& card : cards)
        ++cnts[card];

    string lst;
    vector f(size() / 3 + 1, vector(size() / 3 + 1, vector(size() / 3 + 1, array { INF, INF })));
    f[0][0][0][0] = 0;

    for (const auto& [now, cnt] : cnts) {
        bool seq = lst.size() == 2 && now.size() == 2 && lst[1] == now[1] && lst[0] == now[0] + 1;
        vector g(size() / 3 + 1, vector(size() / 3 + 1, vector(size() / 3 + 1, array { INF, INF })));

        auto relax = [&](int i, int j, int k, int l, int val) {
            if ((i + j + k) * 3 <= size())
                setmin(g[i][j][k][l], val);
        };

        for (int p = 0; p * 3 <= size() && (seq || p < 1); ++p) { // single
            for (int q = 0; (p + q) * 3 <= size() && (seq || q < 1); ++q) { // double
                for (int r = 0; (p + q + r) * 3 <= size(); ++r) { // full
                    for (int s = p + q; s <= 4; ++s) { // now
                        int cost = max(0, s - cnt), rem = s - p - q;
                        if (rem >= 2)
                            relax(rem - 2, p, q + r, 1, f[p][q][r][0] + cost);
                        if (rem >= 3) {
                            relax(rem - 3, p, q + r + 1, 0, f[p][q][r][0] + cost);
                            relax(rem - 3, p, q + r + 1, 1, f[p][q][r][1] + cost);
                        }
                        relax(rem, p, q + r, 0, f[p][q][r][0] + cost);
                        relax(rem, p, q + r, 1, f[p][q][r][1] + cost);
                    }
                }
            }
        }

        lst = now;
        f = std::move(g);
    }

    return f[0][0].back()[1];
}
```
:::

---

别的按题意模拟就可以了吧。

注意即使一个玩家自摸了，也要输出他摸牌的消息。

:::info[完整代码]
解释一下 `optional` 是什么。顾名思义，这个变量不一定要存一个值，它还可以存一个“空值”（`nullopt`，类似 `nullptr`）。我用这个是为了一边判断一个玩家吃 / 碰有没有成功，一边返回玩家用于吃 / 碰的牌。

```cpp
#include <algorithm>
#include <array>
#include <cstdlib>
#include <iostream>
#include <iterator>
#include <map>
#include <optional>
#include <ranges>
#include <string>
#include <utility>
#include <vector>

using namespace std;
using i64 = long long;

constexpr int INF = 0x3f3f3f3f;

vector<string> all_cards;

inline void setmin(int& x, int y) { x = min(x, y); }

auto cmp = [](const string& s, const string& t) {
    return ranges::find(all_cards, s) < ranges::find(all_cards, t);
};

inline bool is_seq(array<string, 3> cards)
{
    if (cards[0].size() <= 1 || cards[1].size() <= 1 || cards[2].size() <= 1 || cards[0][1] != cards[1][1] || cards[1][1] != cards[2][1] || cards[2][1] != cards[0][1])
        return false;
    ranges::sort(cards);
    return cards[0][0] + 1 == cards[1][0] && cards[1][0] + 1 == cards[2][0];
}

inline bool is_triplet(const array<string, 3>& cards) { return cards[0] == cards[1] && cards[1] == cards[2]; }
inline bool is_pair(const array<string, 2>& cards) { return cards[0] == cards[1]; }
inline bool is_special(const string& card) { return card.size() >= 4; }

struct Deck {
    int cnt_op;
    vector<string> cards;

    int size() const;
    auto insert(const string& card);
    int get_dist() const;
    int get_dist_without(const vector<string>& del);
    string play();
    optional<pair<string, string>> eat(const string& card);
    optional<pair<string, string>> touch(const string& card);
    bool can_win(const string& card);
};

inline int Deck::size() const { return cards.size(); }
inline auto Deck::insert(const string& card) { return cards.insert(ranges::lower_bound(cards, card, cmp), card); }

int Deck::get_dist() const
{
    if (size() != 14 - 3 * cnt_op && size() != 13 - 3 * cnt_op)
        return INF;

    map<string, int, decltype(cmp)> cnts(cmp);
    for (const auto& card : all_cards | views::drop_while(is_special))
        cnts.emplace_hint(cnts.end(), card, 0);
    for (const auto& card : cards)
        ++cnts[card];

    string lst;
    vector f(size() / 3 + 1, vector(size() / 3 + 1, vector(size() / 3 + 1, array { INF, INF })));
    f[0][0][0][0] = 0;

    for (const auto& [now, cnt] : cnts) {
        bool seq = lst.size() == 2 && now.size() == 2 && lst[1] == now[1] && lst[0] == now[0] + 1;
        vector g(size() / 3 + 1, vector(size() / 3 + 1, vector(size() / 3 + 1, array { INF, INF })));

        auto relax = [&](int i, int j, int k, int l, int val) {
            if ((i + j + k) * 3 <= size())
                setmin(g[i][j][k][l], val);
        };

        for (int p = 0; p * 3 <= size() && (seq || p < 1); ++p) { // single
            for (int q = 0; (p + q) * 3 <= size() && (seq || q < 1); ++q) { // double
                for (int r = 0; (p + q + r) * 3 <= size(); ++r) { // full
                    for (int s = p + q; s <= 4; ++s) { // now
                        int cost = max(0, s - cnt), rem = s - p - q;
                        if (rem >= 2)
                            relax(rem - 2, p, q + r, 1, f[p][q][r][0] + cost);
                        if (rem >= 3) {
                            relax(rem - 3, p, q + r + 1, 0, f[p][q][r][0] + cost);
                            relax(rem - 3, p, q + r + 1, 1, f[p][q][r][1] + cost);
                        }
                        relax(rem, p, q + r, 0, f[p][q][r][0] + cost);
                        relax(rem, p, q + r, 1, f[p][q][r][1] + cost);
                    }
                }
            }
        }

        lst = now;
        f = std::move(g);
    }

    return f[0][0].back()[1];
}

int Deck::get_dist_without(const vector<string>& del)
{
    vector<int> idx;
    for (const auto& card : del)
        cards.erase(cards.begin() + idx.emplace_back(ranges::find(cards, card) - cards.begin()));
    int res = get_dist();

    for (int i = del.size() - 1; i >= 0; --i)
        cards.insert(cards.begin() + idx[i], del[i]);

    return res;
}

string Deck::play()
{
    if (is_special(cards[0])) {
        auto res = std::move(cards[0]);
        cards.erase(cards.begin());
        return res;
    }

    int ans = INF, best = -1;
    for (const auto& card : all_cards) {
        int idx = ranges::find(cards, card) - cards.begin();
        if (idx == ssize(cards))
            continue;
        if (int dist = get_dist_without({ card }); dist < ans) {
            ans = dist;
            best = idx;
        }
    }

    auto res = std::move(cards[best]);
    cards.erase(cards.begin() + best);
    return res;
}

optional<pair<string, string>> Deck::eat(const string& card)
{
    int orig = get_dist(), mx = -1, best_x = -1, best_y = -1;
    for (int i = 0; i < size(); ++i) {
        for (int j = i + 1; j < size(); ++j) {
            if (!is_seq({ card, cards[i], cards[j] }))
                continue;
            ++cnt_op;
            if (get_dist_without({ cards[i], cards[j] }) < orig && mx < max({ card[0], cards[i][0], cards[j][0] }) - '0') {
                mx = max({ card[0], cards[i][0], cards[j][0] }) - '0';
                best_x = i;
                best_y = j;
            }
            --cnt_op;
        }
    }

    if (mx == -1)
        return nullopt;
    ++cnt_op;

    auto res = make_pair(cards[best_x], cards[best_y]);
    cards.erase(cards.begin() + best_x);
    cards.erase(cards.begin() + best_y - 1);
    return res;
}

optional<pair<string, string>> Deck::touch(const string& card)
{
    int orig = get_dist();
    for (int i = 0; i < size(); ++i) {
        for (int j = i + 1; j < size(); ++j) {
            if (!is_triplet({ card, cards[i], cards[j] }))
                continue;
            ++cnt_op;
            if (get_dist_without({ cards[i], cards[j] }) < orig) {
                auto res = make_pair(cards[i], cards[j]);
                cards.erase(cards.begin() + i);
                cards.erase(cards.begin() + j - 1);
                return res;
            }
            --cnt_op;
        }
    }
    return nullopt;
}

bool Deck::can_win(const string& card)
{
    auto pos = insert(card);
    bool res = get_dist() == 0;
    cards.erase(pos);
    return res;
}

vector<string> pile;
int order[] = { 0, 1, 2, 3 };
Deck player[4];

inline char name(int idx) { return 'A' + idx; }

void prepare()
{
    for (const auto& card : { "PASS", "REVERSE", "DOUBLE" })
        all_cards.push_back(card);
    for (char c : string("ZFBNWSE"))
        all_cards.push_back({ c });
    for (char c1 : string("SPM")) {
        for (char c0 = '9'; c0 > '0'; --c0)
            all_cards.push_back({ c0, c1 });
    }

    while (player[order[0]].size() < 13) {
        player[order[0]].insert(pile.back());
        cout << name(order[0]) << " IN " << pile.back() << '\n';
        pile.pop_back();
        ranges::rotate(order, order + 1);
    }
}

void step(bool draw = true)
{
    if (draw) {
        if (pile.empty()) {
            cout << "DRAW\n";
            return;
        }
        cout << name(order[0]) << " IN " << pile.back() << '\n';
        if (player[order[0]].can_win(pile.back())) {
            cout << name(order[0]) << " SELFDRAWN\n"
                 << name(order[0]) << " WIN\n";
            return;
        }
        player[order[0]].insert(pile.back());
        pile.pop_back();
    }

    auto card = player[order[0]].play();
    if (card == "PASS") {
        cout << name(order[0]) << " OUT PASS " << name(order[1]) << '\n';
        ranges::rotate(order, order + 2);
        step();
        return;
    } else if (card == "REVERSE") {
        cout << name(order[0]) << " OUT REVERSE\n";
        ranges::reverse(order);
        step();
        return;
    } else if (card == "DOUBLE") {
        cout << name(order[0]) << " OUT DOUBLE\n";
        step();
        return;
    }
    cout << name(order[0]) << " OUT " << card << '\n';

    for (int i = 1; i < 4; ++i) {
        if (player[order[i]].can_win(card)) {
            cout << name(order[i]) << " RON\n"
                 << name(order[i]) << " WIN\n";
            return;
        }
    }

    for (int i = 1; i < 4; ++i) {
        if (auto res = player[order[i]].touch(card)) {
            array<string, 3> touched { res->first, res->second, card };
            cout << name(order[i]) << " PONG " << touched[0] << ' ' << touched[1] << ' ' << touched[2] << '\n';
            ranges::rotate(order, order + i);
            step(false);
            return;
        }
    }
    if (auto res = player[order[1]].eat(card)) {
        array<string, 3> eaten { res->first, res->second, card };
        ranges::sort(eaten);
        cout << name(order[1]) << " CHOW " << eaten[0] << ' ' << eaten[1] << ' ' << eaten[2] << '\n';
        ranges::rotate(order, order + 1);
        step(false);
        return;
    }

    ranges::rotate(order, order + 1);
    step();
}

int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cout.tie(nullptr);

    pile.resize(148);
    for (auto& card : pile)
        cin >> card;
    ranges::reverse(pile);

    prepare();
    step();

    return 0;
}
```
:::
