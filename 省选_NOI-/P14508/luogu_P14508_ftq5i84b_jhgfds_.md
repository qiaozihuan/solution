我们称 $a_i$ 的值域为 $V$。

为方便描述，我们把所有位置右移半格，即 $1$ 变成 $1.5$，即 $2$ 变成 $2.5$，以此类推。这样不用考虑区间开闭。

于是题目变成每次移动可以把可能的位置在移动终点处分成两段，确定在哪一段。

$a_i$ 的最大公因数不是 $1$ 时无解，由裴蜀定理，最后得到的区间一定是这个公因数的倍数，不可能是 $1$。接下来我们假设 $a_i$ 的最大公因数是 $1$。

设 $f_i$ 表示长度为 $i$ 的区间变成长度为 $1$ 的区间的最小代价。根据题意，我们每次走完之后应当保留长的区间。即 $f_{\max(j,i-j)}\gets f_i+cost_j$，其中 $cost_j$ 表示走 $j$ 格的最小代价。这部分的复杂度是 $O(nm)$ 的。

我们尝试预处理 $cost_i$，我们建一张图，$i$ 往 $i+a_j$ 连一条边权为 $b_j$ 的双向边，跑最短路即可，$cost_i$ 即为从 $0$ 到 $i$ 的最短路。

如果存在一条从 $0$ 走到 $x$ 的路径，那么一定存在长度相同的从 $0$ 走到 $x$ 的只经过 $[-V,V]$ 的点的路径。

因为走的顺序是无所谓的，可以在 $0$ 的右边时往左走，在 $0$ 的左边时往右走，这样只有 $[-V,V]$ 的点有用，每个点会连 $2m$ 条边，所以复杂度是 $O(Vm\log Vm)$。

复杂度：$O(T(nm+Vm\log Vm))$。

code：

```cpp
#include<bits/stdc++.h>
#define int long long
#define db long double
using namespace std;
#define y0 jp8akioi
#define y1 jbhakioi
#define yn baka24akioi
#define fls fflush(stdout)
template<typename T>
inline void read(T &x){x=0;char c=getchar();bool neg=0;while(!isdigit(c)){if(c=='-')neg=1;c=getchar();}while(isdigit(c))x=(x<<1)+(x<<3)+(c^48),c=getchar();if(neg)x=-x;}
#define read2(a,b) read(a),read(b)
#define read3(a,b,c) read2(a,b),read(c)
#define read4(a,b,c,d) read3(a,b,c),read(d)
#define read5(a,b,c,d,e) read4(a,b,c,d),read(e)
#define read6(a,b,c,d,e,f) read5(a,b,c,d,e),read(f)
int n,m,a[10005],b[10005],f[10005],g[2005],gg;
bool vis[2005];
    int mx=0;
int gcd(int x,int y){
    return y?gcd(y,x%y):x;
}
const int mid=1e3;
void dij(){
    priority_queue<pair<int,int>>q;
    q.push({0,mid});
    for(int i=0;i<=mid+mid;i++)g[i]=1e18,vis[i]=0;
    g[mid]=0;
    while(!q.empty()){
        int p=q.top().second;
        q.pop();
        if(vis[p])continue;
        for(int i=1;i<=m;i++){
            if(p+a[i]<=mid+mid&&g[p+a[i]]>g[p]+b[i]){
                g[p+a[i]]=g[p]+b[i];
                q.push({-g[p+a[i]],p+a[i]});
            }
            if(p-a[i]>=0&&g[p-a[i]]>g[p]+b[i]){
                g[p-a[i]]=g[p]+b[i];
                q.push({-g[p-a[i]],p-a[i]});
            }
        }
    }
}
void slv(){
    read2(n,m);
    gg=0;
    for(int i=1;i<=m;i++)read(a[i]),mx=max(mx,a[i]),gg=gcd(gg,a[i]);
    for(int i=1;i<=m;i++)read(b[i]);
    if(n==1){
        cout<<0<<endl;
        return;
    }
    if(gg!=1){
        cout<<-1<<endl;
        return;
    }
    memset(f,0x3f,sizeof f);
    f[n]=0;
    dij();
    for(int i=n;i>1;i--){
        for(int j=1;j<min(i,mid+1);j++){
            int nxt=max(j,i-j);
            f[nxt]=min(f[nxt],f[i]+g[j+mid]);
        }
    }
    cout<<f[1]<<endl;
}
signed main(){
    int c,T;read2(c,T);while(T--)
    slv();
    return 0;
}
```
