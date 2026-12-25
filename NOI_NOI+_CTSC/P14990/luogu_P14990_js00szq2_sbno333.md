考虑找性质找不到，但是因为数据范围很小，考虑选择某些行列后咋找。

发现被选择的行列直接全 $0$ 就可以让涉及这些行列的四元组美观，所以相当于删除这些四元组。

暴力做 $O(n^2m^22^{n+m})$。

考虑优化，其实发现可以先找到所有四元组。按照题意，就是选择的行包含 $a,b$，且列包含 $c,d$ 的和会被贡献。

高维前缀和板子即可做到 $O(2^{n+m}(n+m))$。

等等！我们发现 $n+m$ 高达 $24$，三组数据，时限还开小了，说明什么？出题人似乎非常想卡掉这个做法。考虑我们自带大常数，并且秉持着精益求精的态度，我们考虑 $2^{n+m}$。

我们考虑我们没学过高维前缀和。

设 $dp_{S,T}$ 表示选择 $S$ 集合中的行，$T$ 中的列的方案数。

直接转移我们考虑去掉 $S$ 最低位，然后转移，再加上 $S$ 最低位的贡献即可。

$S$ 最低位直接求复杂度还是错的！

我们考虑我们可以设 $f_{S,T}$ 表示选择 $S$ 集合中的行，$T$ 中的列时，$S$ 最低位的贡献。

考虑转移就是去掉 $S$ 最高位，然后转移，再加上 $S$ 最高位的贡献即可。

我们发现此时只关心 $S$ 最高位和最低位。

于是 $g_{i,j,T}$ 表示只考虑 $i$ 行和 $j$ 行以及 $T$ 中的列的方案数，这个我们可以暴力计算了！

于是时间复杂度 $O(n^2m^22^m+2^{n+m})$。

```cpp
#include<bits/stdc++.h>
using namespace std;
//#define int long long
int a[19][19];
int a1[19][19][5009];
int a2[5009][5009];
int an[5009][5009];
int lowbit(int t){
    return t&(-t);
}
int w[40009];
void _main(){
    int n,m,k;
    cin>>n>>m>>k;
    memset(w,0,sizeof(w));
    memset(a1,0,sizeof(a1));
    memset(a2,0,sizeof(a2));
    memset(an,0,sizeof(an));
    for(int i=0;i<n;i++){
        for(int j=0;j<m;j++){
            cin>>a[i][j];
        }
    }
    for(int c=0;c<(1ll<<m);c++)
        for(int i=0;i<n;i++){
            for(int j=i+1;j<n;j++){
                for(int x=0;x<m;x++){
                    if(c&(1<<x))
                        for(int y=x+1;y<m;y++){
                            if(c&(1<<y)){
                                if(!(a[i][x]^a[j][y])&&!(a[i][y]^a[j][x])&&(a[i][x]^a[i][y]))
                                    a1[i][j][c]++;
                            }
                        }
                }
            }
        }
    for(int i=0;i<(1<<n);i++){
        if(i==lowbit(i)){
            continue;
        }
        int cc;
        cc=__lg(lowbit(i));
        int gg;
        gg=__lg(i);
        for(int j=0;j<(1<<m);j++){
            a2[i][j]=a2[i-lowbit(i)][j]+a1[cc][gg][j];
        }
    }
    for(int i=0;i<(1<<n);i++){
        int gg;
        if(i)
        gg=__lg(i);
        else{
            w[0]+=(1ll<<m);
            continue;
        }
        for(int j=0;j<(1<<m);j++){
            an[i][j]=an[i-(1<<gg)][j]+a2[i][j];
            w[an[i][j]]++;
        }
    }
    unsigned long long ans;
    ans=0;
    for(int i=0;i<=40000;i++){
            unsigned long long xx;
    xx=1;
    for(int j=1;j<=k;j++)xx*=w[i];
        ans+=xx;
    }
    cout<<ans<<endl;
}
signed main(){
    int t;
    cin>>t;
    while(t--){
        _main();
    }
    return 0;
}
```
