## 题目分析

由于我现在还不知道这个思路是怎么想出来的，只是知道做法，所以这里只陈述做法。

考虑容斥，可以把没有不合法通过钦定 $x$ 个不合法来容斥过来。考虑不合法由两种：填两个数、在一个被填的位置左右填一下。因此设 $f_{i,j,k}$ 考虑前 $i$ 个位置确定好了，其中两种不合法分别由 $j,k$ 个。转移的话就考虑第一种的数量只与没被填过的数的个数和已经用掉的这种数的数量有关，第二种只和下一个、下下个是啥有关。最后容斥的时候需要把剩下的空位都填上。

时间复杂度 $O(Tn^3)$。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=101,p=1e9+7,inv2val=(p+1)/2;
int T,n,a[N<<1],fac[N<<1],inv2[N<<1],cnt[N],dishes[3],f[N<<1][N][N],ans;
void init(){
    fac[0]=1;
    for(int i=1;i<(N<<1);i++)
        (fac[i]=fac[i-1]*i)%=p;
    inv2[0]=1;
    for(int i=1;i<(N<<1);i++)
        (inv2[i]=inv2[i-1]*inv2val)%=p;
    return;
}
void clear(){
    ans=0;
    for(int i=0;i<=(n<<1);i++)
        for(int j=0;j<=n;j++)
            for(int k=0;k<=n;k++)
                f[i][j][k]=0;
    for(int i=1;i<=n;i++)
        cnt[i]=0;
    return;
}
void task(){
    clear();
    cin>>n;
    dishes[0]=n,dishes[1]=dishes[2]=0;
    for(int i=1;i<=(n<<1);i++){
        cin>>a[i];
        if(!a[i])
            continue;
        dishes[cnt[a[i]]]--;
        cnt[a[i]]++;
        dishes[cnt[a[i]]]++;
    }
    f[0][0][0]=1;
    for(int i=0;i<(n<<1);i++)
        for(int j=0;j<=dishes[0];j++)
            for(int k=0;k<=dishes[1];k++){
                (f[i+1][j][k]+=f[i][j][k])%=p;
                if(i+2<=(n<<1)){
                    if(!a[i+1]&&!a[i+2])
                        (f[i+2][j+1][k]+=f[i][j][k]*(dishes[0]-j))%=p;
                    if((cnt[a[i+1]]==1&&!a[i+2])||(!a[i+1]&&cnt[a[i+2]]==1))
                        (f[i+2][j][k+1]+=f[i][j][k])%=p;
                }
            }
    for(int j=0;j<=dishes[0];j++)
        for(int k=0;k<=dishes[1];k++)
            (ans+=(((j+k)&1)?-1:1)*f[n<<1][j][k]*(fac[2*(dishes[0]-j)+(dishes[1]-k)]*inv2[dishes[0]-j]%p))%=p;
    return println("{}",(ans%p+p)%p);
}
string program(){
    cin.tie(nullptr)->ios::sync_with_stdio(0);
    init();
    for(cin>>T;T;T--)
        task();
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```
