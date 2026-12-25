出题人来啦！

### Sub3（$N=40,W=10^9,K=30$）

$K = 30 \approx \log_2(10^9)$，并且 $N = 40$ 相对较小，想办法每一次按照 $>$ 或者 $<$ 的比较结果确定信息。

先构造 $a = [1, 2, 2^2, 2^3, \dots, 2^{29}]$。注意到对 $i = 1, 2, \dots$ 有 $\sum_{j=0}^{i-1} 2^j = 2^i - 1$。 

假如按照 $S_1 = \{0, 1, \dots, i-1\}, S_2 = \{i\}$ 的格式询问： 

- $S_1 < S_2$：$d$ 在 $i$ 右侧；
- $S_1 \ge S_2$：$d$ 在 $i$ 左侧。

![](https://cdn.luogu.com.cn/upload/image_hosting/eukfona1.png)

这一步可以在 $30 - \lfloor \log_2 d \rfloor$ 次询问内确定 $d$ 的位置。 

接下来已知最高位，对于最高位下的每一位，首先尝试将其从 $S_1$ 中移除后进行比较， 若结果为 $<$ 则说明对应位为 $1$，否则为 $0$。

这一步可以在 $\lfloor \log_2 d \rfloor$ 次询问内确定 $d$ 的值，总次数恰好为 $30$。

### Sub2（$N=W=3,K=1$）

只有一次比较机会，所以需要把 $<$、$=$、$>$ 三种结果分别对应三个可能的取值 $1, 2, 3$。 

构造 $c = [1, 2, 3]$，那么 $d$ 在不同取值下 $a$ 分别会是：

- $d = 1$：$a = [1, 1, 2, 3]$；
- $d = 2$：$a = [1, 2, 2, 3]$；
- $d = 3$：$a = [1, 2, 3, 3]$。 

注意到询问 $S_1 = \{0, 3\}$，$S_2 = \{1, 2\}$ 可以区分上面三种情况。

### Sub4（$N=3000,W=2000,K=7$）

由于 $K = 7 \approx \log_3(2000)$，在 $<$ 与 $>$ 的基础上我们还需要想办法利用 $=$ 的结果。

构造 $c = [1, 2, 3, \dots, 3^7]$。从 sub2 的思路延伸：首尾配对！ 

以较小的数据规模 $(1\sim 9)$ 为例，询问 $S_1 = \{9, 0, 8, 1\}$，$S_2 = \{7, 2, 6, 3\}$，$d$ 的位置会影响首尾配对后的总和：

- $1 \le d \le 3$：$[\color{purple}1, \color{purple}2, \color{#FFAA00}2, \color{#FFAA00}3,\color{black} 4, \color{black}5, \color{#FFAA00}6, \color{#FFAA00}7, \color{purple}8, \color{purple}9]$；$\color{purple}20\color{black}\ge \color{#FFAA00}18$
- $4 \le d \le 6$：$[\color{purple}1, \color{purple}2, \color{#FFAA00}3, \color{#FFAA00}4, \color{black}5, 6, \color{#FFAA00}6, \color{#FFAA00}7, \color{purple}8, \color{purple}9]$；$\color{purple}20\color{black}= \color{#FFAA00}20$
- $7 \le d \le 9$：$[\color{purple}1, \color{purple}2, \color{#FFAA00}3, \color{#FFAA00}4, \color{black}5, 6, \color{#FFAA00}7, \color{#FFAA00}8, \color{purple}8, \color{purple}9]$；$\color{purple}20\color{black}\le \color{#FFAA00}22$

对于较大的数据规模，设 $d$ 的取值范围为 $l\sim r$，则仿照上面首尾配对的形式往两个集合分别塞入 $\dfrac{r-l+4}{6}$ 对下标即可。

每次询问后 $d$ 的可能取值个数减少至原本的 $\dfrac{1}{3}$，因此 $7$ 次内可确定 $d$ 的值。

### Code

```c++
//#include "cake.h"
#include <set>
using namespace std;

int compare_tastiness(vector<int> S1, vector<int> S2);

namespace Binary {
    vector<int> bake_cakes(int N, int W, int K) {
        const int m = 30;
        vector<int> cakes(30);
        for (int i = 0; i < m; i++) {
            cakes[i] = 1 << i;
        }
        return cakes;
    }
    int find_tastiness(int m, int W, int K) {
        int ans = 0;
        int received_less = 0;
        std::set<int> confirmed_bits;
        for(int i = 29; i >= 0; i--) {
            vector<int> S1, S2;
            if(received_less) {
                S2.push_back(received_less + 1);
                for(int j = 0; j < i; j++){
                    S1.push_back(j);
                }
                for(auto bit : confirmed_bits) {
                    S1.push_back(bit);
                }
                int result = compare_tastiness(S1, S2);
                if(result == -1) {
                    confirmed_bits.insert(i);
                    ans |= (1 << i);
                }
            } else {
                if(i == 0) {
                    break;
                }
                for(int j = 0; j < i; j++) {
                    S1.push_back(j);
                }
                S2.push_back(i);
                int result = compare_tastiness(S1, S2);
                if(result == -1) {
                    received_less = i;
                    confirmed_bits.insert(i);
                    ans |= (1 << i);
                }
            }
        }
        if(!ans) ans = 1;
        return ans;
    }
}

namespace Ternary {
    vector<int> bake_cakes(int N, int W, int K) {
        if (N == 3){
            return {1, 2, 3};
        }
        if (N == 9) {
            return {1, 2, 3, 4, 5, 6, 7, 8, 9};
        }
        else {
            vector<int> cakes;
            int limit = (W == 100 ? 243 : 2187);
            for(int i = 1; i <= limit; i++) {
                cakes.push_back(i);
            }
            return cakes;
        }
    }
    int find_tastiness(int m, int W, int K) {
        int l = 1, r = m;
        while(r - l > 2) {
            int mid1 = l + (r - l + 1) / 3;
            int mid2 = r - (r - l + 1) / 3;
            int count = ((r - l + 1) / 3 + 1) / 2;
            vector<int> S1, S2;
            for(int i = 1;i <= count; i++) {
                S1.push_back(l + i - 2);
                S1.push_back(r - i + 1);
                S2.push_back(l + i + count - 2);
                S2.push_back(r - i - count + 1);
            }
            int result = compare_tastiness(S1, S2);
            if(result == 1) {
                r = mid1 - 1;
            } else if(result == -1) {
                l = mid2 + 1;
            } else {
                l = mid1;
                r = mid2;
            }
        }
        int result = compare_tastiness({l - 1, r}, {l, r - 1});
        if(result == 1) {
            return l;
        } else if(result == -1) {
            return r;
        } else {
            return l + 1;
        }
    }
}

namespace Stress {
    vector<int> bake_cakes(int N, int W, int K) {
        vector<int> cakes;
        for(int i = 1; i <= N; i++) {
            cakes.push_back(W);
        }
        return cakes;
    }
    int find_tastiness(int m, int W, int K) {
        for(int i = 1; i <= K; i++){
            vector<int> S1, S2;
            for(int j = 0; j < m; j++){
                S1.push_back(j);
            }
            S2.push_back(m);
            int result = compare_tastiness(S1, S2);
            if(result == -1) {
                return i;
            }
        }
        return 1;
    }
}

std::vector<int> bake_cakes(int N, int W, int K) {
    if (W == 1e9) {
        return Binary::bake_cakes(N, W, K);
    }
    else if (W < 1e9){
        return Ternary::bake_cakes(N, W, K);
    }
    else {
        return Stress::bake_cakes(N, W, K);
    }
}

int find_tastiness(int m, int W, int K) {
    if (W == 1e9) {
        return Binary::find_tastiness(m, W, K);
    }
    else if (W < 1e9){
        return Ternary::find_tastiness(m, W, K);
    }
    else {
        return Stress::find_tastiness(m, W, K);
    }
}
```

### Bonus

$c_i$ 的上界 $W+200$ 以及比较松的 $N$ 限制是为了省去不必要的分类讨论特意放宽的（否则对 Sub 4 你需要单独处理长度 $=2$ 的情况，而且取值范围长度不是 $3$ 的幂次可能会比较不好写，实际上 $c_i$ 上界定死为 $W$ 虽然难写但肯定能做），我相信这样对我和对大家都更方便一点。（我是不是很良心！

下面是这道题的“签名画”（压缩后，如果你需要未压缩原图可以从网盘下载：https://pan.baidu.com/s/17UFW_YICiK0aOo2cfyyXkg?pwd=87rg 提取码: 87rg）

![](https://cdn.luogu.com.cn/upload/image_hosting/dpsxi373.png)
