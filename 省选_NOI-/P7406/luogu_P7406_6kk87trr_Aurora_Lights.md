不难发现最终的序列一定是若干个公差为 $-1$ 的等差数列（上升部分视为若干个长度为 $1$ 的下降序列。设 $f_i$ 表示将值域为 $[1,i]$ 中的数排合法的最少交换次数（首项较小的要排到前面，否则与较大的首项会出现“断层”），则有显然的转移：

$$f_i=\min_{j=0}^{i-1} f_j+\operatorname{calc}(j+1,i)$$

考虑如何快速计算 $\operatorname{calc}(j+1,i)$。可以分两部分考虑，一部分是将 $[j+1,i]$ 内的数移到 $[j+1,i]$ 下标的操作次数，另一部分是 $[j+1,i]$ 内部调整成降序的操作次数。第一部分可以写成 $\sum_{p<q}[a_p>i][j+1 \le a_q \le i]$（$[1,j]$ 部分已经排好了，不用管），第二部分可以写成 $\sum_{p<q}[j+1\le a_p \le i][j+1\le a_q \le i][a_p<a_q]$。两个式子都是在统计指定值域范围内的顺序对/逆序对数量，因此可以将满足 $p<q$ 的 $(a_p,a_q)$ 数对视为平面上的若干个点，只需使用二位前缀和统计满足条件的点即可。

时间复杂度 $O(n^2)$。


```cpp
#include<iostream>
#include<cstdio>
#define N 5010
#define ll long long
using namespace std;
int n,a[N],f[N],s1[N][N],s2[N][N];
int js1(int l1,int l2,int r1,int r2){
    return s1[l2][r2]-s1[l1-1][r2]-s1[l2][r1-1]+s1[l1-1][r1-1];
}
int js2(int l1,int l2,int r1,int r2){
    return s2[l2][r2]-s2[l1-1][r2]-s2[l2][r1-1]+s2[l1-1][r1-1];
}
int calc(int l,int r){
    return js1(r+1,n,l,r)+js2(l,r,l,r);
}
signed main(){
    cin>>n;
    for(int i=1;i<=n;i++)
        cin>>a[i];
    for(int i=1;i<=n;i++)
        for(int j=i+1;j<=n;j++){
            if(a[i]>a[j])s1[a[i]][a[j]]=1;
            else s2[a[i]][a[j]]=1;
        }
    for(int i=1;i<=n;i++)
        for(int j=1;j<=n;j++){
            s1[i][j]+=s1[i-1][j]+s1[i][j-1]-s1[i-1][j-1];
            s2[i][j]+=s2[i-1][j]+s2[i][j-1]-s2[i-1][j-1];
        }
    for(int i=1;i<=n;i++){
        f[i]=0x3f3f3f3f;
        for(int j=0;j<i;j++)
            f[i]=min(f[i],f[j]+calc(j+1,i));
    }
    cout<<f[n];
    return 0;
}
```
