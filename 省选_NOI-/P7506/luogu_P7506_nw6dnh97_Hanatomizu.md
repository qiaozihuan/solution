### 0xFF 前言

NOIP 前夕，某人为了练码力，开了这道大模拟，在近 $7$ 小时的努力下拿下本题。

截至写这篇题解为止，这份暴力代码是最优解第 $4$。

本题解语言偏口语化。

### 0x01 题意简述

有 $5$ 种基本牌 $3$ 种解牌，分别是加、减、乘、除、固定、PASS、TURN、DOUBLE。

DOUBLE 牌比较特殊，用了 DOUBLE 之后下一个人会有个 debuff，有了这个 debuff 后你要么普通牌出两轮，要么出解牌把 debuff 传给下一个人。

每张牌都是对变量 $p$ 维护，打出牌后如果 $p > 99$，那么出这张牌的人就输了。这个人作为第一个出牌的人进入下一轮。

策略：

如果无论出什么都会输，那就随便出一张，否则分类讨论。

1. 无 debuff 时：优先出基本牌，让 $p$ 最大化，多种方案的话按照乘、加、减、除、固定的顺序出。没有基本牌或者基本牌出了就死，那就按照 PASS，TURN，DOUBLE 的顺序出牌。

2. 有 debuff 时：优先考虑解牌，依次考虑 PASS，TURN，DOUBLE。否则基本牌，使得 $p$ 最小化，多种方案按照除、减、加、乘、固定的顺序选择，然后按照无 debuff 的情况再出一张。

### 0x02 思路和实现

直接模拟即可，实现细节较多。对于每张卡牌，考虑开一个结构体储存它的类型和数字大小，其中解牌没有大小。类型我这里使用 `enum` 来储存。

```cpp
enum CardType {
    PLUS,    // 0 加法牌
    MINUS,   // 1 减法牌
    MULTIPY, // 2 乘法牌
    DEVIDE,  // 3 除法牌
    SET,     // 4 固定牌
    PASS,    // 5 跳过你，转到下一个玩家。
    TURN,    // 6 跳过你，出牌顺序反转（顺时针变为逆时针，逆时针变为顺时针。在下一轮游戏开始时会重置为顺时针）。
    DOUBLE   // 7 跳过你，然后给下一名玩家施加 "DOUBLE" 效果，也即要出两张牌（先打一摸一，再打一摸一，需要保持全程总数不超过 99 才能保证不失败）
};

struct Card {
    enum CardType type; 
    int numb;
};

Card sta[maxk]; int top = 0; // 牌堆
```

接着开结构体记录每个玩家的名字和卡牌。
```cpp
struct Player {
    string name;
    vector<Card> c;
    bool doubled;
    Player(): name(""), doubled(0) { c.resize(3); }
    Player(string _s): name(_s), doubled(0) { c.resize(3); }
};
Player player[maxn];
```

然后我要读入每一个玩家的卡牌，并且记录下来。
```cpp
inline Card nameParser(string &s) {
    Card res; res.numb = -1;
    int i = 0; 
    while (isupper(s[i])) { ++i; }
    string type = s.substr(0, i);
    string sz = s.substr(i);
    if (type == "A") { res.type = PLUS; }
    else if (type == "B") { res.type = MINUS; }
    else if (type == "C") { res.type = MULTIPY; }
    else if (type == "D") { res.type = DEVIDE; }
    else if (type == "E") { res.type = SET; }
    else if (type == "PASS") { res.type = PASS; }
    else if (type == "TURN") { res.type = TURN; }
    else if (type == "DOUBLE") { res.type = DOUBLE; }
    if (sz != "") { res.numb = stoi(sz); }
    else { res.numb = -1; }
    return res;
}

...

signed main() {
    ...
    for (int i = 1; i <= n; ++i) {
        string name, c1, c2, c3; cin >> name >> c1 >> c2 >> c3;
        player[i] = Player(name);
        player[i].c[0] = nameParser(c1);
        player[i].c[1] = nameParser(c2);
        player[i].c[2] = nameParser(c3);
    }
    ...
```

再读入卡堆的卡牌。

```cpp
signed main() {
    ...
    for (int i = 1; i <= k; ++i) {
        string name; cin >> name;
        sta[i] = nameParser(name);
    }
    ...
}
```

