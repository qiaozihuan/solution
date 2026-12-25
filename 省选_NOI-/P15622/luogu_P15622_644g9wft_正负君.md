CDQ 分治、三维偏序问题。

## 题意

给定一个长为 $n$ 的数组 $a$，其中 $a_i\in\{0, 1, 2, 3\}$。对于每个 $x\in\{0, 1, 2, 3\}$，找出 $a$ 中满足 $x$ 是其唯一众数的子数组的最长长度。

## 思路

取 $pre_{i,j}$ 表示 $[1,i]$ 中数字 $j\in\{0, 1, 2, 3\}$ 的个数。若求 $x$ 的答案，剩下的数为 $y_1,y_2,y_3$，则子数组 $[l,r]$ 应满足 

$$
\begin{cases}
pre_{r,x}-pre_{l-1,x}>
pre_{r,y_1}-pre_{l-1,y_1}\\
pre_{r,x}-pre_{l-1,x}>
pre_{r,y_2}-pre_{l-1,y_2}\\
pre_{r,x}-pre_{l-1,x}>
pre_{r,y_3}-pre_{l-1,y_3}\\
\end{cases}
$$

移项得

$$
\begin{cases}
pre_{r,x}-pre_{r,y_1}>
pre_{l-1,x}-pre_{l-1,y_1}\\
pre_{r,x}-pre_{r,y_2}>
pre_{l-1,x}-pre_{l-1,y_2}\\
pre_{r,x}-pre_{r,y_3}>
pre_{l-1,x}-pre_{l-1,y_3}\\
\end{cases}
$$

取 $val_{i,j}=pre_{i,x}-pre_{i,j}$，代入得

$$
\begin{cases}
val_{r,1}>val_{l-1,1}\\
val_{r,2}>val_{l-1,2}\\
val_{r,3}>val_{l-1,3}\\
\end{cases}
$$

这是一个三维偏序问题，要求最大化 $r-l+1$，也就是找出点 $r$ 和坐标原点围成的长方体中编号最小的点 $l-1$。代码用 CDQ 分治套树状数组实现。

::::success[代码]

```cpp line-numbers
#include<iostream>
#include<cstring>
#include<algorithm>
using namespace std;
const int N=1e5+10,INF=0x3f3f3f3f;
int n,A[N],cnt[N][4],ans[4],tot,bit[N*2];
struct node
{
  int a,b,c,i,t;
} p[N*2];

bool cmpA(node x,node y)
{
  if(x.a!=y.a)return x.a<y.a;
  return x.t<y.t;
}
bool cmpB(node x,node y)
{
  return x.b<y.b;
}
void add(int pos,int val)
{
  pos+=N;
  while(pos<N*2)
  {
    if(val<bit[pos])bit[pos]=val;
    pos+=pos&-pos;
  }
  return;
}
int query(int pos)
{
  pos+=N;
  int r=INF;
  while(pos)
  {
    if(bit[pos]<r)r=bit[pos];
    pos-=pos&-pos;
  }
  return r;
}
void clr(int pos)
{
  pos+=N;
  while(pos<N*2)
  {
    bit[pos]=INF;
    pos+=pos&-pos;
  }
  return;
}
void cdq(int l,int r,int x)
{
  if(l>=r)return;
  int mid=l+(r-l)/2;
  cdq(l,mid,x);
  cdq(mid+1,r,x);
  int j=l;
  for(int i=mid+1; i<=r; ++i)
  {
    while(j<=mid&&p[j].b<p[i].b)
    {
      if(p[j].t==0)add(p[j].c,p[j].i);
      ++j;
    }
    if(p[i].t==1)
    {
      int mn=query(p[i].c-1);
      if(mn!=INF)ans[x]=max(ans[x],p[i].i-mn);
    }
  }
  for(int k=l; k<j; ++k)if(p[k].t==0)clr(p[k].c);
  inplace_merge(p+l,p+mid+1,p+r+1,cmpB);
  return;
}
void solve(int x)
{
  tot=0;
  int y[3],c=0;
  for(int v=0; v<4; ++v)if(v!=x)y[c++]=v;
  for(int i=0; i<=n; ++i)
  {
    int a=cnt[i][x]-cnt[i][y[0]];
    int b=cnt[i][x]-cnt[i][y[1]];
    int d=cnt[i][x]-cnt[i][y[2]];
    p[++tot]= {a,b,d,i,0};
    p[++tot]= {a-1,b,d,i,1};
  }
  sort(p+1,p+tot+1,cmpA);
  cdq(1,tot,x);
  return;
}
int main()
{
  ios::sync_with_stdio(false);
  cin.tie(nullptr);
  memset(bit,0x3f,sizeof(bit));
  cin>>n;
  for(int i=1; i<=n; ++i)
  {
    cin>>A[i];
    for(int v=0; v<4; ++v)cnt[i][v]=cnt[i-1][v]+(A[i]==v);
  }
  for(int x=0; x<4; ++x)solve(x);
  for(int x=0; x<4; ++x)cout<<ans[x]<<" \n"[x==3];
  return 0;
}
```

::::
