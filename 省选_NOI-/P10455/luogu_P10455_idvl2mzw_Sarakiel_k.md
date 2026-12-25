## P0455 Genius ACM
### solution
**关键词：贪心，倍增，二路合并（归并）**

题意：简单来说就是，对于一个区间 S，算出区间内最大的 SPD，保证符合要求 $SPD <= k$。从头开始取连续数个这样的区间 S 使得每一段区间都符合要求的情况下取尽量少的数量直至序列结尾。

从头开始，我们让每一个区间都尽量长就好了，这样能分尽量少的段。对于一个区间 S，我们如何获取他的最大 SPD 呢？想法是头尾配对，这样差值最大。来证明一下：

若 $0 < a < b < c < d$，有两种可能最大的结果，$a -c , b - d$ 和 $a - d, b - c$。做一个减法：

$(a - c)^2 + (b - d)^2 - (a - d)^2 - (b - c )^2 = a^2 + c^2 - 2ac + b^2 + d^2 - 2bd - a^2 - d^2 + 2ad - b^2 - c^2 + 2bc = 2bc + 2ad - 2bd - 2ac = 2b(c-d)+2a(d-c) = 2(c-d)(b-a)$，显然，由于 $c - d < 0$，所以后者更大。

好的那么问题就变成了，对于讨论到的左端点 $L$ 我们不断扩大他的右端点，并计算目前 $[L, R]$ 区间内的最大 SPD ，直到区间最大 SPD 超出 $k$ 为止（因为这个 SPD 显然是单调的，因为方差是非负数，数越多 SPD 会越大）。哎，提到这个单调的解空间，那我问你，我们是不是要用二分？哦不，但是让我们仔细想一下，如果这个 SPD 上限非常小，我们每次都让 $R$ 从全局一点点减少，那岂不是浪费时间？在最坏的情况下，要二分 $n$ 次，二分都有最多 $O(\log n)$ 的复杂度，而且每次计算 SPD 的值还要排序，那复杂度将爆炸为 $O(n^2\log^2n)$。这个复杂度显然有些高了。那么我们可以考虑选择和选择的区间本身长度更相关的**倍增**。

对于倍增，我们每一次检验一个区间的 SPD 值，都需要排序再配对，排序复杂度为 $O(n\log n)$。这样总复杂度相比二分降低为 $O(n\log^2n)$。实际上，我们每次排序求 SPD 时，不用把整个区间都重新排序的，已经倍增确定下来的部分已经排过序，也就是说，我们可以通过类似归并排序的方式，先将新区间排序，再将新区间与本身就有序的老区间合并看看是否合规，若合规，将新区间变成“新的”老区间；否则，再“倍减”地试别的新区间。这样可以将排序的复杂度降低，进一步使总体复杂度降低到 $O(n\log n)$。

最后附上一个点警示后人（汗）：不开 long long 会见祖宗。

好的！完结撒花！我把代码做了比较详细的注释，希望各位看的开心～不介意点个赞再走吧～


附上AC代码
```cpp
#include <algorithm>
#include <iostream>
using namespace std;

typedef long long ll;
const int N = 5e5 + 5;
int n, m, ans, group;
ll t, a[N], b[N], temp[N]; //t和SGD不开longlong会见祖宗。

bool check(int l, int r, int newr){ //检查函数，检查将r延伸至r+row（newr）是否符合要求
    for (int i = r + 1; i <= newr; i++) b[i] = a[i]; //复制一份出来
    sort (b + r + 1, b + newr + 1); //将无序区间排序
    
    for (int i = l, j = r + 1, k = l; k <= newr; k++){ //归并排序，合并两半有序区间
        if(i <= r && b[i] <= b[j] || j > newr) temp[k] = b[i++];
        else temp[k]= b[j++]; 
    }

    int num = min(m, (newr - l + 1) / 2); //num是选取的组数，这里取可以取到的最大组。即m和区间长度的小者
    ll SGD = 0; //记得开longlong
    for (int i = l, j = newr, k = 1; k <= num; k++){
        SGD += 1ll * (temp[i] - temp[j]) * (temp[i] - temp[j]);
        i ++, j --; //两头取
    }
    if (SGD <= t){ //若符合要求，则将临时序列temp复制回副本序列b。
        for (int i = l; i <= newr; i++)
            b[i] = temp[i];
        return 1; //return true
    }
    else return 0;
}

void solve(){
    ans = 0; //记得初始化
    int l = 1, r = 0, p = 1; //初始化l为1，r为0。原因有二：1.r若不为0，则在l=r=1时无法将序列第一个a[1]正确加入序列  2.倍增一般初始化是将sum初始化为0，再倍增叠加。
    while(r < n){
        p = 1; //p（意为power，2的p次方）
        r = l - 1; //r为一段序列中0号位置
        while(p > 0){ //p = 0时结束循环
            if(r + p <= n && check(l, r, r + p)) r += p, p *= 2; //若可以加则倍增的向前延伸
            else p /= 2; //若不可以，则“减缓脚步”，逐渐逼近解
        }
        ans ++; //ans统计分段数
        l = r + 1;
    }
    cout << ans << endl;
}

int main(){
    cin >> group;
    while(group--){
        cin >> n >> m >> t;
        for (int i = 1; i <= n; i++) cin >> a[i]; //输入
        solve();
    }

    return 0;
}
```
