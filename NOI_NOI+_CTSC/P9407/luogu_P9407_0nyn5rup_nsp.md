一句话总结：乱搞练习题。

~~自认为证明过程及其不严谨。~~

---

先把小于等于 $L = 4\times 10^7$ 的所有质数用线性筛求出来，先尝试用这些数字组出 $n$，此时如果 $n \le 4 \times 10^7$，则它的答案一定会被求出来。如果没求出来，则进入下一部分处理。

枚举 $n$ 由多少个质数组成 $t$，则组成 $n$ 的所有质数的平均值为 $\frac{n}{t}$，我们要找的质数离 $\frac{n}{t}$ 不会太远。如果 $\frac{n}{t}$ 小于 $L$，则答案很有可能在枚举 $L$ 以内的质数时候就被枚举出来了，因此让 $t$ 从 $1$ 遍历到 $\frac{n}{L}$，保险起见，$t$ 可能需要枚举到一个**更大**的值，我让 $t$ 枚举到 $\frac{n}{L}+20$。这个数字最大到 $2520$。

$1 \sim n$ 的质数数量大约是 $\frac{n}{\ln n}$ 个，换而言之，大概每 $\ln n$ 个数字会产生一个质数。对于当前枚举到的 $t$，我们要找的质数可能会出现在 $[\frac{n}{t}-t \times \ln n,\frac{n}{t}+t \times \ln n]$ 区间内，或者这个区间外面一点点的位置，所以实际的区间需要比这个区间更大。$\ln 10^{11} \approx 25.3284$，这里取 $26$，则这个区间长度最大也只能到 $26 \times 2520 \times 2+1 = 131041$，$131041 \times 2520 = 330223320$，5 秒时限哪怕再带把这个区间适当扩展一下也不会炸。用 $\le \sqrt{r}$ 的质数把当前区间的质数筛出来，然后跑双指针就行了。

如果对于所有的 $t$ 都求不出来则可以判 `NIE`，如果 WA 了就把区间开大一点。注意特判 $1$。

代码复杂度我算不清楚，反正能过，普通点 200ms 多一点，最大点也只有 1.6s。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned long long
#define N 40000010
#define INF 0x3f3f3f3f
#define lowbit(x) (x&-x)
#define pii pair<int,int>
#define cpx complex<double>
#define poly vector<ll>
int p[N],lp;bool np[N];
ll n,L = 40000000,nxt;

// 主函数
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin >> n;nxt = ceil(log(n))+15;
    if(n == 1){cout << "NIE";return 0;}
    for(int i = 2;i < N;++i){
        if(!np[i])p[++lp] = i;
        for(int j = 1;j <= lp && i*p[j] < N;++j){
            np[i*p[j]] = 1;
            if(i % p[j] == 0)break;
        }
    }
    int l = 1;ll sum = 0;
    for(int r = 1;r <= lp;++r){sum += p[r];
        while(l < r && sum > n)sum -= p[l],++l;
        if(sum == n){cout << p[l] << ' ' << p[r];return 0;}
    }
    ll mt = n/L+20;
    for(ll t = 1;t <= mt;++t){ll base = n/t,lq = max(base - t*nxt,1ll),rq = min(base + t*nxt,n),len = rq - lq + 1;
        for(int i = 1;i <= rq-lq+1;++i)np[i] = 0;
        for(int i = 1;1ll*p[i]*p[i] <= rq;++i){
            for(ll j = max((lq+p[i]-1)/p[i],2ll)*p[i];j <= rq;j += p[i])np[j-lq+1] = 1;
        }
        ll l = lq,sum = 0;
        for(ll r = lq;r <= rq;++r){if(np[r-lq+1])continue;sum += r;
            while(l < r && sum > n)sum -= (np[l-lq+1]?0ll:l),++l;
            if(sum == n){cout << l << ' ' << r;return 0;}
        }
    }
    cout << "NIE";
    return 0;
}
```

后记：选择 $L = 4 \times 10^7$ 是因为你预处理出这部分质数可以过 Subtask2。
