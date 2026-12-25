## 思路

首先，我们不妨把所有水的热量（$l_i \cdot t_i$）看作是可以自由流动的钱（这个比喻参照了[这篇题解](https://www.luogu.com.cn/article/jv29m8tk)）。只要总量守恒（参见注释一），任意重组都是可行的，因为我们可以先把所有水倒进一个大容器（混合所有原始水），得到一个均质混合物（温度由总热量 / 总体积给出），然后再从这个混合物中按目标体积与温度分水。

排序后（参见注释二）我们考虑使用双指针贪心配对，依次处理每一杯水。

令第 $i$ 杯水的热量为 $l_i \cdot t_i$。将初始状态和目标状态都按温度从高到低排序后，初始化一个热量差累加器 $cnt = 0$。

我们用双指针 $l_1,l_2$ 分别扫描排序后的初始杯和目标杯，每次取 $num = \min$（当前初始杯剩余体积，当前目标杯剩余体积）：

我们用 $a_{l,t}$ 表示该杯的温度，$b_{l,t}$ 表示该杯的目标温度。更新 $cnt$，使其加上 $num \cdot (a_{l,t} − b_{l,t})$。

从两个杯的剩余体积中减去 $num$，如果某杯中没有水了，指针后移。

如果在此过程中某一步 $cnt < 0$，就判定为不可能，因为这意味着出现了热量逆流（见注释三）。

最终，如果结束时 $cnt$ 为 $0$，则有解，否则无解。

## 复杂度分析

- 时间复杂度：$O(n \log n)$
- 空间复杂度：$O(n)$

```cpp
#include<iostream>
#include<algorithm>
#include<cstring>
#define ll long long
#define is ios::sync_with_stdio(false);cin.tie(nullptr);

using namespace std;

const int N = 100010;

struct stu{
    int l, t;
} a[N], b[N];

bool cmp(const stu &x, const stu &y) {
    return x.t > y.t;
}

int main(){
	is
    ll T;
    cin >> T;
    while(T --){
        int n;
        cin >> n;
        for(int i = 1; i <= n; i ++){
            int l, ai, bi;
            cin >> l >> ai >> bi;
            a[i] = {l, ai};
            b[i] = {l, bi};
        }
        sort(a + 1, a + n + 1, cmp);
        sort(b + 1, b + n + 1, cmp);
        ll cnt = 0;
        ll l1 = 1, l2 = 1;
        bool flag = true;
        while(l1 <= n && l2 <= n){
            ll num = min(a[l1].l, b[l2].l);
            cnt += 1LL * num * (a[l1].t - b[l2].t);
            if(cnt < 0){
                flag = false;
                break;
            }
            a[l1].l -= num;
            b[l2].l -= num;
            if(a[l1].l == 0)l1 ++;
            if(b[l2].l == 0)l2 ++;
        }
        if(flag && cnt == 0)cout << "TAK\n";
        else cout << "NIE\n";
    }
    return 0;
}

```

## 注释解释：

注释一（总量守恒）：
总热量守恒：初始所有水的总热量（$\sum l_i \times a_i$）必须等于目标总热量（即 $\sum l_i \times a_i$），这是必要前提。

注释二（排序后）：将水按温度从高到低排序（即温度较高的水排在前面），则热量只能从高温水流向低温水。如果你试图让原本温度低的水最终升温，它就需要从其他水中“吸取热量”，显然这在无外力作用下是不可能的，因为这违反了热力学第二定律。

注释三（热量逆流）：基于[热力学第二定律](https://baike.sogou.com/v20457.htm?ch=frombaikevr&fromTitle=%E7%83%AD%E5%8A%9B%E5%AD%A6%E7%AC%AC%E4%BA%8C%E5%AE%9A%E5%BE%8B)：热量只能自发从高温物体流向低温物体，无法逆向传递。
