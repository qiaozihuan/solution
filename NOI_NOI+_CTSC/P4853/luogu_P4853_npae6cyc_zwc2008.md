首先，显然要使用概率 dp 。

1. 设计状态：

   考虑沿时间维 dp ，因此第一维表示当前来到第 $i$ 次击打。

   连击数与得分和技能的触发相关，且并不确定，因此写入第二维。

    “强判定效果”会影响得分和连击数，也需要写入状态。

   再根据期望 dp 的套路，记录概率与期望。

   于是，设 $f_{i,j,k}$ 表示前 $i$ 次击打，当前连击数为 $j$ ，当前强判定效果剩余 $k$ 次的期望，$g_{i,j,k}$ 表示概率。

2. 转移：

   考虑从前向后转移。

   当前在 $i,j,k$。

   若第 $i+1$ 次击打结果为 $0$：直接转移到 $i+1,0,max(k-1,0)$。

   若第 $i+1$ 次击打结果为 $1$ 且 $k=0$： 直接转移到 $i+1,0,0$。

   否则这次击打结果为 $2$ 。这时要考虑卡牌技能的影响。

   加分技能，直接将所有能触发的贡献计算即可。

   改判技能，所有 $t>k-1$ 的技能都会改变转移到 $i+1,j+1,\le t$ 的概率。

3. 优化：

   上面的状态是 $O(n^2t)$ 的，转移因为有第三种，复杂度是 $O(n)$ 的，总复杂度为 $O(n^3t)$，需要优化。

   考虑瓶颈在于第三次转移，每次都要扫一遍所有技能，但技能效果只与连击数有关，可以预处理。

   设 $h1_i$ 表示所有加分技能在第 $i$ 次连击的期望加分值，$h2_{i,j}$ 表示所有改判技能在第 $i$ 次连击触发强效判定时间为 $j$ 的概率，可以将转移复杂度优化到 $O(t)$。

   这样，$O(n^2t)$ 的时间复杂度进行预处理，$O(n^2t^2)$ 进行 dp，可以过这题。

### Code

```c++
#include<bits/stdc++.h>
using namespace std;
const int N=1e3+5;
const double eps=1e-8;

int read(){
    int ans=0;
    char c=getchar();
    bool f=0;
    for(;!isdigit(c);c=getchar())if(c=='-')f=1;
    for(;isdigit(c);c=getchar())ans=(ans<<=1)+(ans<<2)+(c^48);
    return f?-ans:ans;
}

void print(int x){
    if(x<0)x=-x,putchar('-');
    if(x>9)print(x/10);
    putchar(x%10|48);
}

int n,m1,m2;
struct node{
    int c;double p;int x;
}a[N],b[N];
double f[N][N][7],g[N][N][7],h1[N],h2[N][7];
int c[N];

signed main(){
    n=read();m1=read();m2=read();
    for(int i=1;i<=m1;++i){
        a[i].c=read();a[i].p=(double)(read())/100;
        a[i].x=read();
    }
    for(int i=1;i<=m2;++i){
        b[i].c=read();b[i].p=(double)(read())/100;
        b[i].x=read();
    }
    h2[0][0]=1;
    for(int i=1;i<=n;++i){//预处理
        h2[i][0]=1;
        for(int j=1;j<=m1;++j){
            if(i%a[j].c==0)h1[i]+=a[j].p*a[j].x;
        }
        for(int j=1;j<=m2;++j){
            if(i%b[j].c==0){
                for(int k=0;k<b[j].x;++k){
                    h2[i][b[j].x]+=h2[i][k]*b[j].p;
                    h2[i][k]*=(1-b[j].p);
                }
            }
        }
    }
    for(int i=1;i<=n;++i)c[i]=read();
    g[0][0][0]=1;
    for(int i=0;i<n;++i){//dp
        for(int j=0;j<=i;++j){
            for(int k=0;k<=5;++k){
                if(!g[i][j][k])continue;
                if(c[i+1]==0){//转移1
                    g[i+1][0][max(0,k-1)]+=g[i][j][k];
                    f[i+1][0][max(0,k-1)]+=f[i][j][k];
                }
                else if(c[i+1]==1&&!k){//转移2
                    g[i+1][0][0]+=g[i][j][k];
                    f[i+1][0][0]+=f[i][j][k]+1*g[i][j][k];
                }
                else{
                    for(int l=0;l<=5;++l){//转移3
                        g[i+1][j+1][max(l,k-1)]+=g[i][j][k]*h2[j+1][l];
                        f[i+1][j+1][max(l,k-1)]+=(f[i][j][k]+(2*(j+2)+h1[j+1])*g[i][j][k])*h2[j+1][l];
                    }
                }
            }
        }
    }
    double ans=0;
    for(int i=0;i<=n;++i)for(int j=0;j<=5;++j)ans+=f[n][i][j];
    printf("%.8lf\n",ans);
    return 0;
}
```
