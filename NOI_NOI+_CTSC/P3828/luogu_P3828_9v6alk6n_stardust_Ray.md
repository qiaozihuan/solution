蒟蒻第一次写题解求过审。

感谢大佬[hylhyl](https://www.luogu.com.cn/user/49048)和[uwagjaynoi](https://www.luogu.com.cn/user/77144)的思路。

[题目传送门](https://www.luogu.com.cn/problem/P3828)

## Solution

首先我们容易发现，移动实际上是一次插入加一次删除，然后我们很自然的想到用插入的数量和删除的数量做 DP。

然后我们设 $f_{i,j}$ 表示到第 $i$ 位有 $j$ 次插入时删除的数量的最小值，通过枚举每一位上的值进行暴力转移。

最后考虑每个 $f_{n,i}$ 中有多少个移动，暴力枚举即可。

然后您高兴地写完了代码，WA on #1。

然后您翻开讨论区，看到了这样一组数据。

```
1
4
1
100 100 100 100 0 0
```

非常显然，您输出了 $200$，但答案是 $0$。

但我们容易发现，$i$ 次插入 $j$ 次删除一定比 $i+k$ 次插入 $j+k$ 次删除（$k>0$）更优，于是我们可以考虑将插入与删除的差作为状态转移，转移方式与上述方式相同。

然后就没了。

## Code:

```cpp
/*注意差值有负数的可能性，故以下f数组第二维表示插入数量-删除数量+n*5*/
#include<bits/stdc++.h>
#define within :
#define LJY main
using namespace std;
typedef long long ll;
const int N=205,inf=0x7f7f7f7f;
int n,p1,q1,p2,q2,p3,q3;
int add[10][10],del[10][10];
int f[N][N*10];
char a[N],b[N];
bool s[10][7]={{1,1,1,0,1,1,1},{0,0,1,0,0,1,0},{1,0,1,1,1,0,1},{1,0,1,1,0,1,1},{0,1,1,1,0,1,0},{1,1,0,1,0,1,1},{1,1,0,1,1,1,1},{1,0,1,0,0,1,0},{1,1,1,1,1,1,1},{1,1,1,1,0,1,1}}; //每个数字对应的火柴摆放方式
int Add(int x,int y){int c=0;for(int i=0;i<7;i++) c+=((!s[x][i])&&s[y][i]);return c;}
int Del(int x,int y){int c=0;for(int i=0;i<7;i++) c+=(s[x][i]&&(!s[y][i]));return c;}
int getans(int x,int y){ //暴力查询x个插入和y个删除时的权值的最小值
    int ans=inf;
    for(int i=0;i<=min(x,y);i++){
        int a=(x-i+1)*(x-i)/2,b=(y-i+1)*(y-i)/2,c=i*(i+1)/2;
        ans=min(ans,p1*a+p2*b+p3*c+(x-i)*q1+(y-i)*q2+i*q3);
    }return ans;
}
signed LJY(){
    //预处理每个数字转移的插入和删除数量
    for(int i=0;i<10;i++) for(int j=0;j<10;j++)
        add[i][j]=Add(i,j),del[i][j]=Del(i,j);
    scanf("%d",&n);scanf("%s%s",a+1,b+1);
    scanf("%d%d%d%d%d%d",&p1,&q1,&p2,&q2,&p3,&q3);
    for(int i=0;i<=n;i++) for(int j=0;j<=n*10;j++) f[i][j]=inf;f[0][n*5]=0;
    for(int i=1;i<=n;i++) a[i]^=48,b[i]^=48;
    for(int i=1;i<=n;i++)
        for(int j=0;j<10;j++){
            int A=add[a[i]][j]+add[b[i]][j];
            int B=del[a[i]][j]+del[b[i]][j];
            //暴力转移
            for(int k=max(A-B,0);k<=n*10;k++)
                f[i][k]=min(f[i][k],f[i-1][k-A+B]+B);
        }int ans=inf;
    for(int i=0;i<=n*10;i++)
        if(f[n][i]!=inf)
            ans=min(ans,getans(f[n][i]+i-n*5,f[n][i]));
    printf("%d\n",ans);//van结撒花
    return 0;
}
```
