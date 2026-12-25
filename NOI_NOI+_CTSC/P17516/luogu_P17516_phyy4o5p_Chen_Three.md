## 题意
构造一个点集，若欧几里德距离在 $[1 - 10^{-9}, 1 + 10^{-9}]$ 之间则建边，要求边数大于等于 $\left\lfloor \frac{1}{2}n\log_2 n - n \right\rfloor$。

## 题解
曾经刷视频刷到过一个升维的思想。

![原视频](bilibili:BV1eSSDBREgj)。

于是我们考虑用一种高维的思想来看待这道题。

注意到答案带 $\log$，考虑到维数的定义就与对数有关，于是联想到超立方体。

但是观察到屏幕是一个二维平面，于是还要再一次降维，即超立方体的二维投影。

举个例子，假设一开始是一个 $0$ 维的点，向上扩展一次变成两个点，一条线段形成的一维图形。第二次向左扩展变为四个点形成的一个长宽皆为 $1$ 的二维图形。第三次向右下角方向扩张变为一个长宽高皆为 $1$ 的立体图形的投影（见下图）。

![2026-09-29 18-51-00屏幕截图.png](https://cdn.luogu.com.cn/upload/image_hosting/76hb24bv.webp)

但是我们又发现了一个问题，扩展显然不能是随意的。如果我们将立方体在同一方向扩展两次，那么他们会出现重叠，如果我们将立方体反向扩展一次，那么他也会重叠。不过我们注意到 $\log_2{13}\approx12.28771238$，上取整一下也就是 $13$ 次。$13$ 是个质数，它的 $13$ 次单位根没有任何两个方向相同或相反，于是我们不妨采用单位根的方向，即 $x$ 轴（实轴）增加 $\cos \frac{2k\pi}{13}$，$y$ 轴（虚轴）增加 $\sin \frac{2k\pi}{13}$。


## 正确性分析
$k$ 维超立方体有 $2^k$ 个点，每个顶点连接 $k$ 条边，因此总边数 $\frac{1}{2}2^k\times k$ 在考虑最坏情况正好是 $n-1$ 个点只有 $k-1$ 条边，刚好满足题目的 $\left\lfloor \frac{1}{2}n\log_2 n - n \right\rfloor$ 这一限制。

由于题目限制欧几里德距离在 $[1 - 10^{-9}, 1 + 10^{-9}]$ 之间，乘 $10^{13}$ 次方后比较宽泛，于是简单取整即可。

考虑到坐标变化每次 $x,y$ 最多增加 $1$，于是坐标最大值最多为 $k$，十分优秀~~（建议加强）~~。

## 复杂度分析
一个点的位置只需将它的二进制最高位减去，简单 $O(\log n)$ 处理即可，于是时间复杂度 $O(n\log n)$。

事实上，最高位可以通过预处理 $\log$ 的方式来剪掉 $O(\log)$ 求highbit的复杂度，于是时间复杂度 $O(n)$。

## 代码

来自我的队友 MysterySJ。
```cpp
#include <bits/stdc++.h>
using namespace std;
vector <pair<long long,long long>> vec;
const double pi = 3.14159265358979323846264338;
int main(){
    int T;
    cin >> T;
    while(T--){
        vec.clear();
        int n;
        cin >> n;
        vec.push_back({0,0});
        vec.push_back({0,0});
        for(int i = 2;i <= n;i++){
            int highbit = 1, now = i, k = 1;
            while(now > highbit*2)highbit *= 2,k++;
            now -= highbit;
            vec.push_back({vec[now].first+cos(2*k*pi/13)*10000000000000,vec[now].second+sin(2*k*pi/13)*10000000000000});
        }
        for(int i = 1;i <= n;i++){
            cout << vec[i].first << " " << vec[i].second << "\n";
        }
    }
    return 0;
}
```

$O(n)$ 预处理
```cpp
#include <bits/stdc++.h>
using namespace std;
vector <pair<long long,long long>> vec;
const double pi = 3.14159265358979323846264338;
int lg[5005];
int main(){
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
    int T, n, k, now, highbit;
    cin >> T;
    lg[0] = -1;
    for(int i = 1; i <= 5000; i++) lg[i] = lg[(i - 1) >> 1] + 1;
    while(T--){
        vec.clear();
        cin >> n;
        vec.push_back({0,0});
        vec.push_back({0,0});
        for(int i = 2;i <= n;i++){
            k = lg[i], highbit = (1 << lg[i]), now = i - highbit;
            vec.push_back({vec[now].first+cos(2*k*pi/13)*10000000000000,vec[now].second+sin(2*k*pi/13)*10000000000000});
        }
        for(int i = 1;i <= n;i++) cout << vec[i].first << " " << vec[i].second << "\n";
    }
    return 0;
}
```