接着就可以开始游戏了。

每一轮游戏需要记录三个变量，分别是 $p$，意思在题目里，$cur$ 表示当前玩家，$ord$ 表示顺序，初始化为 $1$。

```cpp
signed main() {
    ...
    cur = 1;
    for (int r = 1; r <= m; ++r) {
        cout << "Round " << r << ":\n";
        for (int i = 1; i <= n; ++i) { player[i].doubled = 0; }
        p = 0, ord = 1;
        start();
    }
    ...
}
```

根据题目模拟，我们先处理没有 DOUBLE 这个 debuff 的情况。

可以先开两个 `vector` 记录基本牌和解牌，然后根据每个基本牌打出的结果，记录下使 $p$ 最大的牌，然后根据题目的顺序选择。

如果没有普通牌，或者打了普通牌就死，再考虑使用解牌，如果没有解牌，直接寄掉，有解牌按照题目顺序出。

再处理有 DOUBLE 的情况，因为我写代码的周期比较长，这里的实现和没有 DOUBLE 的不太一样。

我直接根据解牌顺序找有没有符合条件的，然后用掉解牌，需要注意的是，只要用了解牌，那么下一个人一定会有 DOUBLE 的 debuff，唯一不同的是，使用 TURN 的话会改变顺序。

如果没有解牌，那就找基本牌，满足 $p$ 最小，有 $p$ 相同的就根据顺序来出。

需要判断的是如果出的是基本牌，还需要判断 $p$ 是否大于 $99$，如果大于直接判 lost。

