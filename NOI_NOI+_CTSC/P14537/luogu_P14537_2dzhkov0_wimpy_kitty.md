# 题意
给出一个地基，每一次会生成一个 $(n-1)\times (n-1)$ 的矩阵，对于位置 $(i,j)$，如果 $(i,j),(i+1,j),(i,j+1),(i+1,j+1)$ 相邻的都不相同，则 $(i,j)$ 就是 $1$，否则是 $0$，求问生成 $h$ 次之后 $(x,y)$ 的值。
# 做法
首先感觉这个限制很严，先打个表看看如果 $5\times 5$ 的矩阵最后要生成出 $1$ 要求长什么样：   
```cpp
100xx
0100x
00100
x0010
xx001
```
其中 x 为不做限制，容易发现这个图只对斜着的五条斜线做了约束，然后发现这个图如果翻转、反转一下都是可行的，那么直接用前缀和做就好了，没有难点。
# 代码
```cpp
#include<algorithm>
#include<iostream>
#include<cstring>
#include<climits>
#include<stdio.h>
#include<vector>
#include<cmath>
#define ll long long
#define Min(x,y) (x<y?x:y)

using namespace std;
const int N=5009;
int a[N][N],n,q,sum1[N][N],sum2[N][N];
char s;

inline int query1(int x,int y,int len){
    return sum1[x+len-1][y+len-1]-sum1[x-1][y-1];
}
inline int query2(int x,int y,int len){
    return sum2[x+len-1][y-len+1]-sum2[x-1][y+1];
}

inline int check(int x,int y){
    if(a[x][y]==a[x+1][y+1] && a[x+1][y]==a[x][y+1] && a[x][y]!=a[x+1][y])
        return 1;
    return 0;
}

inline int checkinlaw1(int stx,int sty,int h){
    if(query1(stx,sty,h+1)==h+1 && query1(stx+1,sty,h)==0 && query1(stx,sty+1,h)==0 && query1(stx,sty+2,h-1)==0 && query1(stx+2,sty,h-1)==0)
        return 1;
    if(query1(stx,sty,h+1)==0 && query1(stx+1,sty,h)==h && query1(stx,sty+1,h)==h && query1(stx,sty+2,h-1)==h-1 && query1(stx+2,sty,h-1)==h-1)
        return 1;
    return 0;
}
inline int checkinlaw2(int stx,int edy,int h){
    if(query2(stx,edy,h+1)==h+1 && query2(stx+1,edy,h)==0 && query2(stx,edy-1,h)==0 && query2(stx,edy-2,h-1)==0 && query2(stx+2,edy,h-1)==0)
        return 1;
    if(query2(stx,edy,h+1)==0 && query2(stx+1,edy,h)==h && query2(stx,edy-1,h)==h && query2(stx,edy-2,h-1)==h-1 && query2(stx+2,edy,h-1)==h-1)
        return 1;
    return 0;
}

void init(int N, vector<string> M){
    n=N;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++){
            s=M[i-1][j-1];
            a[i][j]=s-'0';
            sum1[i][j]=a[i][j]+sum1[i-1][j-1];
            sum2[i][j]=a[i][j]+sum2[i-1][j+1];
        }
    }    
}

bool query(int h, int x, int y){
    int stx,sty,edx,edy;
    stx=x+1;sty=y+1;
    edx=stx+h,edy=sty+h;
    if(h==1) return check(stx,sty);
    if(checkinlaw1(stx,sty,h))
        return 1;
    else if(checkinlaw2(stx,edy,h))
        return 1;
    return 0;
}
```
