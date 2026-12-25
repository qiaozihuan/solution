## P9119 [春季测试 2023] 圣诞树
### 前言：为数不多还能写题解的好题！
### Statement
大意是给你一个凸包，求一条最小的链路，使距离最小，走的点不能重复。
### Solution
首先证明：平面中四个点 $A,B,C,D$ 按逆时针摆放成四边形的四个顶点，那么一定有：
$$AB+BC+CD<AC+CB+BD$$
显然成立，还不懂的自己去画个图。

所以，任意两点之间的最短链路一定是由一个点出发一直只去到其相邻的那两个点的路。

所以问题变成：从一个最高点 $k$ 出发，只能从每个点走到其相邻的那两个点，最短的那条路。

设计 $dp_{i,j,0/1}$ 表示在范围 $[i,j]$ 中，停留在 $i/j$ 位置的最短路径。

于是就很好做了。
### Code
```cpp
#include<bits/stdc++.h>
#define int long long
#define double long double
namespace FastIO{
    template<typename T>inline void read(T &x){
        x=0;int f=1;char c=getchar();
        for(;!isdigit(c);c=getchar())if(c=='-')f=-1;
        for(;isdigit(c);c=getchar())x=(x<<1)+(x<<3)+(c^48);x*=f;
    }
    template<typename T,typename...Args>
    inline void read(T &x,Args&...args){
        read(x);
        read(args...);
    }
    template<typename T>void print(T x){
        if(x<0)x=-x,putchar('-');
        if(x>9)print(x/10);
        putchar(x%10^48);
    }
}
using namespace FastIO;
using namespace std;
const int N=2005;
const double inf=0x3f3f3f3f3f3f3f3f;
int n,k,OPT,L,R;
struct node{
    double x,y;
}a[N];
struct last{
    int opt,l,r;
}las[N][N][2];
double dp[N][N][2],ans=inf,mx=-inf;//dp[i][j][0/1]:a range from i to j,be end at i or j,its minimize distance
double Dis(int i,int j){
    double xa=a[i].x;
    double ya=a[i].y;
    double xb=a[j].x;
    double yb=a[j].y;
    return sqrtl((xa-xb)*(xa-xb)+(ya-yb)*(ya-yb));
}
stack<int>s;
signed main(){
	read(n);
    for(int i=1;i<=n;i++){
        cin>>a[i].x>>a[i].y;
        if(mx<a[i].y){
            mx=a[i].y;
            k=i;
        }
    }
    for(int i=1;i<=n;i++){
        a[i+n].x=a[i].x;
        a[i+n].y=a[i].y;
    }
    for(int i=1;i<=n<<1;i++){
        for(int j=i;j<=n<<1;j++){
            dp[i][j][0]=dp[i][j][1]=inf;
        }
    }
    dp[k][k][0]=dp[k][k][1]=dp[k+n][k+n][0]=dp[k+n][k+n][1]=0;
    for(int len=2;len<=n;len++){
        for(int i=1;i+len-1<=n<<1;i++){
            int j=i+len-1;
            double a=dp[i+1][j][0]+Dis(i,i+1);
            double b=dp[i+1][j][1]+Dis(i,j);
            if(a>b){
                dp[i][j][0]=b;
                las[i][j][0]={1,i+1,j};
            }
            else{
                dp[i][j][0]=a;
                las[i][j][0]={0,i+1,j};
            }
            double c=dp[i][j-1][1]+Dis(j-1,j);
            double d=dp[i][j-1][0]+Dis(i,j);
            if(c>d){
                dp[i][j][1]=d;
                las[i][j][1]={0,i,j-1};
            }
            else{
                dp[i][j][1]=c;
                las[i][j][1]={1,i,j-1};
            }
        }
    }
    for(int i=1;i<=n+1;i++){
        int j=i+n-1;
        if(ans>dp[i][j][1]){
            OPT=1;
            L=i;
            R=j;
            ans=dp[i][j][1];
        }
        if(ans>dp[i][j][0]){
            OPT=0;
            L=i;
            R=j;
            ans=dp[i][j][0];
        }
    }
    if(OPT)s.push(R%n);
    else s.push(L%n);
    for(int i=1;i<n-1;i++){
        int opt=las[L][R][OPT].opt;
        int l=las[L][R][OPT].l;
        int r=las[L][R][OPT].r;
        OPT=opt;
        L=l;
        R=r;
        if(OPT)s.push(R%n);
        else s.push(L%n);
    }
    print(k);
    putchar(' ');
    while(s.size()){
        if(s.top()==0)print(n);
        else print(s.top());
        putchar(' ');
        s.pop();
    }
}
```
