# P3666 [USACO17OPEN] COWBASIC P 题解

## 题意回顾

给定一个 COWBASIC 语言代码，请判断出这个代码的结果。

COWBASIC 语言仅包含这几类语句：

* 常数次数的循环。

* 将一个值赋值为某几个变量加上常数的和。

* 返回某个变量作为程序的结果，这个语句仅在最后一行出现。

代码长度不超过 $ 100 $ 行。

## 分析

显然是不能暴力模拟的，循环嵌套可以让暴力模拟的复杂度上天。

将每个变量编号，特殊的，将常数变量编号为 $ 101 $。对于每条非返回语句，处理成以下三种格式：

* $ a_t \leftarrow \sum_{i=1}^{101} k_ia_i $。

* 循环 $ k $ 次。

* 结束循环。

显然，第一类语句是一个线性常系数齐次递推的结构，考虑建立矩阵优化转移。可以用一个矩阵 $ A $ 代表在运行完这些语句后，$ a_j\leftarrow \sum_{i=1}^{101} A_{i,j}a_i $。而显然相邻两条依次执行的语句的矩阵相乘即为他们依次执行带来的效果矩阵，一个循环内的若干条语句的矩阵乘方即为这个循环的效果矩阵。

此时，可以用表达式求值的方法来合并这些非返回语句，即可出解。

## AC 代码

```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <map>
#include <vector>
#include <string>
using namespace std;
const int N = 105;
const int mod = 1e9 + 7;
const int B = 101;
int n;
string str[N];
struct matrix {
    int a[N][N];
} zero, one;
int typ[N];
matrix mat[N];
map<string, int> id;
int crt = 0;
long long rq[N][N];
matrix operator*(matrix p1, matrix p2) {
    matrix res;
    for(int i = 1; i <= B; i++) {
        for(int j = 1; j <= B; j++) {
            for(int k = 1; k <= B; k++) {
                rq[i][j] += (long long)p1.a[k][j] * p2.a[i][k];
            }
        }
    }
    for(int i = 1; i <= B; i++) {
        for(int j = 1; j <= B; j++) res.a[i][j] = rq[i][j] % mod, rq[i][j] = 0;
    }
    return res;
}
void out(matrix wzg) {
    for(int i = 1; i <= B; i++) {
        for(int j = 1; j <= B; j++) {
            cout << wzg.a[i][j] << " ";
        }
        cout << endl;
    }
}
matrix operator^(matrix p1, int p2) {
    matrix res = one;
    while(p2) {
        if(p2 & 1) res = res * p1;
        p1 = p1 * p1, p2 >>= 1;
    }
    return res;
}
int tran(string str) {
    int t = 0;
    for(int i = 0; i < str.size(); i++) t = t * 10 + str[i] - '0';
    return t;
}
matrix solve(int l, int r) {
    if(l > r) return one;
    matrix hzd = one;
    for(int i = l; i <= r; i++) {
        if(typ[i] == 0) hzd = hzd * mat[i];
        if(typ[i] != 0) {
            int j;
            int colo = 0;
            for(j = i; j <= r; j++) {
                if(typ[j] > 0) colo++;
                else if(typ[j] < 0) colo--;
                if(!colo) break;
            }
            hzd = hzd * (solve(i + 1, j - 1) ^ typ[i]);
            i = j;
        }
    }
    return hzd;
}
int main() {
    for(int i = 1; i <= B; i++) one.a[i][i] = 1;
    int whr = 0;
    for(int i = 1; i <= 100; i++) {
        getline(cin, str[i]);
        string now = "";
        str[i] += 'X';
        typ[i] = 0;
        vector<string> vec;
        vec.clear();
        for(int j = 0; j < str[i].size(); j++) {
            if(str[i][j] >= '0' && str[i][j] <= '9') now += str[i][j];
            else if(str[i][j] >= 'a' && str[i][j] <= 'z') now += str[i][j];
            else {
                if(now.size() > 0) vec.push_back(now), now = "";
            }
        }
        if(str[i].find("RETURN") != string::npos) {
            n = i;
            whr = id[vec[0]];
            break;
        }
        if(str[i].find("MOO") != string::npos) {
            typ[i] = tran(vec[0]);
            continue;
        }
        if(str[i].find("}") != string::npos) {
            typ[i] = -1;
            continue;
        }
        if(id.find(vec[0]) == id.end()) id[vec[0]] = ++crt;
        int gzh = id[vec[0]];
        for(int j = 1; j < vec.size(); j++) {
            if(vec[j][0] >= '0' && vec[j][0] <= '9') mat[i].a[gzh][B] = (mat[i].a[gzh][B] + tran(vec[j])) % mod;
            else {
                int cch = id[vec[j]];
                mat[i].a[gzh][cch] = (mat[i].a[gzh][cch] + 1) % mod;
            }
        }
        for(int j = 1; j <= B; j++) {
            if(j != gzh) mat[i].a[j][j] = 1;
        }
    }
    matrix ans = solve(1, n - 1);
    cout << ans.a[whr][B] << endl;
    return 0;
}
```
