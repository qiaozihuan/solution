由于 subway 导致赛季爆炸的选手写的题解。

~~这题其实不算难得离谱。~~

### 题意

这个挺好理解的吧，大概就是大鱼吃小鱼，吃不过就往回走。

### 我会枚举！

性质 A 中 $r_j$ 很小，考虑直接模拟勇者的移动和战斗过程，可以得到一个 $O(N+1000Q)$ 的做法，通过性质 A 的测试点。

对于魔物数量很少的数据，可以直接模拟勇者每次遇到魔物的过程。如果勇者被两侧尚未击败的魔物夹住，并且两只都打不过，那么之后攻击力不会再变化，直接结束模拟。

每次打赢都会消灭一只魔物，因此单次询问的模拟次数是 $O(n)$。

性质 B 中 $a_i\le 30$，不断模拟直到攻击力达到 $30$ 为止。此后勇者可以击败所有剩余魔物，不会再次转向。二分找到剩余时间内能够到达的位置，再用前缀和计算答案即可。

性质 C 中，出发点在所有魔物的左边。勇者只要打输一次，就会一直向左走。因此可以二分最远能击败的魔物，使用 ST 表维护区间信息，判断这一段魔物是否都能被击败。复杂度为 $O(n\log n+q\log n)$。

性质 D 中，可以考虑离线处理，~~主要是我不会。~~

假设每个测试点均为 $4$ 分，性质 A、B、C 对应的测试点加起来共有 $48$ 分。然后我们考虑再捞一点。

### 转化视角

惊人的发现：魔物数量很少时的模拟做法，可以直接套用在测试点 $7\sim9$ 上，又有 $12$ 分了。

### 正解

观察发现，勇者打败一只魔物 $p$ 后，下一次让他失败的魔物 $b$，必须满足

$$
a_b>2a_p。
$$

因为勇者本身能够打败魔物 $p$，所以在击败 $p$ 后，他的攻击力至少为

$$
a_p+a_p=2a_p。
$$

此后勇者的攻击力不会下降，因此攻击力不超过 $2a_p$ 的魔物都可以被击败。

考虑利用这个性质优化模拟过程。

对于每只魔物 $p$，预处理：

- $l_p$：$p$ 左侧第一只攻击力大于 $2a_p$ 的魔物；
- $r_p$：$p$ 右侧第一只攻击力大于 $2a_p$ 的魔物。

这两个位置可以用 ST 表维护区间最大值，再二分求出。

定义当前的点为**关键点** $p$。假设勇者向右移动，那么在遇到 $r_p$ 之前，所有尚未被击败的魔物都可以直接击败。我们可以用前缀和计算这一段魔物提供的攻击力，再判断能否击败 $r_p$。

- 如果能够击败 $r_p$，就将关键点更新为 $r_p$。
- 如果无法击败 $r_p$，就转向，接着向左处理。

向左移动时同理。如果两侧剩余的第一只魔物都打不过，那么勇者会被困在中间，答案不再变化。

模拟时还要判断剩余时间是否足够到达下一只需要判断的魔物。若时间不足，就二分找到勇者最终能够到达的位置，用前缀和计算沿途击败的魔物。注意，恰好在挑战结束时到达魔物，也要完成战斗。

### 复杂度分析

设 $A=\max a_i$。

每次更新关键点时，新的关键点的攻击力都大于原来的两倍，因此关键点最多更新 $O(\log A)$ 次。相邻两次更新之间只需要进行常数次处理。

预处理时间复杂度为 $O(n\log n)$，单次询问时间复杂度为 $O(\log n+\log A)$。

空间复杂度为 $O(n\log n)$。

### 代码

:::info[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
using ll = long long;
const int N = 5e5 + 20;
int c,T;
int a[N],pos[N];
int dp[N][20];
int LOG[N];
int l[N],r[N];
ll s[N];
int query(int l,int r){
    int k = LOG[r - l + 1];
    return max(dp[l][k],dp[r - (1 << k) + 1][k]);
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cin >> c >> T;
    LOG[0] = -1;
    for(int i = 1;i < N;i++){
        LOG[i] = LOG[i >> 1] + 1;
    }
    while(T--){
        int n,q;
        cin >> n >> q;
        s[0] = 0;
        for(int i = 1;i <= n;i++){
            cin >> a[i];
            dp[i][0] = a[i];
            s[i] = s[i - 1] + a[i];
        }
        for(int i = 1;i <= n;i++){
            cin >> pos[i];
        }
        for(int j = 1;j <= LOG[n];j++){
            for(int i = 1;i + (1 << j) - 1 <= n;i++){
                dp[i][j] = max(dp[i][j - 1],
                              dp[i + (1 << (j - 1))][j - 1]);
            }
        }
        for(int i = 1;i <= n;i++){
            ll go = 2LL * a[i];
            int li = 1,ri = i - 1;
            l[i] = 0;
            while(li <= ri){
                int mid = (li + ri) >> 1;
                if(query(mid,i - 1) > go){
                    l[i] = mid;
                    li = mid + 1;
                }
                else{
                    ri = mid - 1;
                }
            }
            li = i + 1,ri = n;
            r[i] = n + 1;
            while(li <= ri){
                int mid = (li + ri) >> 1;
                if(query(i + 1,mid) > go){
                    r[i] = mid;
                    ri = mid - 1;
                }
                else{
                    li = mid + 1;
                }
            }
        }
        while(q--){
            ll power,p,ti;
            cin >> power >> p >> ti;
            int ri = upper_bound(pos + 1,pos + n + 1,p) - pos - 1;
            int li = ri + 1,k = 0,d = 1;
            while(true){
                int j;
                if(d == 1) j = k ? r[k] : ri + 1;
                else j = k ? l[k] : li - 1;

                if(j == 0 || j == n + 1 || abs(pos[j] - p) > ti){
                    ll go = p + d * ti;
                    if(d == 1){
                        int id = upper_bound(pos + 1,pos + n + 1,go)
                                 - pos - 1;
                        power += s[max(id,ri)] - s[ri];
                    }
                    else{
                        int id = lower_bound(pos + 1,pos + n + 1,go)
                                 - pos;
                        power += s[li - 1] - s[min(id,li) - 1];
                    }
                    break;
                }

                if(d == 1){
                    power += s[j - 1] - s[ri];
                    ri = j - 1;
                }
                else{
                    power += s[li - 1] - s[j];
                    li = j + 1;
                }

                ti -= abs(pos[j] - p);
                p = pos[j];
                if(power >= a[j]){
                    power += a[j];
                    k = j;
                    if(d == 1) ri = j;
                    else li = j;
                }
                else{
                    d = -d;
                    int id = d == 1 ? ri + 1 : li - 1;
                    if(id == 0 || id == n + 1 || power < a[id]) break;
                }
            }
            cout << power << ' ';
        }
        cout << '\n';
    }
    return 0;
}
```
:::
代码写得很快我是没有想到的，~~但是我调了一万年输出格式~~。

本文使用生成式 AI 辅助调整语言和排版。
