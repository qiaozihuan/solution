## P14961 「KWOI R1」XOR and Increasing题解
~~第一次div2过T4~~

考虑对 $a$ 数组做差分数组 $d$。
$$a_i = \sum_{k = 1}^{i} d_k$$

考虑某个位置上的数 $a_{i - 1} = \sum_{k = 1}^{i - 1}$，$i > 1$，我们写出 ta 后面的两个数：$$k, k \oplus d_i, k \oplus d_{i + 1}$$，考虑对 $k \oplus d_i$ 进行操作，$k \oplus d_i = k \oplus k \oplus d_{i + 1} = d_{i + 1}$，此时我们还需要改变差分数组 $d_i$ 与 $d_{i + 1}$。
$$d_i = d_{i + 1} \oplus k$$
$$d_{i + 1} = k \oplus d_i \oplus k = d_i$$
这不就是交换 $d_i$ 与 $d_{i + 1}$ 的位置吗？于是先打上代码再说
```cpp
#include <bits/stdc++.h>
#define int long long
#define ios ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
using namespace std;
const int N = 5e5 + 5;
int t, n, a[N], d[N];
signed main(){
	ios;
	cin >> t;
	while(t --){
		cin >> n;
		for(int i = 1;i <= n;i ++)cin >> a[i];
		for(int i = 1;i <= n;i ++)d[i] = a[i] ^ a[i - 1];
        // 可以随意打乱 d 的顺序（除了d[1]），最后做前缀和数组得到 b，判断能否使 b 单调不减
	}
	return 0;
}
```
当 $d_i = 0$ 时可以使 $a_i = a_{i - 1}$，单独讨论一下。

用一个变量 $cur$ 记录当前 $a_i$ 的值，由于异或的特性，要使 $a_{i + 1} > a_i$ 需要 $d_{i + 1}$ 的二进制最高位的 $1$ 比 $cur$ 的二进制最高位的 $1$ 的位置要“高”（“高”意为 $1$ 所在的二进制表示下代表的数更大）。

贪心，优先使用最小满足要求的数，会超时咋办，用 $STL$ 的 $multiset$ 优化一下可以得到：
```cpp
#include <bits/stdc++.h>
#define int long long
#define ios ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
using namespace std;
const int N = 5e5 + 5;
int t, n, a[N], d[N];
int highbit(int x){
    if(x == 0)return 0;
    return 1LL << (63 - __builtin_clzll(x));
}

signed main(){
    ios;
    cin >> t;
    while(t --){
        cin >> n;
        for(int i = 1;i <= n;i ++) cin >> a[i];
        for(int i = 1;i <= n;i ++) d[i] = a[i] ^ a[i - 1];
        multiset<int> ms;
        for(int i = 2;i <= n;i ++)ms.insert(d[i]);
        int cur = d[1];
        bool ok = true;
        while(!ms.empty()){
            bool found = false;
            for(auto it = ms.begin();it != ms.end();++ it){
                int val = *it;
                if(val == 0){// 0满足，先用0
                    ms.erase(it);
                    found = true;
                    break;
                }
                int hb = highbit(val);
                if((cur & hb) == 0){//判断cur的最高位有没有达到hb的最高
                    cur ^= val;
                    ms.erase(it);
                    found = true;
                    break;
                }
            }
            if(!found){//全部不可用，输出NO
                ok = false;
                break;
            }
        }
        cout << (ok ? "YES" : "NO") << "\n";
    }
    return 0;
}
```
交上去发现还是被卡到 $O(n^2)$ 了，其实可以用数组记录所有数字的最高位，下标为最高位位置，这样最坏 $O(n \log n)$。
```
#include <bits/stdc++.h>
#define int long long
#define ios ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
using namespace std;
const int N = 5e5 + 5;
int T, n, a[N], d[N];
signed main(){
	ios;
	cin >> T;
	while(T --){
		cin >> n;
		for(int i = 1;i <= n;i ++)cin >> a[i];
		for(int i = 1;i <= n;i ++)d[i] = a[i] ^ a[i - 1];
		vector<int> v[65];
        int cntz = 0;
		for(int i = 2;i <= n;i ++){
            if(d[i] == 0){
                ++ cntz;
            }else{
                v[63 - __builtin_clzll(d[i])].push_back(d[i]);
            }
        }
        int cur = d[1], ok = 1;
        for(int step = 2;step <= n - cntz;step ++){//先用完所有0是可以的
        	bool fl = 0;
        	for(int w = 0;w < 64;w ++){
                if((cur & (1LL << w)) == 0 && !v[w].empty()){
                    int val = v[w].back();
                    v[w].pop_back();
                    cur ^= val;
                    fl = 1;
                    break;
                }
            }
            if(fl == 0){
                ok = 0;
                break;
            }
        }
        cout << (ok ? "YES" : "NO") << "\n";
	}
	return 0;
}
```
~~第一次赛上切紫~~
