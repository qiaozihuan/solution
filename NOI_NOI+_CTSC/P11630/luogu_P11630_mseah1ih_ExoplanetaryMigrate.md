觉得是不错的题，尝试写一篇折叠框题解。

:::::info[Hint 1]
以下设第 $i$ 个人被打了 $d_i$ 次。考虑达到这个 $d$ 序列的最低操作次数。

:::info[解法]

总次数即 $\sum_{i=1}^n \max(d_i-d_{i-1},0)$。因为这个操作转差分之后是左边减去一个正差分，右边减去配对的一个负差分，由于正负差分匹配只需要算正差分即可。
:::

:::::

:::::info[Hint 2]
考虑这个结论有什么用处，尝试设计与当前这个人操作次数相关的朴素 dp。

:::info[解法（$O(nV)$）]
设 $f_{i,j}$ 为考虑到第 $i$ 个人，这个人被打了 $j$ 次的最大收益。转移就是加次数就加代价，减次数不加。

可以做到 $O(nV)$。
:::

:::::

:::::info[Hint 3]
这个 dp 有很多状态实际上没啥用，考虑压缩一下，考虑什么状态真正有用。
:::info[解法（$O(n^2)$）]


我们发现，对于某个人只有两个选择：要这个人的贡献，与不要这个人的贡献。

并且很多时候，我们都会让 $d_i=d_{i-1}$，只有当我们特别想要或者特别不想要这个人的贡献时才会改变。

设 $c_i=a_i-[b_i<0]$，意思是 $b_i>0$ 时砍掉这个人需要的次数，$b_i<0$ 时恰好不砍掉这个人的次数，$b_i=0$ 不用管。同时设 $c_0=d_0=0$。

然后我们发现需要讨论的状态少了很多，但还是有点难搞。考虑最优解的形态，大部分情况不变化，只有特定情况才发生改变。

考虑把 dp 的第二维去掉，设 $f_i$ 为在 $i$ 发生变化的最大收益。这里的 $f_i$ 相当于原来的 $f_{i,c_i}$。

枚举上一个变化位置得到：

$$
f_i=\max (0,b_i)+ \max _{j<i} (f_j-m \max(0,c_i-c_j) + \sum _{k=j+1}^{i-1} b_k[c_j \geq a_k])
$$

即可做到 $O(n^2)$。
:::


:::::

:::::info[Hint 4]

考虑把这个 dp 写成便于优化的形式。

:::info[$O(n \log n)$]

我们先看这个 dp 式子：

$$
f_i=\max (0,b_i)+ \max _{j<i} (f_j-m \max(0,c_i-c_j) + \sum _{k=j+1}^{i-1} b_k[c_j \geq a_k])
$$

感觉有点别扭，把 $f_j+ \sum _{k=j+1}^{i-1} b_k[c_j \geq a_k]$ 这一坨拿出来，设这一坨为 $g_{i,j}$，可以得到 $g_{i+1,j}=g_{i,j}+b_i[c_j \geq a_i]$，相当于更新 $i$ 后后缀加 $b_i$。

得到：$f_i=\max (0,b_i)+\max _{j<i} (g_{i,j}-m \max(0,c_i-c_j))$


再看 $m \max(0,c_i-c_j)$：分类讨论 $c_i$ 与 $c_j$ 的大小关系，拆成 $\max(\max _{c_j \geq c_i} g_{i,j},\max _{c_j<c_i} (g_{i,j} -m(c_i-c_j)))$

右边那一坨继续拆成 $g_{i,j} -mc_i+mc_j$。

将 $c$ 离散化后即可挂线段树维护。转移就相当于区间加、区间最值、单点 chkmax。需要注意离散化与实现细节。


:::

:::::

:::success[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long
#define fr for

inline int read(){
  int x=0,f=0;char ch=getchar();
  while(ch<'0'||ch>'9'){f|=ch=='-';ch=getchar();}
  while(ch>='0'&&ch<='9'){x=(x<<1)+(x<<3)+(ch^48);ch=getchar();}
  return f?-x:x;
}

const int N=5E5+7;

namespace sgt{
  int mx1[N<<2] ,mx2[N<<2],lz[N<<2];
  #define mid ((l+r)>>1)
  #define lc(u) ((u)<<1)
  #define rc(u) ((u)<<1|1)
  void up(int u){
    mx1[u]=max(mx1[lc(u)],mx1[rc(u)]);
    mx2[u]=max(mx2[lc(u)],mx2[rc(u)]);
  }
  void down(int u){
    if(lz[u]){
      mx1[lc(u)]+=lz[u];
      mx2[lc(u)]+=lz[u];
      mx1[rc(u)]+=lz[u];
      mx2[rc(u)]+=lz[u];
      lz[lc(u)]+=lz[u];
      lz[rc(u)]+=lz[u];
      lz[u]=0;
    }
  }
  void add(int u,int l,int r,int ql,int qr,int k){
    if(ql<=l&&r<=qr){
      mx1[u]+=k;mx2[u]+=k;lz[u]+=k;return;
    }
    down(u);
    if(ql<=mid)add(lc(u),l,mid,ql,qr,k);
    if(qr>=mid)add(rc(u),mid+1,r,ql,qr,k);
    up(u);
  }
  void chkmax(int u,int l,int r,int x,int k1,int k2){
    if(l==r){
      mx1[u]=max(mx1[u],k1);
      mx2[u]=max(mx2[u],k2);
      return;
    }
    down(u);
    if(x<=mid)chkmax(lc(u),l,mid,x,k1,k2);
    else chkmax(rc(u),mid+1,r,x,k1,k2);
    up(u);
  }
  int qmax(int u,int l,int r,int ql,int qr,int t){
    if(ql<=l&&r<=qr){
      return t?mx2[u]:mx1[u];
    }
    down(u);
    int ans=-1e18;
    if(ql<=mid)ans=max(ans,qmax(lc(u),l,mid,ql,qr,t));
    if(qr>mid)ans=max(ans,qmax(rc(u),mid+1,r,ql,qr,t));
    return ans;
  }
}

using sgt::add;
using sgt::chkmax;
using sgt::qmax;

int a[N],b[N],c[N],d[N];

signed main(){
  int T=read();
  while(T--){
    int n=read(),m=read();
    fr(int i=0;i<=4*n;i++){
      sgt::mx1[i]=sgt::mx2[i]=-1e18;
      sgt::lz[i]=0;
    }
    fr(int i=1;i<=n;i++){
      a[i]=read();b[i]=read();
      c[i]=a[i]-(b[i]<0);
      d[i]=c[i];
    }
    sort(d+1,d+1+n);
    int e=unique(d+1,d+1+n)-d-1;
    chkmax(1,0,e,0,0,0);
    fr(int i=1;i<=n;i++){
      int p=lower_bound(d,d+1+e,c[i])-d;
      int mx=qmax(1,0,e,p,e,0);
      if(p>0)mx=max(mx,qmax(1,0,e,0,p-1,1)-m*c[i]);
      int f=max(b[i],0ll)+mx;
      int l=lower_bound(d,d+1+e,a[i])-d;
      if(l<=e&&b[i])add(1,0,e,l,e,b[i]);
      chkmax(1,0,e,p,f,f+m*c[i]);
    }
    printf("%lld\n",qmax(1,0,e,0,e,0));
  }
  return 0;
}


```

:::
