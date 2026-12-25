模拟赛出了这个然后无人得分，赶紧补篇题解来严肃学习……

首先这个题明显要转化成图论问题，建完图之后可以看成平面图染色问题，那么根据四色定理可知答案在 $[1,4]$ 之间。所以只需要分类讨论就可以了。

## 答案为 $1$
很明显，如果有边的话答案就不可能为 $1$。
```
bool can1() {
    for (int i = 0; i < n; i++) {
        if(!e[i].empty()) return 0;
    }
    return 1;
}

```

## 答案为 $2$
这时的问题参考二分图染色问题，和那个的判断方法是一样的，进行广搜，如果有重复抵达且颜色不一样的就肯定不能 $2$ 染色。
```
bool can2() {
    int col[1145];
    memset(col,-1,sizeof(col));
    for(int s = 0;s < n;s++) {
        if(col[s]!=-1) continue;
        queue<int> q;
        q.push(s);
        col[s] = 0;
        while(!q.empty()) {
            int u = q.front(); 
            q.pop();
            for(int to:e[u]) {
                if(col[to] == -1){
                    col[to]=col[u]^1;
                    q.push(to);
                }else if(col[to]==col[u]) return 0;
            }
        }
    }
    return 1;
}
```

## 答案为 $3$
这是本题的重点。

首先如果看作平面图的话，本题的所有有界面（内部面）都是三角形。

由于本题的连线方式，考虑一个环的最左侧的点A。
- $y$ 高度的点只能向右连接到高度 $y-1$，$y$，$y+1$，且同一高度最多一条。因为在环上所以至少两条。
- 若环上两条中包含 $y$ 高度，则可以画出三角形。
- 若不包含 $y$ 高度，考虑在右边回到 $y$ 高度的地方，则会有一条水平线连接到该点。

考虑三角形的三个顶点，显然颜色都需要不同。红绿蓝三种颜色要么顺时针要么逆时针，并且对于相邻的两个面，颜色排列顺序正好相反。将顶点顺时针红绿蓝的面涂为黑色，逆时针的涂为白色。这时从合法的点染色方案一定能得到合法的面染色方案。

对原图每条边定向：让黑色面在边的左侧，白色面在边的右侧。则每条边左右颜色不同（如有）
这个方向定为正方向，那么每个三角形的增量和都是 $0 \pmod{3}$，每个闭环的增量和也是 $0 \pmod{3}$。定一个初始点的颜色为红色，$+1$ 为蓝色，再 $+1$ 为绿色，按照边的正反方向标记颜色，说明沿任意路径得到的颜色都是相同的。

继续考虑可得，原图答案是 $3$ 当且仅当其不包含奇数度的内部顶点。

证明也很简单，如果有度数为奇数的结点的话，那么之后生成的三角形里肯定是奇数个靠在一起的。很明显这样的三角形无法 $2$ 染色，进而原图无法 $3$ 染色。
所以可以扫描所有内部顶点（用一圈的叉积判断），统计是否有奇数度。

```
int half(int x,int y) {//判断上下平面
    return y > 0||(y==0&&x>0)?0:1;
}

bool cmpangle(int a,int b) {//极角排序
    int ax = p[a].x-p[cen].x;
    int ay = p[a].y-p[cen].y;
    int bx = p[b].x-p[cen].x;
    int by = p[b].y-p[cen].y;
    int ha = half(ax,ay);
    int hb = half(bx,by);
    if(ha!=hb) return ha < hb;
    int cr = ax*by-ay*bx;
    if(cr) return cr > 0;
    return ax*ax+ay*ay < bx*bx+by*by;
}

bool inner(int u) {//判断是不是内部点
    int d = e[u].size();
    cen=u;
    sort(e[u].begin(),e[u].end(),cmpangle);
    for(int i = 0;i < d;i++) {
        int a = e[u][i];       
        int b = e[u][(i+1)%d]; 
        if(!g[a][b]) return 0;
    }
    return 1;
}

bool can3() {
    for(int i = 0;i<n;i++) {
        if(inner(i) && ((int)e[i].size() & 1)) return 0;
    }
    return 1;
}
```
如果上面三个函数全都不是，那么答案肯定是 $4$ 了。

完整代码：
```
#include <bits/stdc++.h>
#define int long long
using namespace std;
struct Point {
    int x,y;
    bool friend operator < (Point a,Point b){
        if(a.x != b.x) return a.x < b.x;
        return a.y < b.y;
    }
}p[114514];
int T,n,cen;
bool g[1145][1145];
vector<int> e[1145];

void build() {
    memset(g,0,sizeof(g));
    int lst[1145];
    for(int i = 0;i < 1144;i++) lst[i] = -1;
    for(int i = n-1;i >= 0;i--) {
        for(int r=p[i].y-1;r <= p[i].y+1;r++) {
            if(r < 0||r >= 1144||lst[r] == -1) continue;
            int j = lst[r];
            g[i][j] = g[j][i] = 1;
        }
        lst[p[i].y]=i;
    }
    for(int i=0;i<n;i++) {
        e[i].clear();
        for(int j = 0;j < n;j++) {
            if(g[i][j]) e[i].push_back(j);
        }
    }
}

bool can1() {
    for (int i = 0; i < n; i++) {
        if(!e[i].empty()) return 0;
    }
    return 1;
}

bool can2() {
    int col[1145];
    memset(col,-1,sizeof(col));
    for(int s = 0;s < n;s++) {
        if(col[s]!=-1) continue;
        queue<int> q;
        q.push(s);
        col[s] = 0;
        while(!q.empty()) {
            int u = q.front(); 
            q.pop();
            for(int to:e[u]) {
                if(col[to] == -1){
                    col[to]=col[u]^1;
                    q.push(to);
                }else if(col[to]==col[u]) return 0;
            }
        }
    }
    return 1;
}

int half(int x,int y) {
    return y > 0||(y==0&&x>0)?0:1;
}

bool cmpangle(int a,int b) {
    int ax = p[a].x-p[cen].x;
    int ay = p[a].y-p[cen].y;
    int bx = p[b].x-p[cen].x;
    int by = p[b].y-p[cen].y;
    int ha = half(ax,ay);
    int hb = half(bx,by);
    if(ha!=hb) return ha < hb;
    int cr = ax*by-ay*bx;
    if(cr) return cr > 0;
    return ax*ax+ay*ay < bx*bx+by*by;
}

bool inner(int u) {
    int d = e[u].size();
    cen=u;
    sort(e[u].begin(),e[u].end(),cmpangle);
    for(int i = 0;i < d;i++) {
        int a = e[u][i];       
        int b = e[u][(i+1)%d]; 
        if(!g[a][b]) return 0;
    }
    return 1;
}

bool can3() {
    for(int i = 0;i<n;i++) {
        if(inner(i) && ((int)e[i].size() & 1)) return 0;
    }
    return 1;
}

int solve() {
    if(can1()) return 1;
    if(can2()) return 2;
    if(can3()) return 3;
    return 4;
}

signed main() {
    cin >> T;
    while(T--) {
        cin >> n;
        for(int i = 0;i < n;i++) cin >> p[i].x >> p[i].y;
        sort(p,p+n);
        build();
        cout << solve() << '\n';
    }
    return 0;
}

```
