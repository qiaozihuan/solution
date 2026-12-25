不妨设 $x_i$ 表示操作 $i$ 的次数。第 $i$ 个硬币的翻转次数 $c_i=\sum_{d \mid i}x_d$。

第一个硬币要翻转奇数次，其余硬币翻转偶数次。考虑在模 $2$ 意义下计算，有  
$$c_i=[i=1]=\epsilon=\sum_{d \mid i}x_d=x \ast 1 \Longleftrightarrow x=\epsilon \ast \mu=\mu.$$

得到 $x_i$ 在模 $2$ 意义下的结果，显然取 $x_i \in \{0,1\}$ 是不劣的。不难得到 $x_i=\mu^2(i)$，答案为 $\sum_{i=1}^n\mu^2(i)$。

一个经典的结论：  
$$\mu^2(i)=\sum_{j^2 \mid i}\mu(j).$$

简单证明一下：$\mu^2(i)$ 实际上就是判断 $i$ 中有无平方因子。设 $i$ 有 $t$ 个平方质因子，枚举 $j$ 的质因子有：  
$$\sum_{j^2 \mid i}\mu(j)=\sum_{k=0}^t \binom{t}{k}(-1)^k=0^t=[t=0]=\mu^2(i).$$

根据结论，  
$$\sum_{i=1}^n \mu^2(i)=\sum_{i=1}^n \sum_{j^2 \mid i}\mu(j)=\sum_{j=1}^{\sqrt{n}}\left\lfloor\frac{n}{i^2}\right\rfloor\mu(j).$$  
整除分块配合杜教筛计算一下即可。

设杜教筛的阈值为 $N$，每次调用杜教筛查询 $\sqrt{\frac{n}{k}}$，在杜教筛内部整除分块递归到 $\frac{\sqrt{\frac{n}{k}}}{l}$，写成 $\sqrt{\frac{n}{i}}$ 的形式。

只有 $\sqrt{\frac{n}{i}}>N$ 需要递归下去计算，得到 $i \leq \frac{n}{N^2}$。单次计算复杂度为 $\sqrt{\sqrt{\frac{n}{i}}}=n^{\frac{1}{4}}i^{-\frac{1}{4}}$，总复杂度 $\sum_{i=1}^{\frac{n}{N^2}}n^{\frac{1}{4}}i^{-\frac{1}{4}}$。

因为当 $a>-1$ 时，$\sum_{i=1}^n i^a \approx O\left(\frac{n^{a+1}}{a+1}\right)\approx O(n^{a+1})$，所以  
$$n^{\frac{1}{4}}\sum_{i=1}^{\frac{n}{N^2}}i^{-\frac{1}{4}}=n^{\frac{1}{4}}\left(\frac{n}{N^2}\right)^{\frac{3}{4}}=\frac{n}{N^{\frac{3}{2}}}.$$

$$T(N)=N+\frac{n}{N^{\frac{3}{2}}},$$  
平衡一下取 $N=n^{\frac{2}{5}}$，有最优复杂度 $O(n^{\frac{2}{5}})$。

参考代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1.7e7+7,P=3001140;
int mu[N],pri[P],tot;
long long n,res;
bool flg[N];
void pre(){
    mu[1]=1;
    for(int i=2;i<N;i++){
        if(!flg[i]){
            mu[i]=-1;
            pri[++tot]=i;
        }
        for(int j=1;j<=tot&&1ll*pri[j]*i<N;j++){
            flg[pri[j]*i]=1;
            if(i%pri[j]==0){
                mu[pri[j]*i]=0;
                break;
            }
            mu[pri[j]*i]=-mu[i];
        }
    }
    for(int i=1;i<N;i++)mu[i]+=mu[i-1];
}
unordered_map<long long,long long> mp;
long long get(long long n){
    if(n<N)return mu[n];
    if(mp.find(n)!=mp.end())return mp[n];
    long long res=1;
    for(long long l=2,r;l<=n;l=r+1){
        long long k=n/l;
        r=n/k;
        res-=get(k)*(r-l+1);
    }
    return mp[n]=res;
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    pre();
    cin>>n;
    for(long long l=1,r;l*l<=n;l=r+1){
        long long k=n/l/l;
        r=sqrtl(n/k);
        res+=k*(get(r)-get(l-1));
    }
    cout<<res;
    return 0;
}
```