```cpp
#define isSolve(x) ((x).type == PASS || (x).type == TURN || (x).type == DOUBLE)

// 把 Card 转化回输出的 string
inline string card2str(Card &card) {
    string res;
    if (card.type == PLUS) { res = "A"; }
    else if (card.type == MINUS) { res = "B"; }
    else if (card.type == MULTIPY) { res = "C"; }
    else if (card.type == DEVIDE) { res = "D"; }
    else if (card.type == SET) { res = "E"; }
    else if (card.type == PASS) { res = "PASS"; }
    else if (card.type == TURN) { res = "TURN"; }
    else if (card.type == DOUBLE) { res = "DOUBLE"; }
    if (!isSolve(card)) { res += to_string(card.numb); }
    return res;
}

// 算出出了这张牌后 p 的大小
inline int getValue(Card &card) {
    if (card.type == PLUS) { return p+card.numb; }
    if (card.type == MINUS) { return p-card.numb; }
    if (card.type == MULTIPY) { return p*card.numb; }
    if (card.type == DEVIDE) { return (p%card.numb == 0) ? p/card.numb : (floor(p/card.numb) - (p<0)); }
    if (card.type == SET) { return card.numb; }
}

inline int getNext() {
    int res = cur + ord;
    if (res == n+1) { res = 1; }
    if (res == 0) { res = n; }
    return res;
}

inline void start() {
    while (p <= 99) {
        Player &curp = player[cur];
        if (!curp.doubled) {
            // 优先考虑使用普通牌
            vector<pair<Card, int> > norms;
            vector<pair<Card, int> > solves;
            for (int i = 0; i < 3; ++i) { 
                isSolve(curp.c[i]) ? solves.push_back({curp.c[i], i}) : norms.push_back({curp.c[i], i});
            }

            vector< pair<Card, int> > sta2;
            int maxp = 0xc0c0c0c0;
            for (int i = 0; i < norms.size(); ++i) {
                int val = getValue(norms[i].first);
                if (val == maxp) { sta2.push_back({norms[i].first, norms[i].second}); }
                else if (val > maxp && val <= 99) { sta2.clear(); sta2.push_back({norms[i].first, norms[i].second}); maxp = val; }
            }
            // 没有普通牌 或者出牌就死
            if (maxp == 0xc0c0c0c0) {
                // 出牌就死
                if (solves.size() == 0) {
                    cout << curp.name << " lost the game.\n";
                    for (int i = 0; i < 3; ++i) { curp.c[i] = sta[++top]; }
                    return void();
                }
                // 否则出解牌
                int ci = -1;
                // PASS
                for (auto x : solves) { if (x.first.type == PASS) { ci = x.second; break; } }
                // TURN
                if (ci == -1) { for (auto x : solves) { if (x.first.type == TURN) { ci = x.second; break; } } }
                // DOUBLE
                if (ci == -1) { for (auto x : solves) { if (x.first.type == DOUBLE) { ci = x.second; break; } } }
                
                if (curp.c[ci].type == TURN) { ord = -ord; }
                if (curp.c[ci].type == DOUBLE) { player[getNext()].doubled = 1; }
                cout << curp.name << " used " << card2str(curp.c[ci]) << ",now p=" << p << ".\n";
                curp.c[ci] = sta[++top]; 
                cur = getNext();
                continue;
            }
            // 使用普通牌
            int ci = -1;
            for (auto x : norms) { if (x.first.type == MULTIPY && getValue(x.first) == maxp) { ci = x.second; break; } }
            if (ci == -1) { for (auto x : norms) { if (x.first.type == PLUS && getValue(x.first) == maxp) { ci = x.second; break; } } }
            if (ci == -1) { for (auto x : norms) { if (x.first.type == MINUS && getValue(x.first) == maxp) { ci = x.second; break; } } }
            if (ci == -1) { for (auto x : norms) { if (x.first.type == DEVIDE && getValue(x.first) == maxp) { ci = x.second; break; } } }
            if (ci == -1) { for (auto x : norms) { if (x.first.type == SET && getValue(x.first) == maxp) { ci = x.second; break; } } }
            
            p = maxp;
            cout << curp.name << " used " << card2str(curp.c[ci]) << ",now p=" << p << ".\n";

            curp.c[ci] = sta[++top];
            cur = getNext();         
        } else {
            // 优先考虑使用解牌
            Card chose;
            int ci = -1;

            for (int i = 0; i < 3; ++i) { if (curp.c[i].type == PASS) { chose = curp.c[i], ci = i; break; } }
            if (ci == -1) { for (int i = 0; i < 3; ++i) { if (curp.c[i].type == TURN) { chose = curp.c[i], ci = i; break; } } }
            if (ci == -1) { for (int i = 0; i < 3; ++i) { if (curp.c[i].type == DOUBLE) { chose = curp.c[i], ci = i; break; } } }

            if (ci != -1) {
                // 有解牌使用，用解牌
                cout << curp.name << " used " << card2str(chose) << ",now p=" << p << ".\n";
                if (chose.type == TURN) { ord = -ord; }
                curp.c[ci] = sta[++top]; // 抽一张新牌
                player[getNext()].doubled = 1;
                curp.doubled = 0;
                cur = getNext(); // 给下一个人
                continue;
            }   
            // 没解牌
            vector< pair<Card, int> > sta2;
            int minp = 0x3f3f3f3f;
            for (int i = 0; i < 3; ++i) {
                int val = getValue(curp.c[i]);
                if (val == minp) { sta2.push_back({curp.c[i], i}); }
                else if (val < minp) { sta2.clear(); sta2.push_back({curp.c[i], i}); chose = curp.c[i], ci = i, minp = val; }
            }
            if (sta2.size() > 1) {
                ci = -1;
                for (int i = 0; i < sta2.size(); ++i) { if (sta2[i].first.type == DEVIDE) { chose = sta2[i].first; ci = sta2[i].second;; } }
                if (ci == -1) { for (int i = 0; i < sta2.size(); ++i) { if (sta2[i].first.type == MINUS) { chose = sta2[i].first; ci = sta2[i].second; } } }
                if (ci == -1) { for (int i = 0; i < sta2.size(); ++i) { if (sta2[i].first.type == PLUS) { chose = sta2[i].first; ci = sta2[i].second;; } } }
                if (ci == -1) { for (int i = 0; i < sta2.size(); ++i) { if (sta2[i].first.type == MULTIPY) { chose = sta2[i].first; ci = sta2[i].second;; } } }
                if (ci == -1) { for (int i = 0; i < sta2.size(); ++i) { if (sta2[i].first.type == SET) { chose = sta2[i].first; ci = sta2[i].second;; } } }
            }
            assert(!isSolve(chose));
            p = getValue(chose);
            if (p > 99) {
                cout << curp.name << " lost the game.\n";
                for (int i = 0; i < 3; ++i) { curp.c[i] = sta[++top]; }
                return void();
            }
            cout << curp.name << " used " << card2str(chose) << ",now p=" << p << ".\n";
            curp.c[ci] = sta[++top];
            // 出完牌 double 先没了
            curp.doubled = 0;
        }
    }

}
```

