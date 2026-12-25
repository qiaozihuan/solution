我们充分发扬人类智慧。

根据打表发现，答案要么左端点很小，要么右端点很大。

所以我们预处理出左边枚举每个数前 30 次出现的位置和其余位置的区间，和每个数后 30 次出现的位置和其余位置的区间，求出所有满足条件的取最大值即可。

这样的速度快到飞起，在 $n=10^6$ 时也能在 310ms 内卡过。

代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
int n, sa[1000005], sb[1000005], sc[1000005];
string s;
vector<int> a, b, c, l, r;
int main(){
    cin >> n >> s;
    s = " " + s;
    for(int i = 1; i <= n; i++){
        sa[i] = sa[i - 1] + (s[i] == 'B');
        sb[i] = sb[i - 1] + (s[i] == 'C');
        sc[i] = sc[i - 1] + (s[i] == 'S');
    }
    for(int i = n; i >= 1; i--){
        if(s[i] == 'B'){
            if(a.size() > 30) continue;
            a.push_back(i);
            r.push_back(i);
        }
        if(s[i] == 'C'){
            if(b.size() > 30) continue;
            b.push_back(i);
            r.push_back(i);
        }
        if(s[i] == 'S'){
            if(c.size() > 30) continue;
            c.push_back(i);
            r.push_back(i);
        }
    }
    a.clear();
    b.clear();
    c.clear();
    for(int i = 1; i <= n; i++){
        if(s[i] == 'B'){
            if(a.size() > 30) continue;
            a.push_back(i);
            l.push_back(i);
        }
        if(s[i] == 'C'){
            if(b.size() > 30) continue;
            b.push_back(i);
            l.push_back(i);
        }
        if(s[i] == 'S'){
            if(c.size() > 30) continue;
            c.push_back(i);
            l.push_back(i);
        }
    }
    int maxn = 0;
    for(auto i : l){
        for(int j = i; j <= n; j++){
            if(sa[j] - sa[i - 1] == sb[j] - sb[i - 1]) continue;
            if(sa[j] - sa[i - 1] == sc[j] - sc[i - 1]) continue;
            if(sb[j] - sb[i - 1] == sc[j] - sc[i - 1]) continue;
            maxn = max(maxn, j - i + 1);
        }
    }
    for(auto j : r){
        for(int i = 1; i <= j; i++){
            if(sa[j] - sa[i - 1] == sb[j] - sb[i - 1]) continue;
            if(sa[j] - sa[i - 1] == sc[j] - sc[i - 1]) continue;
            if(sb[j] - sb[i - 1] == sc[j] - sc[i - 1]) continue;
            maxn = max(maxn, j - i + 1);
        }
    }
    if(maxn == 0) cout << "NIE";
    else cout << maxn;
    return 0;
}
```
