观察到如下两个性质：

1. 对于同一个折叠方向的所有可行折叠棱，我们能折叠就一定折叠，因为折叠不会导致可行的折棱变得不可行，但可能使某些更后方的不可行的棱变得可行。
2. 不同方向的折叠操作互不影响，即一次折叠不会导致不同方向上的某个可行折叠棱变得不可行；也不会使得某个不可行折叠棱变得可行。因此四个方向可以独立求解。

我们考虑实现 cut 和 rotate 两个函数，分别表示将目前的矩形的右侧尽可能向左内折、以及将当前矩形顺时针旋转 $90^{\circ}$。重复执行这两个操作 $4$ 次，我们就可以完成四个方向的折叠。

rotate 的实现是容易的。考虑如何实现 cut 函数。我们先对每一行跑 manacher，求出每一个间隙对应的最长回文半径，$d_i$ 表示 $i$ 这一列**右侧**的空隙对应的最长回文半径。再对同列的 $d_i$ 取 $\min$，得到一条完整间隔的最长回文半径 $mind_i$。考虑从右往左扫描每一列，动态维护当前矩形的右边界对应列数 $r$，每当我们扫到一个 $i+mind_i\geq r$，就说明可以以 $i$ 这一列右侧的空隙作为折叠中心进行折叠，直接令 $r\gets i$ 即可。最终这个矩形的行数不变，但只剩余左侧的 $r$ 列。

得到最终的折纸形态后，BFS 求出 $0$ 的连通块个数即可。单组数据复杂度 $O(nm)$。

```cpp
#include<bits/stdc++.h>
#define rep(i,j,k) for(int i=j;i<=k;i++)
#define repp(i,j,k) for(int i=j;i>=k;i--)
#define pii pair<int,int>
#define mp make_pair
#define fir first
#define sec second
#define ls(x) (x<<1)
#define rs(x) ((x<<1)|1)
#define lowbit(i) (i&-i)
#define qingbai 666
using namespace std;
typedef long long ll;
const int N=1e6+5,M=55,mo=998244353,inf=1e9+7;
const double PI=acos(-1);
void read(int &a){
    int x=0,w=1;
    char ch=getchar();
    while(!isdigit(ch)){
        if(ch=='-')w=-1;
        ch=getchar();
    }
    while(isdigit(ch)){
        x=(x<<3)+(x<<1)+ch-'0';
        ch=getchar();
    }
    a=x*w;
}
int T,n,m;
vector<int>a[N],b[N];
int cm[N*2],d[N*2],mind[N];
void manacher(int len){
    repp(i,2*len-1,1){
        d[i]=0;
        if(i&1)cm[i]=cm[(i+1)>>1];
        else cm[i]=2;
    }
    int mid=0,mr=0;
    rep(i,1,2*len-1){
        if(mr>i){
            int mir=mid-(i-mid);
            if(i+d[mir]-1<mr){
                d[i]=d[mir];
                continue;
            }
            d[i]=mr-i+1;
        }
        while(i-d[i]>=1&&i+d[i]<=2*len-1&&cm[i-d[i]]==cm[i+d[i]])
            d[i]++;
        if(i+d[i]-1>mr)mr=i+d[i]-1,mid=i;
    }
    rep(i,1,len-1)
        d[i]=d[i<<1]>>1;
}
int cut(int x,int y){
    rep(i,1,y-1)
        mind[i]=inf;
    rep(i,1,x){
        rep(j,1,y)
            cm[j]=a[i][j];
        manacher(y);
        rep(j,1,y-1)
            mind[j]=min(mind[j],d[j]);
    }
    int nr=y;
    repp(i,y-1,1)
        if(mind[i]+i>=nr)nr=i;
    return nr;
}
void rotate(int x,int y){
    rep(i,1,x){
        b[i].clear();
        rep(j,0,y)
            b[i].push_back(a[i][j]);
    }
    rep(i,1,y){
        a[i].clear();
        a[i].push_back(0);
        rep(j,1,x)
            a[i].push_back(b[x-j+1][i]);
    }
}
int dx[4]={0,0,1,-1},dy[4]={1,-1,0,0};
void bfs(int x,int y){
    queue<pii>q;
    q.push(mp(x,y)),a[x][y]=1;
    while(!q.empty()){
        tie(x,y)=q.front(),q.pop();
        rep(l,0,3){
            int tx=x+dx[l],ty=y+dy[l];
            if(tx<1||ty<1||tx>n||ty>m||a[tx][ty])continue;
            a[tx][ty]=1,q.push(mp(tx,ty));
        }
    }
}
void solve(){
    cin>>n>>m;
    rep(i,1,n){
        a[i].clear();
        a[i].push_back(0);
        string s;
        cin>>s;
        rep(j,1,m)
            a[i].push_back(s[j-1]-'0');
    }
    rep(i,0,3){
        m=cut(n,m);
        rotate(n,m),swap(n,m);
    }
    int ans=0;
    rep(i,1,n){
        rep(j,1,m)
            if(!a[i][j])bfs(i,j),ans++;
    }
    printf("%d\n",ans);
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    cin>>T;
    while(T--)
        solve();
    return 0;
}
```
