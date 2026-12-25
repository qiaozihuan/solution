ad-hoc 能不能去死。

---

称一次对 $(x,y),(x+1,y),(x-1,y),(x,y+1),(x,y-1)$ 取反的操作为对 $(x,y)$ 的 $0$ 阶置换。分别对 $(x,y),(x+1,y),(x-1,y),(x,y+1),(x,y-1)$ 做 $0$ 阶置换，我们发现只有 $(x,y),(x+2,y),(x-2,y),(x,y+2),(x,y-2)$ 的值发生了翻转，称这个操作为对 $(x,y)$ 的 $1$ 阶置换。我们发现，$k$ 阶置换可以只对 $(x,y),(x+2^k,y),(x-2^k,y),(x,y+2^k),(x,y-2^k)$ 这 $5$ 个点做修改，并且对于长宽为 $2^n$ 的方格图，只需要对 $(x,y)$ 做一次 $n-1$ 阶置换，就可以在不影响其它点的情况下只修改这个点。

考虑先求出所有要做 $n-1$ 阶置换的点，再一步一步倒推出要做 $0$ 阶置换的点。具体地，对 $(x,y)$ 做 $k$ 阶置换等价于对 $(x,y),(x+2^{k-1},y),(x-2^{k-1},y),(x,y+2^{k-1}),(x,y-2^{k-1})$ 做 $k-1$ 阶置换。通过标记数组处理即可。

时空复杂度均为 $O(n4^n)$，可以通过滚动数组实现空间复杂度 $O(4^n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned long long
#define N (1<<11|10)
#define INF 0x3f3f3f3f
#define lowbit(x) (x&-x)
#define pii pair<int,int>
#define cpx complex<double>
#define poly vector<ll>
bool op[12][N][N],a[N][N];
int n,len,num;

// 主函数
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin >> n;len = (1<<n);num = len-1;
    for(int i = 0;i < len;++i)for(int j = 0;j < len;++j)cin >> a[i][j],op[n-1][i][j] = a[i][j];
    for(int gap = n-1;gap >= 1;--gap){int base = (1<<gap-1);
        for(int i = 0;i < len;++i){
            for(int j = 0;j < len;++j){
                if(op[gap][i][j]){
                    op[gap-1][i][j] ^= 1;
                    op[gap-1][i+base&num][j] ^= 1;
                    op[gap-1][i-base&num][j] ^= 1;
                    op[gap-1][i][j+base&num] ^= 1;
                    op[gap-1][i][j-base&num] ^= 1;
                }
            }
        }
    }
    int cnt = 0;
    for(int i = 0;i < len;++i){
        for(int j = 0;j < len;++j){
            cnt += op[0][i][j];
        }
    }
    cout << cnt << '\n';
    for(int i = 0;i < len;++i){
        for(int j = 0;j < len;++j){
            if(op[0][i][j])cout << i << ' ' << j << '\n';
        }
    }
    return 0;
}
```
