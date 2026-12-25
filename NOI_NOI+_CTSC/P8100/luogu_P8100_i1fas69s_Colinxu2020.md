感觉洛谷题解都好意识流啊，交一个详细一些的题解。

首先把题目里面的一个 $+1$ 一个 $-1$ 变成选两个差为 $1$ 的相邻数，之后把他们交换。

观察：任意两个不同的奇偶性相同的数的相对位置关系不变。

证明：考虑两个数什么时候相对位置关系会发生变化，当且仅当这两个数发生了交换，而因为数值不同且奇偶性相同，所以至少差 $2$，一定无法交换。

考虑最终序列的值，由上面的结论可知必然是由原数列的前若干个奇数和若干个偶数混合而成，而我们能否加一个数只和已经加的数有关，设 $dp_{i,j}$ 为最终序列的前 $i+j$ 项，由原数列的前 $i$ 个奇数和前 $j$ 个偶数构成的方案数，显然初始值为 $dp_{0,0}=1$，答案为 $dp_{x,y}$，其中 $x,y$ 分别为奇数数量和偶数数量。

设所有偶数所在的下标构成的序列为 $even$，所有奇数所在的下标构成的序列为 $odd$。

什么时候可以往后面加一个奇数比较复杂，考虑什么时候不能加，当且仅当有一个差较大的偶数挡在了这个奇数和上一个奇数之间，即 $\exists x,odd_{i-1} \lt even_x \lt odd_i,\lvert height_{odd_i}-height_{even_x}\rvert \gt 1$，因为这时候凑不到一起。偶数同理。

考虑怎么优化这个东西，发现式子里大部分东西都只和 $odd_{i}$ 相关，因此设 $f_{0/1,i}$ 为偶数/奇数中，所有下标 $\lt even_i/odd_i$ 的中满足不可交换的最大的下标，在奇数/偶数序列中的位置，转移条件可以变成 $i \geq f_{0,j}$ 或 $j \geq f_{1,i}$ 的时候才可以从 $dp_{i,j-1}/dp_{i-1,j}$ 转移，也就是说这个挡路的必须被包含进去了。

这样可以做到 $\Theta(n^2)$，USACO 上说可以做到 $\Theta(n \log n)$，但还是太神秘了。

参考代码：

```cpp
#include<iostream>
#include<vector>
using namespace std;

const int maxn=5000+10,mod=1e9+7;
int n,dp[maxn][maxn],ai[maxn],pos[maxn],post[2][maxn];
vector<int> odd,even;

int main(){
    int T; cin>>T;
    while(T--){
        cin>>n;
        for(int i=1;i<=n;i++){
            cin>>ai[i];
            if(ai[i]%2)odd.push_back(ai[i]),pos[i]=odd.size();
            else even.push_back(ai[i]),pos[i]=even.size();
        }
        for(int i=1;i<=n;i++)post[0][i]=post[1][i]=0;
        for(int i=1;i<=n;i++)for(int j=i+1;j<=n;j++)if(ai[i]%2!=ai[j]%2&&abs(ai[i]-ai[j])>1){
            post[ai[j]%2][pos[j]]=max(post[ai[j]%2][pos[j]],pos[i]);
        }
        for(int i=0;i<=odd.size();i++)for(int j=0;j<=even.size();j++){
            dp[i][j]=(!i&&!j);
            if(i>0&&post[1][i]<=j)dp[i][j]=(dp[i][j]+dp[i-1][j])%mod;
            if(j>0&&post[0][j]<=i)dp[i][j]=(dp[i][j]+dp[i][j-1])%mod;
        }
        cout<<dp[odd.size()][even.size()]<<endl;
        even.clear(); odd.clear();
    }
}
```
