构造、大模拟。

## 题意

在一个 $n\times n$ 的棋盘上，初始点为 $(1,1)$，自行选择终点，要求重复不漏的走完棋盘的每一个点，且终点还能回到起点，形成一个循环，试构造方案。保证 $5|n$。下图为骆驼的走棋方式。

![骆驼的移动规则](https://cdn.luogu.com.cn/upload/image_hosting/f730ijf4.png)

## 思路

战斗，爽！

注意到 $5|n$，我们先尝试走 $5\times 5$ 的棋盘去构造一个解，可以写出代码：

::::success[构造]

```cpp line-numbers
#include<iostream>
using namespace std;
const int N=6,dx[9]= {0,-3,-2,0,2,3,2,0,-2},dy[9]= {0,0,2,3,2,0,-2,-3,-2};
int n,a[N][N],xa,ya,xb,yb;;
void dfs(int x,int y,int step)
{
  if(step==25)
  {
  	cout<<"{{0,0,0,0,0,0},\n"; 
    for(int i=1; i<=5; ++i)
    {
      cout<<"{0,";
      for(int j=1; j<=5; ++j)cout<<a[i][j]<<",}"[j==5];
      if(i!=5)cout<<',';
      cout<<"\n}"[i==5];
    }
    cout<<"\n\n\n";
    return;
  }
  for(int i=1; i<=8; ++i)if(1<=x+dx[i]&&x+dx[i]<=5&&1<=y+dy[i]&&y+dy[i]<=5&&!a[x+dx[i]][y+dy[i]])
    {
      if(x+dx[i]==xb&&y+dy[i]==yb&&step+1!=25)continue;
      a[x+dx[i]][y+dy[i]]=step+1;
      dfs(x+dx[i],y+dy[i],step+1);
      a[x+dx[i]][y+dy[i]]=0;
    }
  return;
}
signed main()
{
  ios::sync_with_stdio(false);
  cin.tie(nullptr);
  cin>>xa>>ya>>xb>>yb;
  a[xa][ya]=1;
  dfs(xa,ya,1);
  return 0;
}
```

::::

初步想法就是先走完 $5\times 5$ 的小棋盘，然后再拼起来去走大棋盘。

先考虑外部的大棋盘怎么走，如果 $\frac{n}{5}$ 为偶数显然可以构造，奇数就用一次斜着走。

### 偶数

外部大棋盘的走法为 

$$
\begin{bmatrix}
\rightarrow & \rightarrow & \cdots & \rightarrow & \rightarrow & \rightarrow \\
\uparrow & \leftarrow & \cdots & \leftarrow & \leftarrow & \downarrow \\
\uparrow & \downarrow & \rightarrow & \cdots & \rightarrow & \rightarrow \\
\uparrow & \leftarrow & \cdots & \leftarrow & \leftarrow & \downarrow \\
\vdots & \vdots & \ddots & \vdots & \vdots & \vdots \\
\uparrow & \downarrow & \rightarrow & \cdots & \rightarrow & \rightarrow \\
\leftarrow & \leftarrow & \cdots & \leftarrow & \leftarrow & \downarrow
\end{bmatrix}
$$

我们用到了以下几种小棋盘：

::::info[$(3,1)\to (3,3)$]

$$
\begin{bmatrix}
8 & 21 & 2 & 7 & 20 \\
16 & 5 & 10 & 17 & 4 \\
1 & 13 & 25 & 22 & 12 \\
9 & 18 & 3 & 6 & 19 \\
15 & 23 & 11 & 14 & 24
\end{bmatrix}
$$

::::

::::info[$(1,3)\to (3,3)$]

$$
\begin{bmatrix}
24 & 18 & 1 & 4 & 17 \\
11 & 6 & 22 & 14 & 9 \\
20 & 3 & 25 & 19 & 2 \\
23 & 15 & 10 & 5 & 16 \\
12 & 7 & 21 & 13 & 8
\end{bmatrix}
$$

::::

::::info[$(3,5)\to (3,3)$]

$$
\begin{bmatrix}
12 & 6 & 21 & 11 & 5 \\
23 & 15 & 3 & 8 & 16 \\
20 & 10 & 25 & 19 & 1 \\
13 & 7 & 22 & 14 & 4 \\
24 & 18 & 2 & 9 & 17
\end{bmatrix}
$$

::::

::::info[$(5,3)\to (3,3)$]

$$
\begin{bmatrix}
16 & 5 & 20 & 17 & 4 \\
10 & 13 & 2 & 7 & 12 \\
21 & 18 & 25 & 22 & 19 \\
15 & 6 & 11 & 14 & 3 \\
9 & 23 & 1 & 8 & 24
\end{bmatrix}
$$

::::

特别的，强制令 $(5,3),(2,3),(4,1)$ 为最后走的三个位置，这样才能形成循环。

::::info[左上角的小棋盘]

$$
\begin{bmatrix}
1 & 14 & 17 & 2 & 13 \\
9 & 4 & 0 & 10 & 7 \\
16 & 19 & 22 & 15 & 18 \\
0 & 11 & 8 & 3 & 12 \\
21 & 5 & 0 & 20 & 6
\end{bmatrix}
$$

::::

### 奇数

外部大棋盘的走法为

$$
\begin{bmatrix}
\rightarrow & \rightarrow & \rightarrow & \cdots & \rightarrow & \rightarrow \\
\uparrow & \leftarrow & \leftarrow & \cdots & \leftarrow & \downarrow \\
\uparrow & \downarrow & \rightarrow & \rightarrow & \cdots & \rightarrow \\
\uparrow & \leftarrow & \leftarrow & \cdots & \leftarrow & \downarrow \\
\vdots & \vdots & \vdots & \ddots & \vdots & \vdots \\
\uparrow & \downarrow & \rightarrow & \rightarrow & \cdots & \rightarrow \\
\uparrow & \uparrow & \leftarrow & \uparrow & \cdots & \downarrow \\
\swarrow & \leftarrow & \downarrow & \leftarrow & \cdots & \downarrow
\end{bmatrix}
$$

我们还用到了斜着走的小棋盘：

::::info[$(5,3)\to (4,2)$]

$$
\begin{bmatrix}
17 & 24 & 21 & 18 & 4 \\
9 & 14 & 2 & 8 & 11 \\
22 & 19 & 5 & 23 & 20 \\
16 & 25 & 10 & 15 & 3 \\
6 & 13 & 1 & 7 & 12
\end{bmatrix}
$$
::::

::::info[$(1,5)\to (3,3)$]

$$
\begin{bmatrix}
15 & 4 & 7 & 14 & 1 \\
23 & 12 & 17 & 22 & 9 \\
6 & 20 & 25 & 5 & 19 \\
16 & 3 & 8 & 13 & 2 \\
24 & 11 & 18 & 21 & 10
\end{bmatrix}
$$

::::

注意特判 $n=5$ 的情况。

这样就做完了。

::::success[代码]

```cpp line-numbers
#include<iostream>
using namespace std;
const int N=1e4+10,base[9][6][6]=
{
  {
    {0,0,0,0,0,0},
    {0,0,0,0,0,0},
    {0,0,0,0,0,0},
    {0,0,0,0,0,0},
    {0,0,0,0,0,0},
    {0,0,0,0,0,0}
  },
  {
    //1: 上
    {0,0,0,0,0,0},
    {0,16,5,20,17,4},
    {0,10,13,2,7,12},
    {0,21,18,25,22,19},
    {0,15,6,11,14,3},
    {0,9,23,1,8,24}
  },
  {
    //2: 下
    {0,0,0,0,0,0},
    {0,24,18,1,4,17},
    {0,11,6,22,14,9},
    {0,20,3,25,19,2},
    {0,23,15,10,5,16},
    {0,12,7,21,13,8}
  },
  {
    //3: 左
    {0,0,0,0,0,0},
    {0,12,6,21,11,5},
    {0,23,15,3,8,16},
    {0,20,10,25,19,1},
    {0,13,7,22,14,4},
    {0,24,18,2,9,17}
  },
  {
    //4: 右
    {0,0,0,0,0,0},
    {0,8,21,2,7,20},
    {0,16,5,10,17,4},
    {0,1,13,25,22,12},
    {0,9,18,3,6,19},
    {0,15,23,11,14,24}
  },
  {
    //5: 左下1
    {0,0,0,0,0,0},
    {0,17,24,21,18,4},
    {0,9,14,2,8,11},
    {0,22,19,5,23,20},
    {0,16,25,10,15,3},
    {0,6,13,1,7,12}
  },
  {
    //6: 左下2
    {0,0,0,0,0,0},
    {0,15,4,7,14,1},
    {0,23,12,17,22,9},
    {0,6,20,25,5,19},
    {0,16,3,8,13,2},
    {0,24,11,18,21,10}
  },
  {
    //7: 左上角
    {0,0,0,0,0,0},
    {0,1,14,17,2,13},
    {0,9,4,24,10,7},
    {0,16,19,22,15,18},
    {0,25,11,8,3,12},
    {0,21,5,23,20,6}
  },
  {
    //8: n=5
    {0,0,0,0,0,0},
    {0,1,16,19,2,15},
    {0,11,22,5,12,21},
    {0,18,8,25,17,7},
    {0,4,13,20,3,14},
    {0,10,23,6,9,24}
  }
};
int n,cnt,ans[N][N];
struct node
{
  int id,to;
} a[N][N];
signed main()
{
  ios::sync_with_stdio(false);
  cin.tie(nullptr);
  cin>>n;
  if(n==5)
  {
    for(int i=1; i<=n; ++i)for(int j=1; j<=n; ++j)cout<<base[8][i][j]<<" \n"[j==n];
    exit(0);
  }
  n/=5;
  if(!(n%2))//偶数
  {
    a[1][1]= {++cnt,7};
    for(int i=1; i<=n; ++i)
    {
      a[i][2]= {++cnt,2};
      for(int j=3; j<=n; ++j)a[i][j]= {++cnt,4};
      ++i;
      a[i][n]= {++cnt,2};
      for(int j=n-1; j>=2; --j)a[i][j]= {++cnt,3};
    }
    a[1][2].to=4;
    a[n][1]= {++cnt,3};
    for(int i=n-1; i>=2; --i)a[i][1]= {++cnt,1};
  }
  else//奇数
  {
    a[1][1]= {++cnt,7};
    for(int i=1; i<=n-2; ++i)
    {
      a[i][2]= {++cnt,2};
      for(int j=3; j<=n; ++j)a[i][j]= {++cnt,4};
      ++i;
      if(i>=n-2)break;
      a[i][n]= {++cnt,2};
      for(int j=n-1; j>=2; --j)a[i][j]= {++cnt,3};
    }
    a[1][2].to=4;
    a[n-1][n]= {++cnt,2};
    a[n][n]= {++cnt,2};
    for(int j=n-2; j>=1; j-=2)
    {
      a[n][j+1]= {++cnt,3};
      a[n-1][j+1]= {++cnt,1};
      a[n-1][j]= {++cnt,3};
      a[n][j]= {++cnt,2};
    }
    a[n-1][2].to=5;
    a[n][1].to=6;
    a[n-1][1].to=1;
    for(int i=n-2; i>=2; --i)a[i][1]= {++cnt,1};
    swap(a[n][1].id,a[n-1][1].id);
  }
  for(int i=1; i<=n; ++i)for(int j=1; j<=n; ++j)for(int ii=i*5-4; ii<=i*5; ++ii)for(int jj=j*5-4; jj<=j*5; ++jj)ans[ii][jj]=(a[i][j].id-1)*25+base[a[i][j].to][ii-(i-1)*5][jj-(j-1)*5]-(i+j!=2)*3;
  n*=5;
  ans[5][3]=n*n-2;
  ans[2][3]=n*n-1;
  ans[4][1]=n*n;
  for(int i=1; i<=n; ++i)for(int j=1; j<=n; ++j)cout<<ans[i][j]<<" \n"[j==n];
  return 0;
}
```

::::
