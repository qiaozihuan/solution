对角线差分、一次函数差分。

## 题意

有一个大小为 $W\times H$ 的初始全为 $0$ 的矩形，支持加 $N$ 个以切比雪夫距离分层、每层按等差递减的同心方阵，最后 $Q$ 次查询矩形的平均值。

## 思路

### $O(H·N + W·H + Q)$

在加方阵的时候可以逐行加，用以发现是一段递增的一次函数和常数然后再一段递减的一次函数，这可以 $O(H)$ 加。具体来说，加一个一次函数可以在起点加 $k$ 然后再末尾减去 $k$，这样可以维护差分的差分，然后前缀和求出差分后，再做一遍前缀和可以得到每个点的增量。卡常过了。

::::success[代码]

```cpp line-numbers
#include<cstdio>
#include<cstring>
#include<vector>
#include<algorithm>
using namespace std;
typedef long long ll;
static char ibuf[1<<24];
static int ipos=0,ilen=0;
inline char gc()
{
  if(ipos==ilen)
  {
    ilen=(int)fread(ibuf,1,sizeof(ibuf),stdin);
    ipos=0;
    if(ilen==0)return 0;
  }
  return ibuf[ipos++];
}
inline int readInt()
{
  char c=gc();
  while(c<=' ')c=gc();
  int x=0;
  while(c>='0')
  {
    x=x*10+(c-'0');
    c=gc();
  }
  return x;
}
inline ll readLL()
{
  char c=gc();
  while(c<=' ')c=gc();
  ll x=0;
  while(c>='0')
  {
    x=x*10+(c-'0');
    c=gc();
  }
  return x;
}
static char obuf[1<<24];
static int opos=0;
inline void writeLL(ll x)
{
  if(x<0)
  {
    obuf[opos++]='-';
    x=-x;
  }
  char tmp[24];
  int len=0;
  if(x==0)tmp[len++]='0';
  while(x)
  {
    tmp[len++]='0'+(int)(x%10);
    x/=10;
  }
  while(len)obuf[opos++]=tmp[--len];
  obuf[opos++]='\n';
}
inline void flushOut()
{
  fwrite(obuf,1,opos,stdout);
}
struct Plant
{
  ll b,c1,c2;
  int x,y,k;
  int L,R;
};
struct Query
{
  int x1,y1,x2,y2;
};
int main()
{
  int W=readInt(),H=readInt();
  int N=readInt();
  bool transposed=false;
  if(H>W)
  {
    swap(W,H);
    transposed=true;
  }
  vector<Plant> plants(N);
  for(int i=0; i<N; ++i)
  {
    int x=readInt(),y=readInt();
    ll a=readLL(),b=readLL();
    if(transposed)swap(x,y);
    Plant&p=plants[i];
    ll kk=(a-1)/b;
    if(kk>(ll)W)kk=W;
    p.b=b;
    p.c1=a-b*x;
    p.c2=a+b*x;
    p.x=x;
    p.y=y;
    p.k=(int)kk;
    int lr=x-p.k,rr=x+p.k;
    p.L=lr<1?1:lr;
    p.R=rr>W?W:rr;
  }
  int Q=readInt();
  vector<Query> queries(Q);
  for(int i=0; i<Q; ++i)
  {
    int x1=readInt(),y1=readInt(),x2=readInt(),y2=readInt();
    if(transposed)
    {
      swap(x1,y1);
      swap(x2,y2);
      if(x1>x2)swap(x1,x2);
      if(y1>y2)swap(y1,y2);
    }
    queries[i]= {x1,y1,x2,y2};
  }
  int stride=W+2;
  vector<ll> pref((size_t)(H+2)*stride,0);
  vector<ll> A(W+3,0),B(W+3,0);
  const Plant*pl=plants.data();
  const int nP=N;
  for(int y=1; y<=H; ++y)
  {
    memset(A.data(),0,sizeof(ll)*(W+2));
    memset(B.data(),0,sizeof(ll)*(W+2));
    for(int i=0; i<nP; ++i)
    {
      const Plant&p=pl[i];
      int dy=y-p.y;
      if(dy<0)dy=-dy;
      if(dy>p.k)continue;
      int L=p.L,R=p.R;
      if(L>R)continue;
      int midL=p.x-dy;
      int midR=p.x+dy;
      ll C=p.c1+p.b*midL;
      if(L<midL)
      {
        int lr=R<midL-1?R:midL-1;
        if(L<=lr)
        {
          A[L]+=p.c1;
          A[lr+1]-=p.c1;
          B[L]+=p.b;
          B[lr+1]-=p.b;
        }
      }
      {
        int aL=L>midL?L:midL;
        int aR=R<midR?R:midR;
        if(aL<=aR)
        {
          A[aL]+=C;
          A[aR+1]-=C;
        }
      }
      if(R>midR)
      {
        int rl=L>midR+1?L:midR+1;
        if(rl<=R)
        {
          A[rl]+=p.c2;
          A[R+1]-=p.c2;
          B[rl]-=p.b;
          B[R+1]+=p.b;
        }
      }
    }
    int rowOff=y*stride;
    ll*curr=pref.data()+rowOff;
    ll*prev=curr-stride;
    ll constSum=0,slopeSum=0,leftPref=0;
    for(int x=1; x<=W; ++x)
    {
      constSum+=A[x];
      slopeSum+=B[x];
      ll val=constSum+slopeSum*x;
      ll cur=val+prev[x]+leftPref-prev[x-1];
      curr[x]=cur;
      leftPref=cur;
    }
  }
  for(int i=0; i<Q; ++i)
  {
    const Query&q=queries[i];
    ll sum=pref[q.y2*stride+q.x2]-pref[(q.y1-1)*stride+q.x2]-pref[q.y2*stride+(q.x1-1)]+pref[(q.y1-1)*stride+(q.x1-1)];
    ll area=(ll)(q.x2-q.x1+1)*(q.y2-q.y1+1);
    writeLL((sum+area/2)/area);
  }
  flushOut();
  return 0;
}
```

