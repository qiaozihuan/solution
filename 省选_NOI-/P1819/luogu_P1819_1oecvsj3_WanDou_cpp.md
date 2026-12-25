## 前言
此题解用于纪念我做对的第二篇紫题。

## 题意
求三个字符序列的公共但本质不同的子序列个数。

## 子问题 1
首先发现这题不好去暴力，于是考虑去简化问题，先去求一个序列的本质不同子序列。

一共有 $2^n$ 个子序列，但我们要求的显然没那么多，于是要去重。

先看怎样会产生重复的序列，example：zzzzayyyya。

我们发现，当我们来到第 2 个 a 时，a 与 zzzz 的子序列构成的子序列与第 1 个 a 重复了，所以说要减去第一个 a 产生的子序列。

于是便有了一个大体的思路：$last_i$ 记录 $a_i$ 上一次出现的位置（第一次出现则为 0，特判即可），$f_i$ 为考虑到第 $i$ 位时的答案。

在去重之前显然有 $f_0=1$，$f_i=2\times f_{i-1}$。

那么去重之后有 $f_i=2 \times f_{i-1}-f_{last_i}$。

## 原题
回到原题，$f_{i,j,k}$ 表示考虑到第一个序列的前 $i$ 位，第二个序列的前 $j$ 位，第三个序列的前 $k$ 位时的答案。

当 $a_i=b_j=c_k$ 易得：$f_{i,j,k}=f_{i-1,j-1,k-1}\times 2-f_{last_{1,i}-1,last_{2,j}-1,last_{3,k}-1}$，$f_{0,0,0}=1$（表示空序列，最后再减去即可）其中 $last_{i,j}$ 表示第 $i$ 个序列第 $j$ 位上一次出现的位置。

OK，打完代码一看：**WA**。

很容易就会发现原题与子问题1的不同在于**我们还有不相等的情况**。

当不相等的时候，就需要把前面的状态全部转移到当前，但是还是那个问题：**重复**。

假设当前转移到 $f_{i,j,k}$ 与他有关的状态有 $f_{i-1,j,k}$，$f_{i,j-1,k}$，$f_{i,j,k-1}$，$f_{i-1,j-1,k}$，$f_{i-1,j,k-1}$，$f_{i,j-1,k-1}$，$f_{i-1,j-1,k-1}$。

可以发现 $f_{i-1,j-1,k-1}$ 和他们都有关，于是就请出了我们的**容斥原理**大人。

得出转移 $f_{i,j,k}=f_{i-1,j,k}+f_{i,j-1,k}+f_{i,j,k-1}-f_{i-1,j-1,k}-f_{i-1,j,k-1}-f_{i,j-1,k-1}+f_{i-1,j-1,k-1}$。

看不懂的话图大概长这样：![容斥图片](https://cdn.luogu.com.cn/upload/image_hosting/t47exsrj.png)

圈里面的数字代表的是重叠程度，1 表示的是下标这里只减了一个“1”的状态（为了方便称为一类状态），2 表示只减了两个“1”的状态（二类状态）。

因为一类状态枚举是一定比二类三类状态要晚的，所以一类状态中就包含了二类与三类状态，同样，二类状态中也包含了三类状态，我们要减去那些重复的状态，所以就可以进行容斥。

OK，至此状态转移就好了，至于类似于只有 $a_i=b_j $，这时不应该特判，因为与第三个序列无关。

## **Code**
代码还是很好理解的。

```cpp
#include<bits/stdc++.h>
#define int long long
//十年OI一场空,不开____见祖宗。
using namespace std;
const int MOD=1e8;
const int N=155;
int f[N][N][N],n;
char a[N],b[N],c[N];
int la[N],lb[N],lc[N];

signed main(){
    cin>>n;
    for(int i=1;i<=n;i++) cin>>a[i];
    for(int i=1;i<=n;i++) cin>>b[i];
    for(int i=1;i<=n;i++) cin>>c[i];
    
    for(int i=1;i<=n;i++){                                       //求last,暴力即可
        la[i]=0;
        for(int j=i-1;j>=1;j--){
            if(a[j]==a[i]){
                la[i]=j;
                break;
            }
        }
    }
    for(int i=1;i<=n;i++){
        lb[i]=0;
        for(int j=i-1;j>=1;j--){
            if(b[j]==b[i]){
                lb[i]=j;
                break;
            }
        }
    }
    for(int i=1;i<=n;i++){
        lc[i]=0;
        for(int j=i-1;j>=1;j--){
            if(c[j]==c[i]){
                lc[i]=j;
                break;
            }
        }
    }
    f[0][0][0]=1;
    for(int i=0;i<=n;i++){                                       //f[1][0][0]也是一种状态
        for(int j=0;j<=n;j++){
            for(int k=0;k<=n;k++){
                if(i==0&&j==0&&k==0) continue;
                int res=0;
                if(i>0) res=(res+f[i-1][j][k])%MOD;
                if(j>0) res=(res+f[i][j-1][k])%MOD;
                if(k>0) res=(res+f[i][j][k-1])%MOD;
                if(i>0&&j>0) res=(res-f[i-1][j-1][k]+MOD)%MOD;
                if(i>0&&k>0) res=(res-f[i-1][j][k-1]+MOD)%MOD;   //防止出现负数
                if(j>0&&k>0) res=(res-f[i][j-1][k-1]+MOD)%MOD;
                if(i>0&&j>0&&k>0) res=(res+f[i-1][j-1][k-1])%MOD;
                f[i][j][k]=res;
                if(i>0&&j>0&&k>0&&a[i]==b[j]&&b[j]==c[k]){
                    f[i][j][k]=(f[i-1][j-1][k-1]*2)%MOD;
                    if(la[i]>0&&lb[j]>0&&lc[k]>0){
                        f[i][j][k]=(f[i][j][k]-f[la[i]-1][lb[j]-1][lc[k]-1]+MOD)%MOD;
                    }
                }
            }
        }
    }
    
    cout<<(f[n][n][n]-1+MOD)%MOD;                               //记得减去空的
    return (0^0);                                               //卡哇伊
}
```


## 后记
当我们发现题目不好切入时，可以考虑简化问题。
