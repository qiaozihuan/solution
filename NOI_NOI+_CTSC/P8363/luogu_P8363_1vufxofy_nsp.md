三阶前缀和还是很快的。

---

定义 $ans_i$ 表示时刻 $i$ 时要输出的答案，$s$ 数组是它的差分即 $s_i = ans_i - ans_{(i-1)}$。

每个矩形分别计算贡献。对于每个跨过 $x$ 轴或者 $y$ 轴的矩形，我们可以把它割成两个不跨过 $x$ 轴或者 $y$ 轴的矩形。定义一个点的 $x$ 坐标越大越靠右，$y$ 坐标越大越靠上。

用 $[(x_1,y_1),(x_2,y_2)]$ 的形式表示左下点 $(x_1,y_1)$ 右上点 $(x_2,y_2)$ 的矩形，如果 $x_1 \le 0$ 且 $x_2 > 0$ 则我们可以把这个矩形分割成 $[(x_1,y_1),(0,y_2)]$ 和 $[(1,y_1),(x_2,y_2)]$ 两个矩形。同理，如果 $y_1 \le 0$ 且 $y_2 > 0$ 我们可以把这个矩形分割成 $[(x_1,y_1),(x_2,0)]$ 和 $[(x_1,1),(x_2,y_2)]$ 两个矩形。可以确定，这两种情况至多发生其中一种。

现在考虑对于每个矩形计算贡献。我们都可以通过翻转使得一个矩形完全处在第一象限（即 $x_1,x_2,y_1,y_2$ 均不小于 $0$）且左下角的点 $x_1 \le y_1$。

画出 $y=x$ 这条线，$(x_1,y_1)$ 一定不在这条线的下方。此时要分讨 $(x_2,y_1)$ 和 $(x_2,y_2)$ 的位置，即 $x_2,y_1,y_2$ 这三个值之间的大小关系。

1. $x_2 \le y_1$ 则整个矩形都在直线 $y=x$ 上方，$s$ 数组上 $[y_1,y_2]$ 位置都加上 $(x_2-x_1+1)$ 即可。
2. $y_1 < x_2 \le y_2$ 则把 $[(x_1,y_1),(y_1-1,x_2)]$ 和 $[(x_1,x_2+1),(x_2,y_2)]$ 割出来按第一类分讨处理，$[(y_1,y_1),(x_2,x_2)]$ 单独拿出来做，此时发现 $s_{y_1}$ 上要加 $1$，$s_{y_1+1}$ 上要加 $3$，$s_{y_1+2}$ 上要加 $5$ 以此类推一直到 $s_{x_2}$，这个东西三阶前缀和可以处理。
3. $x_2 > y_2$ 其实和第二种差不多，只是把 $[(x_1,y_1),(y_1-1,y_2)]$ 和 $[(y_2+1,y_1),(x_2,y_2)]$ 单独拿出来而已。

复杂度 $O(n+V)$，其中 $V$ 是值域。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned long long
#define N 1000010
#define INF 0x3f3f3f3f
#define lowbit(x) (x&-x)
#define pii pair<int,int>
#define cpx complex<double>
#define poly vector<ll>
int n,q;
ll a[N];
void solve(int x1,int y1,int x2,int y2){
    // 初步转化
    if(y1 <= 0 && y2 <= 0)y1 = -y1,y2 = -y2;
    if(x1 <= 0 && x2 <= 0)x1 = -x1,x2 = -x2;
    if(x1 > x2)swap(x1,x2);if(y1 > y2)swap(y1,y2);
    if(x1 > y1)swap(x1,y1),swap(x2,y2);
    // 后面
    if(x2 > y1){
        if(x2 > y2){
            a[y1] += 1,a[y1+1] += 1,a[y2+1] -= (y2-y1+1<<1)+1,a[y2+2] += (y2-y1+1<<1)-1;
            a[y1] += (y1-x1),a[y2+1] += (x1-y1),a[y1+1] += (x1-y1),a[y2+2] += (y1-x1);
            a[y2+1] += (y2-y1+1),a[x2+1] += (y1-y2-1),a[y2+2] += (y1-y2-1),a[x2+2] += (y2-y1+1);
        }else{
            a[y1] += 1,a[y1+1] += 1,a[x2+1] -= (x2-y1+1<<1)+1,a[x2+2] += (x2-y1+1<<1)-1;
            a[y1] += (y1-x1),a[x2+1] += (x1-y1),a[x2+2] += (y1-x1),a[y1+1] += (x1-y1);
            a[x2+1] += (x2-x1+1),a[y2+1] += (x1-x2-1),a[x2+2] += (x1-x2-1),a[y2+2] += (x2-x1+1);
        }
    }else{
        a[y1] += (x2-x1+1),a[y2+1] += (x1-x2-1),a[y1+1] += (x1-x2-1),a[y2+2] += (x2-x1+1);
    }
}

// 主函数
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin >> n;
    while(n--){
        int x1,y1,x2,y2;
        cin >> x1 >> y1 >> x2 >> y2;
        if(x1 > x2)swap(x1,x2);if(y1 > y2)swap(y1,y2);
        if(y1 <= 0 && y2 > 0)solve(x1,y1,x2,0),solve(x1,1,x2,y2);
        else if(x1 <= 0 && x2 > 0)solve(x1,y1,0,y2),solve(1,y1,x2,y2);
        else solve(x1,y1,x2,y2);
    }
    for(int i = 1;i < N;++i)a[i] += a[i-1];
    for(int i = 1;i < N;++i)a[i] += a[i-1];
    for(int i = 1;i < N;++i)a[i] += a[i-1];
    cin >> q;
    while(q--){
        int tmp;
        cin >> tmp;
        if(tmp >= N)cout << a[N-1];
        else cout << a[tmp] << '\n';
    }
    return 0;
}
```