::::

### $O(N + W·H + Q)$

加的是 $\begin{bmatrix}1 & 1 & 1 & 1 & 1 \\1 & 4 & 4 & 4 & 1 \\1 & 4 & 7 & 4 & 1 \\1 & 4 & 4 & 4 & 1 \\1 & 1 & 1 & 1 & 1\end{bmatrix}$ 这种状物，可以把这个方阵拆成一个等大的余数方阵 $\begin{bmatrix}1 & 1 & 1 & 1 & 1 \\1 & 1 & 1 & 1 & 1 \\1 & 1 & 1 & 1 & 1 \\1 & 1 & 1 & 1 & 1 \\1 & 1 & 1 & 1 & 1\end{bmatrix}$ 和剩下能够被整除的方阵 $\begin{bmatrix}0 & 0 & 0 & 0 & 0 \\0 & 3 & 3 & 3 & 0 \\0 & 3 & 6 & 3 & 0 \\0 & 3 & 3 & 3 & 0 \\0 & 0 & 0 & 0 & 0\end{bmatrix}$。余数方阵直接在二维差分上单点加即可，下面来研究整除方阵如何快速操作。

整除方阵是一些同心方阵加起来的，把二维差分写出来就是 $\begin{bmatrix}0 & 0 & 0 & 0 & 0 \\0 & +3 & 0 & 0 & -3 \\0 & 0 & +3 & -3 & 0 \\0 & 0 & -3 & +3 & 0 \\0 & -3 & 0 & 0 & +3\end{bmatrix}$，发现在由左下向右上的方向减、在由左上向右下的方向加，都是连续段加减，直接维护全局的每一条对角线的差分就可以了。然后这个斜着的差分看起来就很难写代码对吧……
