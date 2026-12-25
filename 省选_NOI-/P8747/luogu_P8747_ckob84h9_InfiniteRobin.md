来一个 ODT 硬维护做法。

简单模拟样例，不难发现若干操作之后，这个数组的值呈一个 V 字形，然后每一次操作，都会使一个区间分裂，或若干个区间合并。

那么考虑用 ODT 维护每一个区间的：左右端点、元素值域以及是单增还是单减。

- 对于操作 $p = 0$：
  
   - 若 $q$ 所在区间值递减，则说明其左侧所有元素都是递减，那么此时操作无影响。
   - 否则，先在 $q$ 处将原区间一分为二，然后，把当前区间左边，所有满足元素最大值小于 $a_q$ 的区间合并成一个大区间，该区间元素单调递减，元素取个并。

- 对于操作 $p = 1$：

   - 若 $q$ 所在区间值递增，和上面同理，不用处理。
   - 否则，类似地，把当前区间右边，所有满足元素最大值小于 $a_q$ 的区间合并成一个大区间，该区间元素单调递增，元素取个并。

然后做完了，边界问题有点细节。

时间复杂度 $\mathcal{O}(m \log m)$。

---

:::success[[Code](https://www.bilibili.com/video/BV1ALs465E2V)]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 2e6 + 10;

int n, q;
struct node{
    int l, r;
    mutable int x, y, ty;
    bool inline operator < (const node &x) const{
        return l < x.l;
    }
};  
set <node> odt;
auto split(int k, int op){ // [l, r] -> [l, k) [k, r]
    auto p = odt.lower_bound({k});
    if(p != odt.end() && p -> l == k){
        if(op == 0) return -- p;
        return p;
    }
    p --;
    auto [l, r, x, y, ty] = *p;
    odt.erase(p);
    int num;
    if(ty == 0) num = y - k + l;
    else num = x + k - l;
    if(op == 0){
        if(k <= r){
            if(ty == 0) odt.insert({k, r, x, num, ty});
            else odt.insert({k, r, num, y, ty});
        }
        if(ty == 0) return odt.insert({l, k - 1, num + 1, y, ty}).first;
        else        return odt.insert({l, k - 1, x, num - 1, ty}).first;
    }
    if(l <= k - 1){
        if(ty == 0) odt.insert({l, k - 1, num + 1, y, ty});
        else        odt.insert({l, k - 1, x, num - 1, ty});
    }
    if(k <= r){
        if(ty == 0) return odt.insert({k, r, x, num, ty}).first;
        else return odt.insert({k, r, num, y, ty}).first;
    }
}

int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);

    cin >>n>>q;
    odt.insert({1, n, 1, n, 1});
    int x, y;
    while(q --){
        cin >>x>>y;
        if(x == 0){
            auto p = split(y + 1, 0);
            if(p -> ty == 0) continue;
            int num = p -> y;
            int minn = p -> y;
            int l = p -> l;
            auto cur = p;
            for(; p -> y <= num; p --){
                minn = min(minn, p -> x);
                l = min(l, p -> l);
                if(p == odt.begin()) break;
            }
            if(p -> y > num) p ++; 
            odt.erase(p, next(cur));
            odt.insert({l, y, minn, num, 0});
        }   
        else{
            auto p = split(y, 1);
            if(p -> ty == 1) continue;
            int num = p -> y;
            int minn = p -> x;
            int r = p -> r;
            auto cur = p;
            for(; p -> y <= num; p ++){
                if(p == odt.end()) break;
                minn = min(minn, p -> x);
                r = max(r, p -> r);
            }
            if(p -> y > num || p == odt.end()) p --; 
            odt.erase(cur, next(p));
            odt.insert({y, r, minn, num, 1});
        }
    }
    for(auto i : odt){
        if(i.ty == 1){
            for(int j = i.x; j <= i.y; j ++) cout <<j<<" ";
        }
        else{
            for(int j = i.y; j >= i.x; j --) cout <<j<<" ";
        }
    }

    return 0;
}
```

:::

NOIP 2026 加油啊。