需要注意的实现细节是，在处理除法时，向下取整可能会存在负数，这时候需要使用 `floor()` 或者和上面代码一样特判。

### 0x03 完整示例代码

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
template<typename T> inline void umax(T &x, T y) { (x < y) && (x = y); }
template<typename T> inline void umin(T &x, T y) { (y < x) && (x = y); }
constexpr int32_t int32_max = 0x3f3f3f3f;
constexpr int32_t int32_min = 0xc0c0c0c0;
constexpr int64_t int64_max = 0x3f3f3f3f3f3f3f3f;
constexpr int64_t int64_min = 0xc0c0c0c0c0c0c0c0;


constexpr int maxk = 3e5+5;
constexpr int maxn = 35;

int n, m, k;

enum CardType {
    PLUS,    // 0 加法牌
    MINUS,   // 1 减法牌
    MULTIPY, // 2 乘法牌
    DEVIDE,  // 3 除法牌
    SET,     // 4 固定牌
    PASS,    // 5 跳过你，转到下一个玩家。
    TURN,    // 6 跳过你，出牌顺序反转（顺时针变为逆时针，逆时针变为顺时针。在下一轮游戏开始时会重置为顺时针）。
    DOUBLE   // 7 跳过你，然后给下一名玩家施加 "DOUBLE" 效果，也即要出两张牌（先打一摸一，再打一摸一，需要保持全程总数不超过 99 才能保证不失败）
};

struct Card {
    enum CardType type; 
    int numb;
};

struct Player {
    string name;
    vector<Card> c;
    bool doubled;
    Player(): name(""), doubled(0) { c.resize(3); }
    Player(string _s): name(_s), doubled(0) { c.resize(3); }
};

Card sta[maxk]; int top = 0;
Player player[maxn];
int p, ord, cur;

inline Card nameParser(string &s) {
    Card res; res.numb = -1;
    int i = 0; 
    while (isupper(s[i])) { ++i; }
    // cerr << "Processing " << s << ":\n"; 
    string type = s.substr(0, i);
    string sz = s.substr(i);
    // cerr << "Get type: " << type << ", size: " << sz << endl;
    if (type == "A") { res.type = PLUS; }
    else if (type == "B") { res.type = MINUS; }
    else if (type == "C") { res.type = MULTIPY; }
    else if (type == "D") { res.type = DEVIDE; }
    else if (type == "E") { res.type = SET; }
    else if (type == "PASS") { res.type = PASS; }
    else if (type == "TURN") { res.type = TURN; }
    else if (type == "DOUBLE") { res.type = DOUBLE; }
    // cerr << "Transferred " << s << " to " << res.numb << ' ' << res.type << endl;
    if (sz != "") { res.numb = stoi(sz); }
    else { res.numb = -1; }
    return res;
}

#define isSolve(x) ((x).type == PASS || (x).type == TURN || (x).type == DOUBLE)


inline string card2str(Card &card) {
    string res;
    if (card.type == PLUS) { res = "A"; }
    else if (card.type == MINUS) { res = "B"; }
    else if (card.type == MULTIPY) { res = "C"; }
    else if (card.type == DEVIDE) { res = "D"; }
    else if (card.type == SET) { res = "E"; }
    else if (card.type == PASS) { res = "PASS"; }
    else if (card.type == TURN) { res = "TURN"; }
    else if (card.type == DOUBLE) { res = "DOUBLE"; }
    if (!isSolve(card)) { res += to_string(card.numb); }
    return res;
}

inline int getValue(Card &card) {
    if (card.type == PLUS) { return p+card.numb; }
    if (card.type == MINUS) { return p-card.numb; }
    if (card.type == MULTIPY) { return p*card.numb; }
    // if (card.type == DEVIDE) { return floor(1.0*p/card.numb); }
    if (card.type == DEVIDE) { return (p%card.numb == 0) ? p/card.numb : (floor(p/card.numb) - (p<0)); }
    if (card.type == SET) { return card.numb; }
    // assert(0);
}

