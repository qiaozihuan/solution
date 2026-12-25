# [P11302 [NOISG 2021 Finals] Tiles](https://www.luogu.com.cn/problem/P11302)
## Description
给出 $3$ 行 $n$ 列的方格，每个格子有黑白两种颜色。  

有 $m$ 次操作，分为两种类型：  
- 修改：反转第 $x$ 行第 $y$ 列格子的颜色。
- 查询：查询在第 $l$ 到 $r$ 列组成的方格中，在白色格子上放若干个 $1 \times 2$ 的瓷砖的方案数对 $10^9+7$ 取模的结果。

瓷砖不能重叠，只能放在白色格子上，同时可以不放。

## Solution
看到询问和只有 $3$ 行，显然是可以状压 DP 解决的问题。

由于有单点修改和区间查询，直接使用矩阵描述 DP 转移，用线段树维护单点修改区间乘积即可。

状压一下 $f_S$，其中 $S$ 的第 $i$ 位为 $1$ 代表上一列的第 $i$ 行向右伸出了一个瓷砖。

初始状态 $f_0=1$，其它均为 $0$。

记第 $i$ 列的状态为 $a_i$，其中第 $j$ 位为 $1$ 表示 $(i,j)$ 是黑色，否则为白色。

考虑第 $i-1$ 到 $i$ 列之间 $s \rightarrow t$ 的转移。  
首先要求 $a_i|s=a_i|t=s|t=0$，其中 $x|y$ 表示 $x,y$ 的二进制按位或，因为瓷砖不能重叠或者不能放在黑色格子上。

再考虑具体放的情况，用状压表示一个格子有没有被占用。  

那么只需要求出所有可能的瓷砖摆放情况，只要找出可能放的所有瓷砖然后跑背包即可。

先考虑 $t$ 里面向右延伸的情况，这些是容易的。  
再考虑第 $i$ 列竖直的两个格子放了瓷砖的情况，这要求 $s,t,a_i$ 的这两位都没有被占用，直接放进去就行。

跑完背包就算出来了转移贡献。

时间 $O((2^m)^3(n+q \log n))$，空间 $O((2^m)^2n)$，其中 $m=3$ 表示行数。
## Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ui unsigned int
#define ull unsigned long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
#define per(a,b,c) for(int a=(b);a>=(c);--a)
const int N=3e4+5,P=1e9+7;
int n,q;
char s[3][N];
int a[N];
struct mat{
  ui a[8][8];
}t[N<<2],f[8],f0;
mat operator * (const mat &x,const mat &y){
  mat res;
  memset(res.a,0,sizeof res.a);
  rep(i,0,7) rep(k,0,7) if(x.a[i][k]) rep(j,0,7) res.a[i][j]=(res.a[i][j]+1ull*x.a[i][k]*y.a[k][j])%P;
  return res;
}
#define ls p<<1
#define rs p<<1|1
#define mid ((pl+pr)>>1)
void up(int p){t[p]=t[ls]*t[rs];}
void build(int p,int pl,int pr){
  if(pl==pr){t[p]=f[a[pl]];return;}
  build(ls,pl,mid);
  build(rs,mid+1,pr);
  up(p);
}
void upd(int p,int pl,int pr,int x){
  if(pl==pr){t[p]=f[a[pl]];return;}
  x<=mid?upd(ls,pl,mid,x):upd(rs,mid+1,pr,x);
  up(p);
}
mat query(int p,int pl,int pr,int l,int r){
  if(l<=pl&&pr<=r) return t[p];
  if(r<=mid) return query(ls,pl,mid,l,r);
  if(l>mid) return query(rs,mid+1,pr,l,r);
  return query(ls,pl,mid,l,r)*query(rs,mid+1,pr,l,r);
}
ui dp[8];
void add(int x){
  per(y,7,0) if(!(x&y)) dp[x|y]+=dp[y];
}
int main(){
  ios::sync_with_stdio(0);
  cin.tie(0),cout.tie(0);
  cin>>n>>q;
  rep(i,0,2) rep(j,1,n) cin>>s[i][j];
  rep(i,1,n) rep(j,0,2) a[i]|=(s[j][i]=='x')<<j;
  rep(S,0,7) rep(j,0,7) rep(i,0,7) if(!(j&S)&&!(i&j)&&!(i&S)){
    rep(x,0,7) dp[x]=0;
    dp[0]=1;
    rep(x,0,2) if((i>>x&1)) add(1<<x);
    rep(x,0,1) if(!((i|j|S)>>x&1)&&!((i|j|S)>>(x+1)&1)) add(1<<x|2<<x);
    ui val=0;
    rep(x,0,7) if((x&i)==i) val+=dp[x];
    f[S].a[j][i]=val%P;
  }
  f0.a[0][0]=1;
  build(1,1,n);
  while(q--){
    int op,x,y;
    cin>>op>>x>>y;
    if(op==1) a[y]^=1<<(--x),upd(1,1,n,y);
    else cout<<(f0*query(1,1,n,x,y)).a[0][0]<<'\n';
  }
  return 0;
}


```
