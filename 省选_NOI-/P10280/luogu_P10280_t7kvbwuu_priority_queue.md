# 思路

发现这是一个数组上换换换的一个模型。

我们考虑对其进行贪心。

如何贪心呢，直接贪感觉没什么思路，我们可以考虑一些经典情形。（实际上是借鉴了四边形不等式优化的思路）

考虑对于 $a < b < c < d$，$c, d$ 需要换到 $a, b$ 的位置，并且满足 $a-b \le k$。

::::info[强制满足 $a-b \le k$ 的原因]

如果 $a-b > k$，考虑把 $a$ 变成 $a+k$ 与原命题等同。

::::

~~我们注意到把 $a$ 换到 $c$ 的位置，$b$ 换到 $d$ 的位置一定是更优的~~

直接注意到是不可取的。

我们应该写一个程序验证一下：

```cpp
int k; // k 是题目里的 k
cin >> k;
for(int x=1;x < k;x++){ // x，y，z 分别是 b-a，c-b，d-c
    for(int y=1;y < k;y++){
        for(int z=1;z < 114514;z++){
            if(x+y > k) continue;
            if((x+y+z+k-1)/k+(y+k-1)/k < (x+y+k-1)/k+(+z+k-1)/k){
                cerr << x << " " << y << " " << z << "\n";
            }
        }
    }
}
```

$k=20$ 时这个程序没有输出，因此我们的结论大概就是对的。

知道这个结论之后读者可以自己想想接下来怎么做。

我们发现这个结论告诉我们应该选类模 $k$ 意义下最远的。（具体怎么做可以看代码）

证明用刚才的结论套一下就行了。

# 实现

我们再推一下距离公式变成 $d=\lfloor \frac{a}{k} \rfloor - \lfloor \frac{b}{k} \rfloor + \lfloor \frac{k+a \mod k-b \mod k - 1}{k} \rfloor$ 方便计算就行了。

::::success[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define fir first
#define sec second
template <class Vec_T>
using vc=vector<Vec_T>;

int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    long long n, k;
    cin >> n >> k;
    string s1, s2;
    cin >> s1 >> s2;
    vc<pair<char, long long>> vec;
    for(long long i=0;i < n;i++){
        if(s1[i] != s2[i]) vec.push_back({s1[i], i});
    }
    multiset<long long> s;
    char now_c;
    long long ans=0;
    auto get_max=[&](long long x){
        if(*s.rbegin() < x){
            return *s.begin();
        }
        else{
            return *s.lower_bound(x);
        }
    };
    for(auto xmp : vec){
        char c=xmp.fir;
        long long x=xmp.sec;
        if(s.empty()){
            now_c=c;
            s.insert(x%k);
            ans-=x/k;
        }
        else if(c == now_c){
            s.insert(x%k);
            ans-=x/k;
        }
        else{
            long long y=get_max(x%k);
            ans+=(k+x%k-y-1)/k;
            ans+=x/k;
            s.erase(s.find(y));
        }
    }
    cout << ans;
}
```
::::
