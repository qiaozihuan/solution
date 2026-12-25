构造太难写了啊，来点操作简单又强势的做法。

将格子黑白染色，不难发现对于每一列，我们只关心黑格子和白格子各选了多少个，格子之间的相关位置是不关心的。具体地，为了保证相邻两列的黑白格子不相邻，我们钦定奇数列白格子从上往下选，黑格子从下往上选，反之亦然。

注意到 $n$ 很小，直接大力 DP，设 $f_{i,j}$ 表示第 $i$ 列白格子选了 $j$ 个是否可行，DP 完之后倒推方案即可。

```cpp
#include<bits/stdc++.h>
#define il inline
using namespace std;
const int maxn=310;
il int read(){
    int x=0;
    char c=getchar();
    for(;!(c>='0'&&c<='9');c=getchar());
    for(;c>='0'&&c<='9';c=getchar())
        x=(x<<1)+(x<<3)+c-'0';
    return x;
}
int n,m,a[maxn];
int f[maxn][maxn];
int g[maxn][maxn];
bool ans[maxn][maxn];
void getans(int i,int j){
    if(!i) return ;
    if(i&1){
        for(int k=1,tot=1;tot<=j;tot++,k+=2)
            ans[k][i]=1;
        for(int k=n-1,tot=1;tot<=a[i]-j;tot++,k-=2)
            ans[k][i]=1;
        getans(i-1,g[i][j]);
    }
    else{
        // printf("(%d,%d)->%d\n",i,j,a[i]);
        for(int k=2,tot=1;tot<=a[i]-j;tot++,k+=2)
            ans[k][i]=1;
        for(int k=n,tot=1;tot<=j;tot++,k-=2)
            ans[k][i]=1;
        getans(i-1,g[i][j]);
    }
}
int main(){
    // freopen("7.in","r11",stdin);
    // freopen("7.out","w",stdout);
    n=read(),m=read();
    for(int i=1;i<=m;i++) a[i]=read();
    if(n%2==0){
        for(int i=1;i<=m;i++){
            if(a[i]>n/2){
                printf("No\n");
                return 0;
            }
            for(int j=(i&1)+1,k=1;k<=a[i];j+=2,k++)
                ans[j][i]=1;
        }
        printf("Yes\n");
        for(int i=1;i<=n;i++,printf("\n"))
            for(int j=1;j<=m;j++)
                putchar(ans[i][j]+'0');
        return 0;
    }
    for(int i=1;i<=m;i++)
        if(a[i]>(n+1)/2){
            printf("No\n");
            return 0;
        }
    for(int i=0;i<=a[1];i++)
        if(a[1]<=n/2||a[1]==i)
            f[1][i]=1;
    for(int i=1;i<m;i++)
        for(int j=0;j<=a[i];j++){
            if(!f[i][j]) continue;
            for(int k=0;k<=a[i+1];k++)
                if(k+j<=(n+1)/2&&(a[i]-j)+(a[i+1]-k)<=n/2&&(a[i+1]<=n/2||a[i+1]==k))
                    f[i+1][k]=1,g[i+1][k]=j;
        }
    // for(int i=1;i<=m;i++,printf("\n"))
    //     for(int j=0;j<=a[i];j++)
    //         printf("%d ",f[i][j]);
    
    for(int i=0;i<=n;i++)
        if(f[m][i]){
            getans(m,i);
            printf("Yes\n");
            for(int i=1;i<=n;i++,printf("\n"))
                for(int j=1;j<=m;j++)
                    putchar(ans[i][j]+'0');
            return 0;
        }
    
    printf("No\n");
    return 0;
}
```
