[题目传送门](https://www.luogu.com.cn/problem/P10061)

### 思路
首先容易想到用 fhq 维护区间加和旋转操作，但时间复杂度 $O(n^2\log n+nq\log n)$，复杂度过高无法通过此题。

考虑用另一种支持类似操作的数据结构维护。十字链表可以很好地维护旋转操作。

但是，朴素地维护每一个点我们无法接受。考虑记录两点间相对的方位，并且可以通过边界固定不动快速推出每个点四周上的点。维护点值可以使用差分，我们记录相邻点之间的差分值，并通过类似的操作确定每个点的点值。

具体的，每次操作只需要知道矩形四周的 $8$ 条边的具体信息，其他点不变即可。对于旋转操作，需要改变每个点一个方位上的点，而加法操作则是对于靠矩形侧的差分数组加 $d$，对外侧的数组减 $d$。

时间复杂度 $O(n^2 + nq)$。
### 代码
```
#include <bits/stdc++.h>
using namespace std;
#define INF 0x3f3f3f3f3f3f3f3fll
#define IINF 0x3f3f3f3f
#define DINF 100000
#define ll long long
#define sc scanf
#define pr printf
#define v1 first
#define v2 second
#define lowbit(x) ((x)&(-(x)))
const int mod=1e9+7;
const int mod2=998244353;
void cadd(int &x,int y) {
    if (x+y>=mod)x+=y-mod;
    else x+=y;
}
int add(int x,int y) {
    if (x+y>=mod)return x+y-mod;
    return x+y;
}
const int N=3e3+5;
struct node {
    int id[4];int dt[4];int lst;
    void cut(int x,int t) {
#pragma unroll
        for ( int i=0; i < 4; i++) {
            if (id[i]==x) {
                lst=i;
                id[i]=dt[i]=t;return;
            }
        }
    }
    void lnk(int k,int d,int t) {
        if (id[lst]==t) {
            id[lst]=k,dt[lst]=d;
            return;
        }
#pragma unroll
        for ( int i=0; i < 4; i++) {
            if (id[i]==t) {
                id[i]=k,dt[i]=d;
                return;
            }
        }
    }
}p[N*N];
int n;
inline int id(int x,int y) {
    return x*(n+2)+y+1;
}
inline int mch(int x,int y) {//of y
#pragma unroll
    for ( int i=0; i < 4; i++) {
        if (p[y].id[i]==x)return i;
    }
    return -1;
}
ll a[N][N];
ll aa[N*N];
void init() {
    for (int i=1; i <= n; i++) {
        int now=1;
        for (int j=1; j <= n; j++) {
            now=(ll)now*(i+1)%mod2;
            a[i][j]=now;
            aa[id(i,j)]=now;
        }
    }
    for (int i=0; i <= n+1; i++) {
        for (int j=0; j <= n+1; j++) {
            if (i)p[id(i,j)].id[0]=id(i-1,j);
            if (j)p[id(i,j)].id[1]=id(i,j-1);
            if (i<=n)p[id(i,j)].id[2]=id(i+1,j);
            if (j<=n)p[id(i,j)].id[3]=id(i,j+1);
        }
    }
    for (int i=0; i <= n+1; i++) {
        for (int j=0; j <= n+1; j++) {
#pragma unroll
            for (int l=0; l < 4; l++)
                p[id(i,j)].dt[l]=add(a[i][j],mod-aa[p[id(i,j)].id[l]]);
        }
    }
}
vector<pair<int,int>> get_s(int p0,int p1,int l,int r) {
    int sum=0;
    vector<pair<int,int>> ans;
    for (int i=1; i <= r; i++) {
        const int mc=mch(p0,p1);
        cadd(sum,p[p1].dt[mc]);
        if (i>=l) ans.push_back({p1,sum});
        p0=p1,p1=p[p1].id[(mc+2)%4];
    }
    return ans;
}
void print(int x,int y,int d) {
    for (int i=x; i <= x+d; i++) {
        vector<pair<int,int>> vv=get_s(id(i,0),p[id(i,0)].id[3],y,y+d);
        for (auto yy:vv)pr("%d ",yy.v2);
        pr("\n");
    }
}
int ans[N][N];
void get_ans() {
    for (int i=1; i <= n; i++) {
        vector<pair<int,int>> vv=get_s(id(i,0),p[id(i,0)].id[3],1,n);
        for (int j=0; j < n; j++)ans[i][j+1]=vv[j].v2;
    }
}
void rotate(int x,int y,int d) {
    vector<pair<int,int>> vv1[4],vv2[4];
    vv1[0]=get_s(id(x,0),p[id(x,0)].id[3],y,y+d);
    vv1[3]=get_s(id(n+1,y),p[id(n+1,y)].id[0],n+1-x-d,n+1-x);
    vv1[2]=get_s(id(x+d,n+1),p[id(x+d,n+1)].id[1],n+1-y-d,n+1-y);
    vv1[1]=get_s(id(0,y+d),p[id(0,y+d)].id[2],x,x+d);
    vv2[0]=get_s(id(x-1,0),p[id(x-1,0)].id[3],y,y+d);
    vv2[3]=get_s(id(n+1,y-1),p[id(n+1,y-1)].id[0],n+1-x-d,n+1-x);
    vv2[2]=get_s(id(x+d+1,n+1),p[id(x+d+1,n+1)].id[1],n+1-y-d,n+1-y);
    vv2[1]=get_s(id(0,y+d+1),p[id(0,y+d+1)].id[2],x,x+d);
    for (int i=0; i < 4; i++) {
        for (int j=0; j < vv1[i].size(); j++) {
            p[vv1[i][j].v1].cut(vv2[i][j].v1,-i-1);
            p[vv2[i][j].v1].cut(vv1[i][j].v1,-i-1);
        }
    }
    for (int i=0; i < 4; i++) {
        for (int j=0; j < vv2[i].size(); j++) {
            p[vv1[(i+1)%4][j].v1].lnk(vv2[i][j].v1,add(vv1[(i+1)%4][j].v2,mod-vv2[i][j].v2),-(i+1)%4-1);
            p[vv2[i][j].v1].lnk(vv1[(i+1)%4][j].v1,add(vv2[i][j].v2,mod-vv1[(i+1)%4][j].v2),-i-1);
        }
    }
}
void add(int x,int y,int x2,int y2,int va) {
    vector<pair<int,int>> vv1[4],vv2[4];
    vv1[0]=get_s(id(x,0),p[id(x,0)].id[3],y,y2);
    vv1[3]=get_s(id(0,y),p[id(0,y)].id[2],x,x2);
    vv1[2]=get_s(id(x2,0),p[id(x2,0)].id[3],y,y2);
    vv1[1]=get_s(id(0,y2),p[id(0,y2)].id[2],x,x2);
    vv2[0]=get_s(id(x-1,0),p[id(x-1,0)].id[3],y,y2);
    vv2[3]=get_s(id(0,y-1),p[id(0,y-1)].id[2],x,x2);
    vv2[2]=get_s(id(x2+1,0),p[id(x2+1,0)].id[3],y,y2);
    vv2[1]=get_s(id(0,y2+1),p[id(0,y2+1)].id[2],x,x2);
    for (int i=0; i < 4; i++) {
        for (int j=0; j < vv1[i].size(); j++) {
            cadd(p[vv1[i][j].v1].dt[mch(vv2[i][j].v1,vv1[i][j].v1)],va);
            cadd(p[vv2[i][j].v1].dt[mch(vv1[i][j].v1,vv2[i][j].v1)],mod-va);
        }
    }
}

int main() {
    int q;
    sc("%d%d",&n,&q);
    init();
    while (q--) {
        int op;
        sc("%d",&op);
        int x,y,x2,y2;
        sc("%d%d%d%d",&x,&y,&x2,&y2);
        if (op==1)rotate(x,y,x2-x);
        else {
            ll va;
            sc("%lld",&va);
            add(x,y,x2,y2,va%mod);
        }
    }
    get_ans();
    int sum=1,cnt=0;
    for (int i=1; i <= n; i++) {
        for (int j=1; j <= n; j++) {
            sum=(ll)sum*12345%mod;
            cadd(cnt,(ll)sum*ans[i][j]%mod);
        }
    }
    cout << cnt;
    return 0;
}
```

~~我代码的常数极大，有概率无法通过此题，反正卡卡就过了。~~

需要注意初始化是对 $998244353$ 取模，而输出答案对 $1000000007$ 取模！
