# 题解

看到 $n=36$ 于是想折半搜索。考虑合法的括号序列怎么枚举？就是满足前缀和不小于 0 然后左右括号数量相等，我们按照正常的思路直接搜一半，然后注意要找重心。考虑重心的横纵坐标独立，我们要讲所有点加起来求平均值，但是点有无数个，考虑加权（面积）后找等效点即可。然后你每次枚举下一个位置的时候就算一下等效重心，并且记录一下边界以便后面拼接。考虑处理出所有的序列，然后如果两个序列的边界的高度相同说明可以拼接于是直接拼起来判断重心是否合法即可。

# 代码

```cpp
/*
 * @Author: Nekopedia 
 * @Date: 2025-06-30 16:31:21 
 * @Last Modified by: Nekopedia
 * @Last Modified time: 2025-06-30 18:29:08
 */
#include <bits/stdc++.h>
#define db double
using namespace std;
const int N = 1e5 + 5;
const db eps = 1e-9;
void fileio(const string &s){
    freopen((s + ".in").c_str(), "r", stdin);
    freopen((s + ".out").c_str(), "w", stdout);
}

inline bool eq(const db &x, const db &y){return fabs(x - y) < eps;}
struct node{db x, y, s;};
inline node cter(const node &a, const node &b){return (node){(a.x * a.s + b.x * b.s) / (a.s + b.s), (a.y * a.s + b.y * b.s) / (a.s + b.s), a.s + b.s};}
inline bool operator == (const node &a, const node &b){return eq(a.x, b.x) and eq(a.y, b.y) and eq(a.s, b.s);}
inline bool operator < (const node &a, const node &b){if(! eq(a.x, b.x))return a.x < b.x; if(! eq(a.y, b.y))return a.y < b.y; return a.s < b.s;}
inline node up(db w, db h){return cter((node){w + 2.0 / 3, h + 1.0 / 3, 0.5}, (node){w + 0.5, h / 2, h});}
inline node down(db w, db h){return cter((node){w + 1.0 / 3, h + 1.0 / 3, 0.5}, (node){w + 0.5, h / 2, h});}

int n; db aimx, aimy;
struct qay{int sta; node x;};
vector < qay > qs[40];
inline bool operator < (const qay &a, const qay &b){return a.x < b.x;}
inline bool operator == (const qay &a, const qay &b){return a.x == b.x;}

void dfs(int i, db h, int sta, node las){
    if(h < 0)return; if(i * 2 == n + 2)return qs[(int)h].push_back({sta, las}), void();
    dfs(i + 1, h + 1, sta | (1 << i), cter(las, up(i - 1, h)));
    dfs(i + 1, h - 1, sta, cter(las, down(i - 1, h - 1)));
}

const string FileName = "braket";
signed main(){
    fileio(FileName);
    cin >> n >> aimx >> aimy; dfs(1, 0, 0, {0, 0, 0});
    for(int ht = 0; ht < 19; ++ht){
        sort(qs[ht].begin(), qs[ht].end()); qs[ht].erase(unique(qs[ht].begin(), qs[ht].end()), qs[ht].end());
        for(auto i : qs[ht])for(auto j : qs[ht]){
            node k = j.x, res; k.x = n - j.x.x; res = cter(i.x, k);
            if(eq(res.x, aimx) and eq(res.y, aimy)){
                for(int p = 1; p <= (n >> 1); ++p)cout << (i.sta >> p & 1 ? '(' : ')');
                for(int p = n >> 1; p; --p)cout << (j.sta >> p & 1 ? ')' : '(');
                return 0;
            }
        }
    }
    return 0;
}
```
