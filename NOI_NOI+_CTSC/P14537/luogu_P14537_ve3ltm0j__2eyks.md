好题，场切了，感觉有一定难度，应该算 Ad-hoc。

看到这个题目就一点头猪都没有，所以考虑~~骗分跑路~~**观察部分分**。

按照顺序看子任务，子任务 $1$ 是简单模拟。

考虑看子任务 $2$，且只询问塔尖怎么做。容易发现当底座对角线上的方块全都是黑色时（其他的都是白色，这是子任务 $2$ 的约束条件），塔尖方块也是黑色的；反之是白色的。

考虑怎么做子任务 $2$。做法和上面是类似的，可以把影响答案的正方形找出来做。

你可能会觉得这个子任务 $2$ 就是送分，而 $Q=1$ 应该比较接近正解了（可以猜想是前缀和、DS 优化之类的做法去推广到正解）。不妨相信出题人，相信设计子任务 $2$ 一定是有用处的。可以大胆猜测正解就和对角线有关。

考虑怎么做子任务 $3$：$Q=1$ 且只问塔尖。假设塔尖是黑色方块，考虑从上往下倒推。

此处假设底座下标 $(0,0),(1,1),\dots,(n-1,n-1)$ 构成的对角线是主对角线，$(0,n-1),(1,n-2),\dots,(n-1,0)$ 构成的对角线是副对角线。我们只考虑主对角线的条件，副对角线的判定是类似的，且主、副对角线只要有一个满足条件即可。

稍微推一下会发现：

- $n\leq3$ 时，主对角线上的 $n$ 个方块需要同色，且这 $n$ 个方块与其余 $n^2-n$ 个方块不同色。
- $n=4$ 时，主对角线上的 $4$ 个方块同色，且与除了 $(0,3),(3,0)$ 位置和主对角线上的方块不同色。$(0,3),(3,0)$ 的颜色任意。

容易发现，这个过程中，主对角线始终同色。且与主对角线曼哈顿距离 $=1,2$ 的平行对角线，其上面的方块也同色，且均恰好为主对角线上颜色的反色。

进一步发现，与主对角线的曼哈顿距离 $>2$ 的平行对角线，其经过的格子颜色，与最终塔尖的颜色无关，因为推到倒数第 $3$ 层时，这些格子最终不会有贡献（受与主对角线曼哈顿距离 $=1,2$ 的平行对角线颜色的影响）。

所以直接判断就好了。正解也直接给对角线求前缀和即可。

```cpp
#include <vector>
#include <string>
#include <iostream>
using namespace std;

#define fo(i,l,r) for(int i=l;i<=r;i++)
#define ro(i,r,l) for(int i=r;i>=l;i--)
const int N=5005;
int n,q,pre[N][N],pre2[N][N];
bool a[N][N],b[N][N];
bool getb(int i,int j){
    if (a[i][j]==a[i+1][j])
        return 0;
    if (a[i][j]==a[i][j+1])
        return 0;
    if (a[i+1][j+1]==a[i+1][j])
        return 0;
    if (a[i+1][j+1]==a[i][j+1])
        return 0;
    return 1;
}
bool getcolor(int xl,int yl,int xr,int yr){
    if (pre[xr][yr]-pre[xl-1][yl-1]!=xr-xl+1)
        return 0;
    if (pre[xr-1][yr]-pre[xl-1][yl])
        return 0;
    if (xr>1&&yl<yr&&pre[xr-2][yr]-pre[xl-1][yl+1])
        return 0;
    if (pre[xr][yr-1]-pre[xl][yl-1])
        return 0;
    if (yr>1&&xl<xr&&pre[xr][yr-2]-pre[xl+1][yl-1])
        return 0;
    return 1;
}
bool getcolor2(int xl,int yl,int xr,int yr){
    if (pre2[xr][yl]-pre2[xl-1][yr+1]!=xr-xl+1)
        return 0;
    if (pre2[xr-1][yl]-pre2[xl-1][yr])
        return 0;
    if (xr>1&&yl<yr&&pre2[xr-2][yl]-pre2[xl-1][yr-1])
        return 0;
    if (pre2[xr][yl+1]-pre2[xl][yr+1])
        return 0;
    if (xl<xr&&pre2[xr][yl+2]-pre2[xl+1][yr+1])
        return 0;
    return 1;
}

void init(int N, vector<string> M) {
    n=N;
    fo(i,1,n)
        fo(j,1,n){
            char ch=M[i-1][j-1];
            a[i][j]=(ch=='1');
        }
    fo(i,1,n-1)
        fo(j,1,n-1)
            b[i][j]=getb(i,j);
    n--;
    fo(i,1,n)
        fo(j,1,n){
            a[i][j]=b[i][j];
            pre[i][j]=pre[i-1][j-1]+a[i][j];
            pre2[i][j]=pre2[i-1][j+1]+a[i][j];
        }
}

bool query(int h, int x, int y) {
    if (!n)
        return a[1][1];
    int k=h;
    k--,x++,y++;
    int xl=x,yl=y,xr=x+k,yr=y+k;
    bool rs=getcolor(xl,yl,xr,yr);
    rs|=getcolor2(xl,yl,xr,yr);
    return rs;
}

// EXAMPLE GRADER, DO NOT MODIFY

#ifndef ONLINE_JUDGE

int main() {
    int N, Q;
    cin >> N >> Q;
    
    vector<string> M(N);
    for (int i = 0; i < N; i++)
        cin >> M[i];
    
    init(N, M);

    for (int i = 0; i < Q; i++) {
        int h, x, y;
        cin >> h >> x >> y;
        cout << query(h, x, y) << '\n';
    }
}

#endif
```
