我们考虑记录每行每列的上一次修改的颜色和时间戳，容易发现一个矩形全部是红色当且仅当：

- 这个矩形对应的 $x,y$ 轴区间的上一次修改的颜色都是红色；
- 或者有一个区间都是红色，另一个区间存在白色，且第二个区间修改白色的最晚时间 小于 第一个区间修改红色的最早时间。

所以我们建四颗权值树状数组，分别维护每行和每列 全是红色的区间的最早修改时间 和 存在白色区间的最晚修改时间。对每个区间暴力修改，计算一个区间时先退去原贡献再加上新贡献即可。

代码参考了 @ty_mxzhn 的实现。

```cpp
#include <bits/stdc++.h>
#define int long long

using namespace std;

const int N = 5e5 + 10;

int n,k,a[N],ta[N],b[N],tb[N],ans,A,B;

struct BIT{
    int t[N];
    int query(int x){int ans = 0;for(;x;x -= x & (-x)) ans += t[x];return ans;}
    void add(int x,int y){for(;x <= n + 1;x += x & (-x)) t[x] += y;}
}t1,t2,t3,t4;

void check(int w,int y,int x,int c){
    if(y){
        int mxb = -1,mnr = 1e18;
        for(int i = x;i <= x + k - 1;i ++){
            if(a[i] == 0) mxb = max(mxb,ta[i]);
            else mnr = min(mnr,ta[i]);
        }
        if(mxb == -1){
            A += c;
            t2.add(mnr,c);
            ans += t3.query(mnr - 1) * c;
        }else{
            t1.add(mxb,c);
            ans += c * (t4.query(n) - t4.query(mxb));
        }
    }else{
        int mxb = -1,mnr = 1e18;
        for(int i = x;i <= x + k - 1;i ++){
            if(b[i] == 0) mxb = max(mxb,tb[i]);
            else mnr = min(mnr,tb[i]);
        }
        if(mxb == -1){
            B += c;
            t4.add(mnr,c);
            ans += t1.query(mnr - 1) * c;
        }else{
            t3.add(mxb,c);
            ans += c * (t2.query(n) - t2.query(mxb));
        }
    }
}

signed main(){
    ios::sync_with_stdio(0);cin.tie(0);
    cin >> n >> k;
    for(int i = 1;i <= n;i ++) a[i] = b[i] = ta[i] = tb[i] = 1;
    for(int i = 1;i <= n - k + 1;i ++) check(1,1,i,1),check(1,0,i,1);
    for(int t = 2;t <= n + 1;t ++){
        int w,y,x;cin >> w >> y >> x;
        for(int i = max(1ll,x - k + 1);i <= min(x,n - k + 1);i ++) check(w,y,i,-1);
        if(y == 1) a[x] = w,ta[x] = t;
        else b[x] = w,tb[x] = t;
        for(int i = max(1ll,x - k + 1);i <= min(x,n - k + 1);i ++) check(w,y,i,1);
        cout << ans + A * B << '\n';
    }
    

    return 0;
}
```
