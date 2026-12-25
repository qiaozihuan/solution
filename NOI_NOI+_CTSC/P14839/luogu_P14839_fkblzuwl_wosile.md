不妨设 $a \le b$，记序列 $D$ 为既出现在 $A$ 也出现在 $B$ 中的所有数。

考虑暴力 dp，记 $f_{i,j}$ 表示 $A$ 序列取到 $A_i$，$B$ 序列取到 $B_j$，并且前面全部符合条件的最小集合大小。这样 $f_{i,j}$ 要么转移到 $f_{i',j}$（找到最远的 $\le A_i+a$ 的 $A_{i'}$），要么转移到 $f_{i,j'}$（找到最远的 $\le B_j+b$ 的 $B_{j'}$），要么转移到 $f_{i',j'}$（找到最远的 $\le \operatorname{min}(A_i+a,B_j+b) $ 的 $A_{i'}=B_{j'}$）。转移的时间复杂度是 $O(1)$ 的。

不妨确定转移顺序为按值从小到大，也就是说每次新加进去的数必须大于之前所有的数。容易发现一个 $f_{i,j}$ 仅当 $A_i-b \le B_j \le A_i+a$ 时才可能被转移到。

我们惊奇的发现，如果记 $nxt_i$ 表示 $B$ 序列中最后一个不超过 $B_i+b$ 的数的位置，那么 $\large B_{nxt_{nxt_i}}-B_i>b$。那么**对于一个相同的** $i$ **而言**，所有 $f_{i,j}$ 的极差肯定不超过 $O(1)$，因为最后一个 $f_{i,j}$ 肯定可以由第一个 $f_{i,j}$ 在几步转移内到达。

考虑换维，记 $g_{i,j}$ 表示 $A$ 序列上取到 $A_i$，当前取的集合大小为 $j$，$B$ 序列上最大能取到哪个数。那么对于一个 $i$ 只有 $O(1)$ 个 $j$ 有效，总状态数是 $O(n)$ 的，就做完了。

实现上，我们记 $f_i$ 表示 $\min f_{i,j}$，记 $g'_{i,j}=g_{i,j+f_i}$ 即可。

代码非常丑陋，仅供参考。这里使用的是二分，所以复杂度是 $O(n \log n)$，实际上可以用双指针做到线性。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,m;
typedef long long ll;
ll L,A,B;
#define N 1000005
ll a[N],b[N],c[N];
int f[N],nxt[N],vis[N],nxtc[N];
ll g[N][3];
void upd(int v,int p,ll q){
    if(p<=f[v]-2){
        f[v]=p;
        g[v][0]=q,g[v][1]=0;
    }
    else if(p==f[v]-1){
        f[v]=p;
        g[v][1]=g[v][0];
        g[v][0]=q;
    }
    else if(p==f[v]){
        g[v][0]=max(g[v][0],q);
    }
    else if(p==f[v]+1){
        g[v][1]=max(g[v][1],q);
    }
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cin>>n>>m>>L>>A>>B;
    for(int i=1;i<=n;i++)cin>>a[i];
    for(int i=1;i<=m;i++)cin>>b[i];
    if(A>B){
        swap(n,m);
        swap(A,B);
        for(int i=1;i<=max(n,m);i++)swap(a[i],b[i]);
    }
    a[n+1]=b[m+1]=0x3f3f3f3f3f3f3f3f;
    int pos=1;
    for(int i=1;i<=n;i++){
        while(pos<=n && a[pos+1]<=a[i]+A)pos++;
        nxt[i]=pos;
    }
    pos=1;
    int lc=0;
    for(int i=1;i<=n;i++){
        while(pos<=m && b[pos]<a[i])pos++;
        if(b[pos]==a[i]){
            c[++lc]=a[i];
            vis[lc]=i;
        }
    }
    c[lc+1]=0x3f3f3f3f3f3f3f3f;
    pos=1;
    memset(f,0x3f,sizeof(f));
    f[1]=1,g[1][0]=0;
    for(int i=1;i<=n;i++){
        for(int j=0;j<3;j++){
            ll tmp=upper_bound(b+1,b+m+1,g[i][j]+B)-b-1;
            if(j<2)g[i][j+1]=max(g[i][j+1],b[tmp]);
            int v=nxt[i];
            int p=f[i]+1+j;
            ll q=g[i][j];
            if(a[v]<=q+B)upd(v,p,q);
            v=upper_bound(c+1,c+lc+1,min(a[i]+A,g[i][j]+B))-c-1;
            if(c[v]>max(a[i],g[i][j]))upd(vis[v],f[i]+1+j,c[v]);
        }
    }
    if(f[n]>n+m)cout<<"-1\n";
    else if(g[n][0]==a[n])cout<<f[n];
    else cout<<f[n]+1;
    return 0;
}
```
