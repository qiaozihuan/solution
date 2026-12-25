因为 $7$ 是质数，所以循环节要么是 $7$ 要么是 $1$。也就是要么转来转去只有一个最大值，要么全部数字是一样的。先把全部数字一样的删掉。

于是可以求出每个数要转多少次可以转到最大值。考虑把这个东西差分一下，记差分数组为 $a$，每次可以选择 $i,j$ 将 $a_i+x\rightarrow a_i,a_j-x\rightarrow a_j$，或者选择 $i$ 将 $a_i+x\rightarrow a_i$。

我们考虑将 $a$ 分组，每组的和都为 $7$ 的倍数。显然，每组都可以用组长减 $1$ 次操作来全变成 $0$。答案就是 $n$ 减组数，所以需要求出最多组数。

这个东西可以 DP 求，但是显然会爆炸。因为组数要尽量多，每组的长度就要尽量小。注意到 $0$ 一个数是可以分一组的。把 $0$ 处理掉之后发现 $1,6$，$2,5$，$3,4$ 都可以组成一组，所以也把他们处理掉。

然后 $1,6$ 中就一定至少有一个数没了，因为要是都有可以再组一组，$2,5$ 和 $3,4$ 同理。最多只剩下了 $3$ 种数，可以直接 DP。

:::success[代码]
```cpp
#include <iostream>
using namespace std;

int n;
int a[510];
int b[7];
int c[3];
int ans=0;
int dp[510][510][510];

int main(){
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        if(a[i]%1111111==0){
            n--;
            i--;
            continue;
        }
        int x=a[i];
        int maxn=x;
        int bs=0;
        for(int j=1;j<=7;j++){
            a[i]=a[i]/10+a[i]%10*1000000;
            if(a[i]>maxn){
                maxn=a[i];
                bs=j;
            }
        }
        a[i]=bs;
    }
    for(int i=1;i<=n;i++){
        b[(a[i]-a[i-1]+7)%7]++;
    }
    ans+=min(b[1],b[6]);
    ans+=min(b[2],b[5]);
    ans+=min(b[3],b[4]);
    if(b[1]>=b[6]){
        c[0]=1;
    }else{
        c[0]=6;
    }
    b[1]=abs(b[1]-b[6]);
    if(b[2]>=b[5]){
        c[1]=2;
    }else{
        c[1]=5;
    }
    b[2]=abs(b[2]-b[5]);
    if(b[3]>=b[4]){
        c[2]=3;
    }else{
        c[2]=4;
    }
    b[3]=abs(b[3]-b[4]);
    for(int i=0;i<=b[1];i++){
        for(int j=0;j<=b[2];j++){
            for(int k=0;k<=b[3];k++){
                if(!(i==0 && j==0 && k==0) && (i*c[0]+j*c[1]+k*c[2])%7==0){
                    dp[i][j][k]++;
                }
                dp[i+1][j][k]=max(dp[i+1][j][k],dp[i][j][k]);
                dp[i][j+1][k]=max(dp[i][j+1][k],dp[i][j][k]);
                dp[i][j][k+1]=max(dp[i][j][k+1],dp[i][j][k]);
            }
        }
    }
    cout<<n-b[0]-ans-dp[b[1]][b[2]][b[3]];
    return 0;
}
```
:::