inline int getNext() {
    int res = cur + ord;
    if (res == n+1) { res = 1; }
    if (res == 0) { res = n; }
    return res;
}

inline void start() {
    while (p <= 99) {
        Player &curp = player[cur];
        // cerr << "I am " << curp.name << " and my doubled status: " << curp.doubled << " and my cards are " << card2str(curp.c[0]) << ' ' << card2str(curp.c[1]) << ' ' << card2str(curp.c[2]) << endl; 

        // 判断下有没有被 DOUBLE
        if (!curp.doubled) {
            // 优先考虑使用普通牌
            vector<pair<Card, int> > norms;
            vector<pair<Card, int> > solves;
            for (int i = 0; i < 3; ++i) { 
                isSolve(curp.c[i]) ? solves.push_back({curp.c[i], i}) : norms.push_back({curp.c[i], i});
            }

            vector< pair<Card, int> > sta2;
            int maxp = 0xc0c0c0c0;
            for (int i = 0; i < norms.size(); ++i) {
                int val = getValue(norms[i].first);
                if (val == maxp) { sta2.push_back({norms[i].first, norms[i].second}); }
                else if (val > maxp && val <= 99) { sta2.clear(); sta2.push_back({norms[i].first, norms[i].second}); maxp = val; }
            }
            // cerr << "I'm " << curp.name << " and current p is " << p << endl;
            // 没有普通牌 或者出牌就死
            if (maxp == 0xc0c0c0c0) {
                // 出牌就死
                if (solves.size() == 0) {
                    cout << curp.name << " lost the game.\n";
                    for (int i = 0; i < 3; ++i) { curp.c[i] = sta[++top]; }
                    return void();
                }
                // 否则出解牌
                int ci = -1;
                // PASS
                for (auto x : solves) { if (x.first.type == PASS) { ci = x.second; break; } }
                // TURN
                if (ci == -1) { for (auto x : solves) { if (x.first.type == TURN) { ci = x.second; break; } } }
                // DOUBLE
                if (ci == -1) { for (auto x : solves) { if (x.first.type == DOUBLE) { ci = x.second; break; } } }
                
                if (curp.c[ci].type == TURN) { ord = -ord; }
                if (curp.c[ci].type == DOUBLE) { player[getNext()].doubled = 1; }
                cout << curp.name << " used " << card2str(curp.c[ci]) << ",now p=" << p << ".\n";
                curp.c[ci] = sta[++top]; 
                cur = getNext();
                continue;
            }
            // 使用普通牌
            // 考虑使用哪张牌
            int ci = -1;
            for (auto x : norms) { if (x.first.type == MULTIPY && getValue(x.first) == maxp) { ci = x.second; break; } }
            if (ci == -1) { for (auto x : norms) { if (x.first.type == PLUS && getValue(x.first) == maxp) { ci = x.second; break; } } }
            if (ci == -1) { for (auto x : norms) { if (x.first.type == MINUS && getValue(x.first) == maxp) { ci = x.second; break; } } }
            if (ci == -1) { for (auto x : norms) { if (x.first.type == DEVIDE && getValue(x.first) == maxp) { ci = x.second; break; } } }
            if (ci == -1) { for (auto x : norms) { if (x.first.type == SET && getValue(x.first) == maxp) { ci = x.second; break; } } }
            
            p = maxp;
            cout << curp.name << " used " << card2str(curp.c[ci]) << ",now p=" << p << ".\n";

            curp.c[ci] = sta[++top];
            cur = getNext();         
        } else {
            // 优先考虑使用解牌
            Card chose;
            int ci = -1;

            for (int i = 0; i < 3; ++i) { if (curp.c[i].type == PASS) { chose = curp.c[i], ci = i; break; } }
            if (ci == -1) { for (int i = 0; i < 3; ++i) { if (curp.c[i].type == TURN) { chose = curp.c[i], ci = i; break; } } }
            if (ci == -1) { for (int i = 0; i < 3; ++i) { if (curp.c[i].type == DOUBLE) { chose = curp.c[i], ci = i; break; } } }

            if (ci != -1) {
                // 有解牌使用，用解牌
                cout << curp.name << " used " << card2str(chose) << ",now p=" << p << ".\n";
                // 无论使用什么解牌，都是把 double 效果给下一个人
                // 只有在使用 TURN 的时候会把顺序换掉，其他没区别
                // 只需要在 TURN 的时候给顺序换掉即可
                if (chose.type == TURN) { ord = -ord; }
                curp.c[ci] = sta[++top]; // 抽一张新牌
                player[getNext()].doubled = 1;
                curp.doubled = 0;
                cur = getNext(); // 给下一个人
                continue;
            }   
            // 没解牌，受着
            // 找出所有能最小的
            // 抽取的卡牌 原本的下标
            vector< pair<Card, int> > sta2;
            int minp = 0x3f3f3f3f;
            for (int i = 0; i < 3; ++i) {
                int val = getValue(curp.c[i]);
                if (val == minp) { sta2.push_back({curp.c[i], i}); }
                else if (val < minp) { sta2.clear(); sta2.push_back({curp.c[i], i}); chose = curp.c[i], ci = i, minp = val; }
            }
            // 如果有多个，根据顺序找过去
            // cerr << sta2.size() << endl;
            // cerr << card2str(sta2[0].first) << endl;
            // cerr << "I am " << curp.name << " and my cards are " << card2str(curp.c[0]) << ' ' << card2str(curp.c[1]) << ' ' << card2str(curp.c[2]) << endl; 
            if (sta2.size() > 1) {
                ci = -1;
                for (int i = 0; i < sta2.size(); ++i) { if (sta2[i].first.type == DEVIDE) { chose = sta2[i].first; ci = sta2[i].second;; } }
                if (ci == -1) { for (int i = 0; i < sta2.size(); ++i) { if (sta2[i].first.type == MINUS) { chose = sta2[i].first; ci = sta2[i].second; } } }
                if (ci == -1) { for (int i = 0; i < sta2.size(); ++i) { if (sta2[i].first.type == PLUS) { chose = sta2[i].first; ci = sta2[i].second;; } } }
                if (ci == -1) { for (int i = 0; i < sta2.size(); ++i) { if (sta2[i].first.type == MULTIPY) { chose = sta2[i].first; ci = sta2[i].second;; } } }
                if (ci == -1) { for (int i = 0; i < sta2.size(); ++i) { if (sta2[i].first.type == SET) { chose = sta2[i].first; ci = sta2[i].second;; } } }
            }
            assert(!isSolve(chose));
            p = getValue(chose);
            if (p > 99) {
                cout << curp.name << " lost the game.\n";
                for (int i = 0; i < 3; ++i) { curp.c[i] = sta[++top]; }
                return void();
            }
            cout << curp.name << " used " << card2str(chose) << ",now p=" << p << ".\n";
            curp.c[ci] = sta[++top];
            // 出完牌 double 先没了
            curp.doubled = 0;
        }
    }

}

signed main(){
    #ifdef HANATOMIZU_LOCAL_TEST
    freopen("input.in", "r", stdin);
    #endif // HANATOMIZU_LOCAL_TEST
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);

    cin >> n >> m >> k;
    for (int i = 1; i <= n; ++i) {
        string name, c1, c2, c3; cin >> name >> c1 >> c2 >> c3;
        player[i] = Player(name);
        player[i].c[0] = nameParser(c1);
        player[i].c[1] = nameParser(c2);
        player[i].c[2] = nameParser(c3);
    }

    for (int i = 1; i <= k; ++i) {
        string name; cin >> name;
        sta[i] = nameParser(name);
    }
    cur = 1;
    for (int r = 1; r <= m; ++r) {
        cout << "Round " << r << ":\n";
        for (int i = 1; i <= n; ++i) { player[i].doubled = 0; }
        p = 0, ord = 1;
        start();
    }

    return 0;
}
```

### 0x04 后记

写这题的时候遇到了很多细节上的问题，有些是共性的，比如说除法向下取整，还有一些个性的问题（~唐氏问题~），这些调试非常复杂，我调这份代码的时候甚至开 gdb 单步大样例。所以这份代码自己完整写一遍对码力的提升应该是很大的。
